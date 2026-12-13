# 数据库 Migration：Schema 与 Data

## 1. 一句话定位

改 schema 或搬存量 data 时，用 expand-contract、lock timeout 和分批 backfill，让新旧代码在 Rolling Deployment 期间都能工作，并随时能 rollback。

## 2. 学习目标

- 把 change 拆成 expand、backfill、contract 三阶段，说清每阶段新旧代码各自依赖什么。
- 对照 PostgreSQL/MySQL 的 lock 与 DDL 行为，判断操作会 lock table、rewrite 全表还是仅改 metadata。
- 为大表设计可中断、可重复执行的分批 backfill，并控制 transaction 大小与 replication lag。
- 正确设置 `lock_timeout`、`statement_timeout`、`lock_wait_timeout`，让 migration 快失败而不是拖垮数据库。
- 在 production-sized 克隆上验证耗时与 lock 行为，并给出 rollback 或 forward-only 的决策。

## 3. 核心概念 / 心智模型

### 3.1 schema 是应用版本之间的契约

Rolling Deployment 时 Pod N（新）和 Pod N-1（旧）同时读写同一个库。判断 schema change 是否安全，先问：旧代码 + 新 schema 能跑吗？新代码 + 旧 schema 能跑吗？都为"是"才能与应用 release 解耦；drop column、rename、改 type 破坏第一个条件，必须分阶段。

### 3.2 Schema migration 与 Data migration

| 维度 | Schema migration | Data migration |
| --- | --- | --- |
| 内容 | `CREATE/ALTER/DROP`、index、constraint | `UPDATE/INSERT/DELETE`、backfill、格式转换 |
| Transaction 性 | PG 的 DDL 可 rollback（CONCURRENTLY 除外）；MySQL DDL 隐式 commit、不可 rollback | 两者都可 rollback，但大 transaction 代价高 |
| 典型风险 | lock table、全表 rewrite、阻塞写入 | 长 transaction、WAL/binlog 膨胀、replication lag |

Rollback 不对称：schema 可用 `down`，data 通常只能靠 backup。**不要在同一 migration 里既改 schema 又搬全量 data**：前者要短、快、idempotent；后者要分批、可暂停、可观测。

### 3.3 Expand-contract（zero-downtime 的核心模式）

以 `users.name` rename 为 `full_name` 为例：

```text
1. Expand     加新 column full_name（nullable），旧代码不受影响
2. Dual-write release 应用：同时写 name 和 full_name
3. Backfill   分批把历史 name 复制到 full_name
4. Switch     release 应用：读 full_name，仍写两者
5. Contract   等旧版本全部下线后，drop name column
```

每一步独立 release，中间失败可以停在那里，不需要 rollback schema；通常跨 2–3 个 release。

### 3.4 Lock 与 lock queue：真正的杀手

PostgreSQL 大部分 `ALTER TABLE` 需要 `ACCESS EXCLUSIVE` lock，且 **lock queue 不插队**：DDL 等 lock 时后续 query 全排在它后面，"DDL 等了 30 秒"就变成"全站卡了 30 秒"。MySQL 对应 metadata lock（MDL）：即使 online DDL，首尾仍需短暂 exclusive MDL，未提交的长 transaction 会让 DDL 一直等并挡住后续访问。防御不是"挑低峰"，而是给 migration 很短的 lock wait 上限，让它快速失败、稍后重试：

```sql
SET lock_timeout = '3s';            -- PostgreSQL：拿不到 lock 就报错，绝不排队
SET statement_timeout = '60s';      -- 仅用于短 DDL；CONCURRENTLY/VALIDATE 前设 0
SET SESSION lock_wait_timeout = 5;  -- MySQL：MDL 等待上限
```

`statement_timeout` 只保护短 DDL；执行 `CREATE INDEX CONCURRENTLY` 或 `VALIDATE CONSTRAINT` 前先 `SET statement_timeout = 0`，否则语句会被取消并留下 invalid index。

### 3.5 Transaction 边界

