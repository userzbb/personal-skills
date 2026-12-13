# 流水线设计：阶段、gate 与 rollback

## 一句话定位

当你需要回答"一次提交要经过哪些检查才能进入生产、每一步失败时如何安全退回"时，用这篇建立端到端 pipeline 模型；具体平台语法见 [GitLab CI](02-gitlab-ci.md)。

## 学习目标

- 画出从 source 到 production verification 的标准阶段，并说明每阶段的输入、输出和失败处理。
- 把质量、安全、人工审批、指标 gate 放到正确位置，并选择阻塞或告警策略。
- 区分构建产物与缓存，做到"构建一次、逐环境晋升同一个不可变 artifact"。
- 在 rolling、blue-green、canary、feature flag 之间做出有依据的取舍。
- 设计 deep health check、自动验证和 manual/automated rollback，并识别数据库迁移造成的"回不去"。

## 核心概念 / 心智模型

Pipeline 不是一串脚本，而是**逐级增加信心的 gate 链**。每个阶段要回答一个问题：上一层产出的东西，是否值得让下一层承担更大风险？

```mermaid
flowchart LR
  A[Source] --> B[Build]
  B --> C[Test + Scan]
  C --> D[Staging Deploy]
  D --> E[Integration / E2E]
  E --> F{Gate}
  F -->|approve| G[Production Rollout]
  G --> H[Verify]
  H -->|fail| I[Rollback]
  H -->|pass| J[Done]
```

三个反复出现的模型：

1. **Fail fast**：lint、单元测试放在昂贵步骤之前；并行运行互不依赖的检查。让最便宜、最可能失败的检查先返回。
2. **Build once, promote**：镜像只构建一次，用 digest（而非 `latest` 或可变的 branch tag）在所有环境晋升。环境差异应来自配置，不来自重新构建。
3. **Gate 是决策点，不是装饰**：每个 gate 都要定义通过条件、失败动作、超时和谁有权覆盖。没有失败动作的 gate 等于没有 gate。

阶段职责可以归纳为下表（平台无关）：

| 阶段 | 典型动作 | 产出 | 失败动作 |
| --- | --- | --- | --- |
| Source | checkout、解析依赖图 | 可复现的源码快照 | 停止 |
| Build | 编译、打包、构建并签名镜像 | 不可变 artifact + digest | 停止 |
| Test | 单元、集成、SAST/SCA | 测试报告、扫描结果 | 阻塞（或按严重级别） |
| Staging | 部署 staging、smoke test | 已部署版本、环境 URL | 停止晋升 |
| Integration | E2E、契约、性能基线 | 验证报告 | 停止晋升 |
| Gate | 人工审批或指标阈值 | 批准记录 | 等待/拒绝 |
| Production | 按策略发布 | 新版本流量 | rollback |
| Verify | deep health check、合成监控 | 通过/失败信号 | 自动 rollback |
| Rollback | 恢复上一版本 | 旧版本流量 | 升级为事故 |

## 标准工作流

1. **提交触发**：MR 上跑快速检查（lint、单测、SAST），只构建不部署；main 上跑完整流水线。
2. **构建与扫描**：产出 `repo/app@sha256:...`；构建前先做源码依赖（SCA）扫描，构建后再用 `trivy image` 扫描镜像。严重漏洞按策略阻塞。
3. **部署 staging**：用与生产相同的 manifest/Helm chart，仅 values 不同；等待 `rollout status` 后跑 smoke test。
4. **集成验证**：E2E、契约测试、性能基线。决策点：是否有足够的信心进入生产？
5. **gate**：人工审批（谁、几个、超时多久）或自动指标 gate（错误率、延迟、饱和度）。决策点：阻塞还是只通知。
6. **生产发布**：rolling 默认；高风险变更用 blue-green/canary；功能暴露用 feature flag。
7. **发布后验证**：deep health check + 真实指标观察窗口。决策点：继续扩大流量、暂停还是 rollback。
8. **rollback**：自动触发（验证失败/指标越界）或人工执行，并明确数据层是否可回退。

关键决策点只有四个：**是否构建**、**是否进 staging**、**是否进生产**、**是否 rollback**。把每个决策点的判据写下来，比堆更多阶段更有价值。

## 关键命令与配置

