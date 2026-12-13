# 03 数据库 Migration

## 这个主题解决什么问题

应用可以随时 rollback 到上一个镜像，data 不能。数据库 migration 是 deployment pipeline 里**唯一默认不可逆**的一环：一次错误的 `ALTER TABLE` 可能 lock 住整张表几分钟，一次全表 `UPDATE` 可能打满 WAL、拖垮 read replica，一次误 drop column 可能让 rollback 代码再也读不到 data。

这个主题要解决的问题是：**如何让 schema 和 data 的 change，与 Rolling Deployment、rollback、多版本应用共存，并且不造成 downtime 或 data 丢失。**

### 为什么它是最危险的一环

1. **状态是共享且持久的。** 十个应用实例可以各自 rollback，但只有一个 primary；migration 执行一次，影响所有版本的应用。
2. **失败模式是"卡住"而不是"报错"。** DDL 等 lock 时会排在所有 query 前面，几秒内就能耗尽 connection pool；表面症状是"全站变慢"，根因却是一条 migration。
3. **Rollback 不对称。** 加 column 容易 drop，drop column/改 type/`UPDATE` 覆盖 data 无法用 `down` restore；很多团队的 `down` 从未被执行过。
4. **Version skew。** Rolling Deployment 期间新旧代码同时在线，schema 必须同时满足两者。

一次 change 在不同阶段的典型失败方式：

| 阶段 | 典型事故 | 直接后果 |
| --- | --- | --- |
| 写 migration | 高峰期执行普通 `CREATE INDEX` 或全表 `UPDATE` | 写入被 lock、replication lag 飙升 |
| 排 release 顺序 | 应用先上线读新 column，migration 还没跑 | 新版本 500，rollback 后服务也未必立刻可用 |
| 执行 | DDL 等 lock 并排进 query queue | 全站请求 timeout，connection pool 耗尽 |
| Backfill | 一个 transaction 更新千万行 | table bloat、WAL/binlog 打满、replication lag |
| Rollback | 执行从未演练过的 `down` | 二次 downtime，甚至覆盖/丢失 data |

## 文档列表与推荐顺序

| 顺序 | 文档 | 内容 | 什么时候读 |
| --- | --- | --- | --- |
| 1 | [01-migrations.md](01-migrations.md) | ORM migration、expand-contract、加 column/index、批量 backfill、timeout 与 transaction 边界、rollback 策略、production-sized 测试 | 准备做第一次生产 schema change，或正在设计 zero-downtime migration |

本主题目前只有一篇核心文档；它刻意写得比较完整，因为 schema change 的安全规则是一个整体，拆开容易只记住命令、丢掉判断依据。

## 核心概念速览

读正文前先建立五个概念，后面所有命令都是它们的实现手段：

- **schema 是契约。** Rolling Deployment 期间新旧代码并存，change 必须同时满足两者；不满足就要拆成多次 release。
- **Expand-contract。** 先加新结构（expand），dual-write 并 backfill，切换读路径，最后删旧结构（contract）。每步可独立 release、独立失败。
- **Lock queue。** PostgreSQL 的 DDL 需要 exclusive lock，等待时后续 query 会排在它后面；MySQL 的 MDL 同理。所以 migration 要设置很短的 lock wait 上限，失败重试，而不是硬等。
- **Schema 与 data 分开。** DDL 要短快可重试；data 搬运要分批、可暂停、可观测，不能塞进同一个 migration。
- **Rollback 不对称。** schema 往往能 `down`，data 不能。生产默认 forward-only，靠 backup 和补偿 migration 兜底。

## 前置知识

按重要性排序，缺哪项先补哪项：

| 知识 | 需要到什么程度 | 自测问题 |
| --- | --- | --- |
| SQL（DDL/DML） | 能读写 `CREATE/ALTER TABLE`、`UPDATE ... WHERE`、`EXPLAIN` | 能解释 `UPDATE` 为什么比 `SELECT` 危险吗？ |
| Transaction | 知道 `BEGIN/COMMIT/ROLLBACK`、autocommit | MySQL 的 DDL 会隐式 commit 吗？ |
| Isolation level 与 MVCC | 知道 read committed / repeatable read 的差异 | 长 transaction 为什么会挡住 DDL？ |
| Lock | 区分 row lock、table lock、metadata lock | 一条等待中的 DDL 为什么会阻塞后续 query？ |
| Index | 知道 B-tree、联合 index、写放大 | 建 index 为什么要 scan 全表、占多少磁盘？ |
| 至少一种 ORM | Sequelize / TypeORM / Prisma 任一 | 你的 migration 工具默认包 transaction 吗？ |
| Deployment pipeline | 知道 stage、gate、Rolling/blue-green | migration 应该跑在应用 deploy 之前还是之后？ |

没有数据库基础直接看 ORM migration 命令，容易把"能跑通"当成"安全"。建议至少先在本地用 Docker 起一个 PostgreSQL 和一个 MySQL 各练一遍。

### 最小实验环境

练习只需要本地容器，不需要云数据库：