- PostgreSQL：DDL 在 transaction 内，失败自动 rollback；但 `CREATE INDEX CONCURRENTLY` 不能出现在 transaction 块中。MySQL：DDL 隐式 commit，"执行到一半失败"会留下半完成状态，只能靠 idempotent SQL 和人工核对。
- ORM runner 行为不同：TypeORM 可用 `transaction = false` 关闭单 migration transaction；Sequelize CLI 默认不自动包 transaction；Prisma 在 PostgreSQL 上按 migration 包 transaction（**按所用版本验证**）。做 concurrent index 前必须确认 runner 是否把语句塞进 transaction。

### 3.6 Safe / unsafe 操作对照

| 操作 | PostgreSQL | MySQL 8.0 | 判定 |
| --- | --- | --- | --- |
| 加 column（nullable 或无 default） | 仅改 metadata | `ALGORITHM=INSTANT`（8.0.12+） | safe |
| 加 column + 非易变 default | 11+ 仅改 metadata；10 及更早 rewrite | INSTANT，通常 safe | 基本 safe（需确认版本） |
| 加 `NOT NULL` column 且无 default | 非空表失败 | 失败或严格模式报错 | unsafe，先 nullable 再 backfill |
| 普通 `CREATE INDEX` | 阻塞写，大表可达分钟级 | 默认 In Place、允许并发 DML，首尾短暂 MDL | 基本 safe（仍建议显式 `ALGORITHM=INPLACE, LOCK=NONE`） |
| `CREATE INDEX CONCURRENTLY` | 不阻塞读写，耗时长，失败留 invalid index | — | safe，但必须脱离 transaction |
| `ADD INDEX ..., ALGORITHM=INPLACE, LOCK=NONE` | — | online 建 index，首尾短暂 MDL | 基本 safe |
| `RENAME COLUMN` / `ALTER COLUMN TYPE` | rename 瞬间完成但旧代码报错；改 type 通常 rewrite 全表 + exclusive lock | MySQL 改 type 常需 COPY 并 block 写入 | 对 Rolling Deployment unsafe，走 expand-contract |
| `SET NOT NULL` | 全表 scan + exclusive lock；12+ 可用已 validate 的 CHECK 跳过 | 可能 rebuild 表 | 谨慎，用 CHECK 过渡 |
| `ADD FOREIGN KEY` / `ADD CHECK` | validate 全表并 lock table | validate 全表，lock 相关表 | 用 `NOT VALID` + `VALIDATE` |
| `DROP COLUMN` / `TRUNCATE` | 快或 exclusive lock，data 不可 restore | INSTANT（8.0.29+ 任意位置）或 exclusive lock | 破坏性，只在 contract 做 |
| 全表 `UPDATE` | 长 transaction、table bloat、replication lag | 大 transaction、undo/binlog 膨胀 | unsafe，必须分批 |

## 4. 标准工作流

1. **摸清与分类**：表大小、QPS、replica 数、长 transaction、外键依赖；千万行以上按"特殊 migration"处理。判断纯 schema / 纯 data / 混合，对照 3.6 决定安全性，混合的拆开。
2. **设计阶段**：确定 expand-contract 每步对应哪次 release、旧代码何时能下线。
3. **写 migration 与评审**：schema migration 短小、idempotent、带 timeout；backfill 独立成脚本/Job，按 primary key 分批。至少一人检查 lock 行为、transaction 边界、可重入性、`down` 是否真能执行。
4. **Production-sized 验证**：在从 backup restore 出的克隆库执行，记录 lock wait、耗时、磁盘增长、replication lag。
5. **进 pipeline**：migration 作为独立 stage 排在应用 deploy 之前，同一时刻只允许一个 runner（advisory lock 或 pipeline concurrent lock）；backfill 排在 dual-write 版本 release 之后，contract 留到后续 release。
6. **执行与观察**：验证行数、constraint、抽样 checksum、invalid index 与残留长 transaction。

### 部署检查清单