下面是一个平台无关的阶段骨架，用 GitLab 语法示意。它不是可直接上生产的模板（审批、凭据、runner 标签都需要按环境补全），但能看清阶段边界和晋升顺序。

```yaml
stages: [build, test, package, staging, production, verify]

variables:
  IMAGE: "$CI_REGISTRY_IMAGE:$CI_COMMIT_SHA"   # 生产中优先用 digest

build:
  stage: build
  script: [make build]
  artifacts:
    paths: [bin/]
    expire_in: 1 day

test:
  stage: test
  needs: [build]
  script: [make lint, make test]

scan:
  stage: test
  needs: [build]
  script:
    - trivy fs --exit-code 1 --severity HIGH,CRITICAL .
  # trivy fs 只扫源码/依赖；镜像构建后需追加 trivy image "$IMAGE"

package:
  stage: package
  needs: [test, scan]
  script:
    - docker build -t "$IMAGE" .
    - trivy image --exit-code 1 --severity HIGH,CRITICAL "$IMAGE"
    - docker push "$IMAGE"

deploy:staging:
  stage: staging
  needs: [package]
  environment:
    name: staging
    url: https://staging.example.com
  script:
    - kubectl set image deploy/app app="$IMAGE" -n staging
    - kubectl rollout status deploy/app -n staging --timeout=5m
    - ./scripts/verify-deployment.sh https://staging.example.com

deploy:production:
  stage: production
  needs: [deploy:staging]
  when: manual                  # 或使用受保护环境 + 审批人
  environment:
    name: production
    url: https://app.example.com
  resource_group: production    # 同一环境串行，避免并发发布
  script:
    - kubectl set image deploy/app app="$IMAGE" -n production
    - kubectl rollout status deploy/app -n production --timeout=10m

verify:production:
  stage: verify
  needs: [deploy:production]
  script:
    - ./scripts/verify-deployment.sh https://app.example.com

rollback:
  stage: verify
  needs: [verify:production]
  when: on_failure              # 示意；也可在部署脚本内 trap ERR
  environment:
    name: production
  script:
    - kubectl rollout undo deploy/app -n production
    - kubectl rollout status deploy/app -n production
```

### Deep health check 与验证脚本

浅层 `/ping` 在数据库不可达时仍返回 200，会让 pipeline 误判。pipeline 的晋升判断应调用 deep readiness，检查真实依赖：

```python
# /health/ready —— 任一依赖失败返回 503
@app.get("/health/ready")
async def readiness():
    checks = {
        "database": await check_db_connection(),
        "cache": await check_redis_connection(),
        "queue": await check_queue_connection(),
    }
    ok = all(checks.values())
    return JSONResponse(
        {"status": "ok" if ok else "degraded", "checks": checks},
        status_code=200 if ok else 503,
    )
```

验证脚本要重试、有上限、用非 0 退出码表达失败：

```bash
#!/usr/bin/env bash
set -euo pipefail
ENDPOINT="${1:?usage: verify-deployment.sh <base-url>}"
MAX_ATTEMPTS=12; SLEEP_SECONDS=10

for i in $(seq 1 "$MAX_ATTEMPTS"); do
  STATUS=$(curl -sf "$ENDPOINT/health/ready" | jq -r '.status' 2>/dev/null || echo unreachable)
  if [ "$STATUS" = "ok" ]; then
    echo "healthy after $((i * SLEEP_SECONDS))s"; exit 0
  fi
  echo "attempt $i/$MAX_ATTEMPTS: $STATUS"; sleep "$SLEEP_SECONDS"
done
echo "health check failed"; exit 1
```

rollback 命令本身很简单，难点在判断"rollback 是否安全"：

```bash
kubectl rollout history deployment/app -n production
kubectl rollout undo deployment/app -n production
kubectl rollout undo deployment/app -n production --to-revision=3
kubectl rollout status deployment/app -n production
```

## 决策与取舍

### 发布策略

| 策略 | 停机 | rollback 速度 | 成本 | 适用场景 |
| --- | --- | --- | --- | --- |
| Rolling | 无 | 分钟级 | 无额外 | 大多数无状态服务，默认选择 |
| Blue-Green | 无 | 秒级切换 | 临时双倍资源 | 高风险发布、需要预热、数据库变更 |
| Canary | 无 | 秒级中止 | 很小 | 高流量、可用指标自动判定 |
| Recreate | 有 | 快 | 无 | 开发/测试、批处理、不能并存的单例 |
| Feature flag | 无 | 秒级关闭 | 代码复杂度 | 按用户/租户逐步放量、开关 |