```bash
# PostgreSQL：文档第 8 节练习的主环境
docker run -d --name pg-mig -e POSTGRES_PASSWORD=dev -p 5432:5432 postgres:16
psql "postgresql://postgres:dev@localhost:5432/postgres"

# MySQL：对比 online DDL 与隐式 commit 行为
docker run -d --name mysql-mig -e MYSQL_ROOT_PASSWORD=dev -p 3306:3306 mysql:8.0
mysql -h 127.0.0.1 -uroot -pdev
```

容器重启后 data 会丢，这正好符合练习定位；不要在容器里保存任何需要保留的东西。production-sized 验证要用真实 backup 的克隆库，不能用本地小表代替。

## 与其他主题的边界

| 主题 | 负责什么 | 不负责什么 |
| --- | --- | --- |
| 本主题（03-database） | migration 怎么设计才安全：change 分类、expand-contract、lock 与 timeout、backfill、rollback 方案、production-sized 验证 | pipeline 怎么编排、告警怎么配、事故怎么复盘 |
| [CI/CD 与 GitOps](../01-cicd-gitops/README.md) | migration job 在哪个 stage、是否需要人工 gate、凭据如何注入、失败是否阻断 release | 具体 DDL 是否 safe |
| [SRE 与事故响应](../05-sre-incident/README.md) | migration 引发故障时的 monitoring、止血、升级、postmortem | migration 本身的写法 |

两个接口点值得记住：

- migration 必须作为**独立可观测的 deployment step** 存在，而不是藏在应用启动时自动执行（见 [pipeline 设计](../01-cicd-gitops/01-pipeline-design.md) 与 [GitLab CI](../01-cicd-gitops/02-gitlab-ci.md)）。
- migration 导致的故障要按 incident 处理，事后用 [Postmortem](../05-sre-incident/05-postmortem.md) 把"为什么没在预发发现"变成 action item。

## 常见误区

- **"低峰执行就安全"**：低峰只降低概率，不解决长 transaction 占 lock；timeout 和重试才是控制手段。
- **"ORM 生成的 migration 肯定对"**：model 与库不一致时，autogenerate 可能推断出 drop column/改 type；migration 必须人工评审。
- **"有 `down` 就能 rollback"**：`down` 通常只 restore 结构，不 restore 被覆盖的 data，而且多数从未在生产执行过。
- **"加 column 一定 lock table"**：PostgreSQL 加 nullable column 只改 metadata；真正危险的是 default rewrite、改 type 和普通建 index。
- **"Index 建完就结束了"**：失败可能留下 INVALID index，占空间且不被 query 使用，需要检查并 rebuild。
- **"Backup 存在就行"**：没 restore 过的 backup 不算 backup；RTO 只有演练过才知道。

## 术语表

| 术语 | 含义 | 为什么重要 |
| --- | --- | --- |
| Expand-contract | 加新结构 → dual-write/backfill → 切读 → 删旧结构 | zero-downtime change 的基本骨架 |
| Backfill | 把存量 data 按新格式补齐 | data 量大时必须分批，否则拖垮库 |
| `lock_timeout` | 等 lock 的最长时间（PostgreSQL） | 让 DDL 快速失败，避免 lock queue 雪崩 |
| `lock_wait_timeout` | 等 MDL 的最长时间（MySQL） | 同上，防止 DDL 卡死整库 |
| MDL | MySQL metadata lock | DDL 与长 transaction 冲突的根源 |
| Forward-only | 不 rollback，写补偿 migration 向前修 | 生产默认策略，避免不可逆 rollback |
| PITR | 基于 WAL/binlog 的 Point-in-Time Recovery | 破坏性 change 的最终兜底 |

## 一条最小学习路径

1. **建立模型（约 40 分钟）**：读 [01-migrations.md](01-migrations.md) 第 3 节，重点理解 expand-contract 和 lock queue，先不记命令。
2. **跑一遍 safe/unsafe 对照（约 1 小时）**：按文档第 8 节练习，在本地 PostgreSQL 上复现"DDL 等 lock 导致 query 排队"，再用 `lock_timeout` + `CREATE INDEX CONCURRENTLY` 对比。
3. **换成 MySQL 再做一次（约 30 分钟）**：体会 `ALGORITHM=INSTANT/INPLACE` 与 PostgreSQL 的差异，以及 MySQL DDL 隐式 commit 带来的 transaction 边界问题。
4. **接到 pipeline（约 30 分钟）**：把 migration 设计成独立 stage，排在应用 deploy 之前；阅读 [pipeline 设计](../01-cicd-gitops/01-pipeline-design.md) 的 deployment 策略部分。
5. **做一次 rollback 演练（约 30 分钟）**：从 backup restore 一张表，记录实际耗时。没演练过的 rollback 方案等于没有。

完成后你应该能回答：这次 change 属于 expand 还是 contract？最坏情况下 lock 多久？失败了是 rollback 还是 forward-fix？谁来执行、怎么重试？谁来发现它失败了？

如果这些问题里有三个答不上来，回到 [01-migrations.md](01-migrations.md) 对应小节，别直接上生产。