- [ ] change 已分类，混合型已拆分。
- [ ] 旧代码 + 新 schema 已验证兼容。
- [ ] 已设置 `lock_timeout` / `lock_wait_timeout`，失败可重试。
- [ ] 大表 index 用 CONCURRENTLY 或 `ALGORITHM=INPLACE, LOCK=NONE`。
- [ ] backfill 分批、可断点续跑、有进度指标。
- [ ] migration job 只有一个实例执行，有 timeout 与失败告警。
- [ ] 已在 production-sized 克隆上演练，记录耗时和 lock 行为。
- [ ] backup 可用且**实际 restore 过**；rollback 或 forward-fix 方案已写清。
- [ ] contract（drop column/drop table）安排在旧版本完全下线之后。

## 5. 关键命令与配置

### 5.1 PostgreSQL：安全加 column + concurrent index

```sql
ALTER TABLE users ADD COLUMN status text;  -- nullable、无 default：仅改 catalog
CREATE INDEX CONCURRENTLY IF NOT EXISTS idx_users_status ON users (status);
-- CONCURRENTLY 不能放 transaction 块；失败会留下 INVALID index，需 drop 后 rebuild：
SELECT c.relname FROM pg_index i JOIN pg_class c ON c.oid=i.indexrelid WHERE NOT i.indisvalid;
-- 补 NOT NULL：先加 NOT VALID constraint 并 validate，避开长期 exclusive lock：
ALTER TABLE users ADD CONSTRAINT users_email_nn CHECK (email IS NOT NULL) NOT VALID;
ALTER TABLE users VALIDATE CONSTRAINT users_email_nn; -- 只持 SHARE UPDATE EXCLUSIVE
ALTER TABLE users ALTER COLUMN email SET NOT NULL;    -- 12+ 可跳过 full table scan
ALTER TABLE users DROP CONSTRAINT users_email_nn;
-- 外键同理：ADD CONSTRAINT ... FOREIGN KEY ... NOT VALID，再 VALIDATE CONSTRAINT
```

### 5.2 分批 backfill

```sql
-- 每次 1000 行、独立 commit；primary key 游标而非 OFFSET，循环到影响行数为 0
WITH batch AS (SELECT id FROM users WHERE status IS NULL ORDER BY id LIMIT 1000)
UPDATE users u SET status = 'active' FROM batch b WHERE u.id = b.id;
```

循环间 sleep 50–200ms，观察 replication lag 与 table bloat；可随时停下，下次从 `WHERE status IS NULL` 继续。不要在 `UPDATE` 里做复杂 join 或 trigger 连锁写。

### 5.3 MySQL：显式声明 online 算法

```sql
SET SESSION lock_wait_timeout = 5;
-- 加 column：只写 ALGORITHM=INSTANT；INSTANT 不允许 LOCK=NONE
ALTER TABLE users ADD COLUMN status varchar(32) NULL, ALGORITHM=INSTANT;
-- 建 index：online 进行，首尾仍需短暂 MDL
ALTER TABLE users ADD INDEX idx_users_status (status),
  ALGORITHM=INPLACE, LOCK=NONE;
```

每条 `ALTER` 都应可独立重试（MySQL DDL 隐式 commit）。MySQL 不支持 `ALTER TABLE ... ADD COLUMN/INDEX IF NOT EXISTS`（那是 MariaDB 扩展）；先查 `information_schema.columns/statistics`，或依赖 migration 工具的版本记录。

### 5.4 ORM migration 片段

```js
// Sequelize：记录在 SequelizeMeta 表
module.exports = {
  up: (qi, Sequelize) => qi.addColumn("users", "status", { type: Sequelize.STRING, allowNull: true }),
  down: (qi) => qi.removeColumn("users", "status"),
};
// npx sequelize-cli db:migrate / db:migrate:undo
```

```ts
// TypeORM：concurrent index 必须关闭 migration transaction
export class AddUsersStatusIndex1700000000001 implements MigrationInterface {
  transaction = false; // 关键：CONCURRENTLY 不能在 transaction 中
  up = (q: QueryRunner) => q.query(`CREATE INDEX CONCURRENTLY IF NOT EXISTS idx_users_status ON users (status)`);
  down = (q: QueryRunner) => q.query(`DROP INDEX CONCURRENTLY IF EXISTS idx_users_status`);
}
```