经验规则：**低风险变更自动化，高风险变更加人工；但任何 gate 都必须有超时和默认动作**，否则会永久挂起。指标 gate 还要设置 `inconclusive` 处理，指标查不到时应快速失败而不是无限等待。

## 常见坑 / 反模式

| 症状 | 原因 | 修复 |
| --- | --- | --- |
| staging 绿、生产坏 | health check 打的是浅层 `/ping` | 改用验证真实依赖的 deep readiness，并在 gate 中调用 |
| canary 永不晋升 | 分析查询无数据，结果一直 inconclusive | 加 `inconclusiveLimit`，校验指标名和标签；无数据即失败 |
| 每次构建都重装依赖 | `COPY . .` 在依赖安装之前，缓存层被源码变化击穿 | 先复制 lockfile 安装依赖，再复制源码（见 [GitLab CI](02-gitlab-ci.md)） |
| 生产 job 永远不开始 | 环境保护规则缺少审批人，gate 静默等待 | 配置真实审批人/组，并设置超时通知 |
| rollback 后 500 | 新版本已执行不可逆迁移，旧代码不认识新 schema | 迁移保持一个发布周期向前兼容；见 [数据库迁移](../03-database/01-migrations.md) |
| 镜像 rollback 了但配置没回 | 配置与镜像分开管理且未版本化 | 配置随 Git 提交回退；GitOps 下用 revert 而非手改 |

## 动手练习

在本地 kind/minikube 集群完成：

1. 部署一个带 `/health/ready` 的小服务（任意语言；该端点应检查至少一个外部依赖，例如 Redis 或数据库连接）。
2. 把上面的 `verify-deployment.sh` 保存并执行：服务正常时应返回 0。
3. 停掉依赖（如 `kubectl scale deploy/redis --replicas=0`），再执行脚本，确认它在重试耗尽后返回非 0。
4. 手动执行 `kubectl rollout undo`，恢复依赖后再次验证。
5. 写一份 1 页 pipeline 设计：标出四个决策点、每个 gate 的失败动作、以及数据库迁移在哪一步执行。

**验收标准**：

- 脚本在健康时退出码为 0，在不健康时非 0，且不会无限重试。
- 你能解释为什么晋升使用同一个镜像 digest，而不是每个环境重新构建。
- 你的设计里生产 gate 有明确的超时和拒绝动作，rollback 步骤包含"数据层是否兼容"的判断。
- 能指出至少两个本服务不适合 blue-green 或 canary 的理由（或说明为什么适合）。

## 自检清单

- [ ] 快速检查在昂贵检查之前，互不依赖的 job 并行。
- [ ] 镜像只构建一次，artifact 用于环境间晋升；cache 只放可重建依赖。
- [ ] 生产 gate 有审批人/阈值、超时和默认动作。
- [ ] health check 是深检查，且验证脚本有重试上限和非 0 退出。
- [ ] rollback 方案覆盖镜像、配置和数据库 schema 三个层面。
- [ ] 数据库迁移向前兼容至少一个发布周期。
- [ ] 你知道当前流水线的四项 DORA 指标从哪里取数。

## 对应 skill 与延伸阅读

- 源 skill：`/root/.agents/skills/deployment-pipeline-design/`
  - `SKILL.md`：阶段、gate、部署策略、排障入口。
  - `references/details.md`：审批模式、health check、rollback 脚本、DORA 指标。
  - `references/advanced-strategies.md`：多平台 pipeline、canary 实验、数据库 expand/contract、冻结期。
- [GitLab CI/CD 文档](https://docs.gitlab.com/ee/ci/)
- [Argo Rollouts 文档](https://argoproj.github.io/argo-rollouts/)
- [Kubernetes Deployment（rolling update）](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/)
- [DORA 四项指标](https://dora.dev/guides/dora-metrics-four-keys/)
- 相关文档：[GitLab CI](02-gitlab-ci.md)、[GitOps 与 ArgoCD](03-gitops-argocd.md)、[Helm](../02-kubernetes-delivery/01-helm.md)、[数据库迁移](../03-database/01-migrations.md)、[可观测性](../04-observability/README.md)