```prisma
model User {
  id     Int     @id @default(autoincrement())
  status String? // 新增 nullable column，向后兼容
}
// npx prisma migrate dev --name add_user_status --create-only # 生成并人工审阅
// npx prisma migrate deploy                                  # 生产执行
```

Prisma 不自动生成 `down`，rollback 通常靠 restore backup 或向前修；状态记录在 `_prisma_migrations`，失败后可用 `migrate resolve` 处理，但不要用它掩盖 data 问题。

### 5.5 Production-sized 验证与 backup

用最近 backup restore 到独立实例（`pg_dump -Fc` + `pg_restore`，或 `mysqldump --single-transaction`），脱敏后执行 migration 并计时、观察 lock 与磁盘增长。`CREATE TABLE users_backup AS SELECT * FROM users` 只适合小表，且不保留 constraint/index；真正的 rollback 依赖 backup 与 PITR（WAL/binlog 归档），并且**必须实际 restore 演练过一次**。

## 6. 决策与取舍

### 6.1 ORM migration vs 原生 SQL vs migration service

| 方案 | 适用场景 | 优点 | 代价 |
| --- | --- | --- | --- |
| ORM migration（Sequelize/TypeORM/Prisma） | 单应用、表结构简单、团队熟悉 ORM | 与 model 同步、有版本记录、开发快 | lock/rewrite 控制弱；自动生成可能悄悄 drop column/改 type |
| 原生 SQL migration（Flyway/Liquibase/goose/dbmate） | 需精确控制 DDL、多服务共享库、expand-contract | lock 行为可读可审、方言透明、易 idempotent | 需 SQL 能力；无 model 同步；评审成本高 |
| 外部 migration service（gh-ost、pt-osc、云 DMS） | 亿级表、严格 zero-downtime、跨库 migration | 不占 primary、可限流暂停切换 | 运维复杂；trigger/切换窗口有额外风险 |

### 6.2 Rollback vs forward-only

- 执行 `down`：仅适合纯加 column/加 index 且真实演练过；多数 `down` 从未跑过，drop column 类会丢 data。Backup restore：适合破坏性 change，restore 到独立实例再切流量，RTO 取决于演练。
- Forward-only（生产推荐默认）：写补偿 migration 快速修正；需要团队具备即时写 SQL 的能力。
- 原则：**schema 可 rollback，data 靠 backup；生产默认 forward-only，`down` 只用于本地和测试。**

## 7. 常见坑 / 反模式

| 症状 | 原因 | 修复 |
| --- | --- | --- |
| release 后全站 query 卡住，几秒恢复 | DDL 等 lock，后续 query 排队 | 设 `lock_timeout`，低峰重试；先 kill 长 transaction |
| migration 执行一半 timeout，留下半完成状态 | 多条 DDL/DML 塞进一个 MySQL migration | 拆小、idempotent、每步可重试 |
| 建 index 后写入抖动数分钟 | PostgreSQL 普通 `CREATE INDEX` 阻塞写，或 DDL 在 transaction 里执行 | PostgreSQL 用 `CONCURRENTLY`；MySQL 8.0 默认 In Place，显式 `ALGORITHM=INPLACE, LOCK=NONE` |
| backfill 后 table bloat、replication lag 飙升 | 单条 `UPDATE` 覆盖全表 | 分批 + commit + sleep，监控 lag |
| 新代码报"column 不存在" | 应用先于 schema release，或 contract 过早 | 调整 pipeline 顺序；contract 单独延后 |
| 本地 rollback 成功，生产 rollback 丢 data | `down` 只重建 column，没 restore data | 生产走 backup/forward-fix，drop column 前归档 |
| migration 在多个 Pod 并发执行 | migration 藏在应用启动脚本 | 独立 job + advisory lock/concurrent lock |

## 8. 动手练习

**目标**：本地复现"DDL lock queue 事故"，再用正确姿势完成 zero-downtime 加 column + index + backfill。

```bash
docker run -d --name pg-mig -e POSTGRES_PASSWORD=dev -p 5432:5432 postgres:16
psql "postgresql://postgres:dev@localhost:5432/postgres"
```

```sql
CREATE TABLE users (id bigserial PRIMARY KEY, email text NOT NULL, name text);
INSERT INTO users (email, name)  -- 造 100 万行，模拟 production-sized
SELECT 'u' || g || '@example.com', 'user-' || g FROM generate_series(1, 1000000) g;
```

1. **制造长 transaction 并复现 lock queue**：会话 A 执行 `BEGIN; SELECT count(*) FROM users;` 不 commit；会话 B 执行 `ALTER TABLE users ADD COLUMN status text;` 观察挂起；会话 C 执行 `SELECT count(*) FROM users;` 确认也被挡住。用 `pg_stat_activity` 记录 `wait_event`。
2. **用 timeout 止血**：取消挂起的 ALTER，改用 `SET lock_timeout='2s'; ALTER TABLE ...;`，确认快速失败而不是排队。
3. **正确加 column 与 index**：commit 长 transaction 后加 nullable column；用 `CREATE INDEX CONCURRENTLY` 建 index；会话 C 持续 `SELECT`，确认未被阻塞。
4. **分批 backfill**：用 5.2 的语句循环执行到影响行数为 0，批间 `sleep 0.1`；确认无长 transaction。

**验收标准**：
- 能口述 lock wait 链：长 transaction → DDL → 后续 query，并解释最后者为何也被阻塞。
- 第 2 步的 ALTER 在 2 秒左右失败且不影响其他 query；第 3 步建 index 期间并发 `SELECT` 的 P99 无数量级上升。
- backfill 可中断：中途 Ctrl-C 后重跑，不重复处理已完成行、不报错。
- 产出一份 5 行以内的 migration 方案：change 分类、lock 风险、timeout 设置、backfill 批次、rollback 方式。

## 9. 自检清单

- [ ] 能说出 change 属于 expand、backfill 还是 contract，各对应哪次 release。
- [ ] 确认过旧代码在新 schema 上仍能工作。
- [ ] 查过表大小、QPS、replica 数和长 transaction 情况。
- [ ] 大表 index 用 CONCURRENTLY 或 `ALGORITHM=INPLACE, LOCK=NONE`。
- [ ] lock timeout 与失败重试已设计；backfill 按 primary key 分批、可暂停、可重复执行。
- [ ] migration 与 backfill 分开，由单一 runner 执行，不依赖应用启动。
- [ ] 在 production-sized 克隆上跑过，记录了耗时与 lock 行为。
- [ ] backup 存在、restore 演练过；破坏性操作安排在旧版本完全下线之后并归档；rollback 或 forward-fix 写清楚。
- [ ] migration 失败有告警，知道去哪里看日志与当前状态。

## 10. 对应 skill 与延伸阅读

- 源 skill：`~/.agents/skills/database-migration/`（`SKILL.md`、`references/details.md`）
- PostgreSQL `CREATE INDEX`（CONCURRENTLY）：<https://www.postgresql.org/docs/current/sql-createindex.html>
- PostgreSQL `ALTER TABLE`（lock 与 rewrite）：<https://www.postgresql.org/docs/current/sql-altertable.html>
- PostgreSQL timeout 参数：<https://www.postgresql.org/docs/current/runtime-config-client.html>
- MySQL Online DDL：<https://dev.mysql.com/doc/refman/8.0/en/innodb-online-ddl-operations.html>
- MySQL Online DDL 性能：<https://dev.mysql.com/doc/refman/8.0/en/innodb-online-ddl-performance.html>
- TypeORM Migrations：<https://typeorm.io/migrations>
- Sequelize Migrations：<https://sequelize.org/docs/v6/other-topics/migrations/>
- Prisma Migrate：<https://www.prisma.io/docs/orm/prisma-migrate>
- 相关：[pipeline 设计](../01-cicd-gitops/01-pipeline-design.md) · [GitLab CI](../01-cicd-gitops/02-gitlab-ci.md) · [Postmortem](../05-sre-incident/05-postmortem.md)
