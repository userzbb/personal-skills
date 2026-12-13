# 01 · CI/CD 与 GitOps

## 这个主题解决什么问题

把"代码合并"变成"生产上可验证、可审计、可 rollback 的变更"，同时不把凭据散落在流水线、镜像和 Git 历史里。它覆盖四件事：

- 流水线应该有哪些阶段、gate 和失败策略；
- 在 GitLab CI 里如何把这些阶段写成可维护的配置；
- 如何用 GitOps（ArgoCD）把"部署"变成持续 reconcile，而不是一次性脚本；
- Secret 如何存储、注入、轮换和审计。

## 文档地图

| 文档 | 核心问题 | 读完能做什么 |
| --- | --- | --- |
| [01 流水线设计](01-pipeline-design.md) | 阶段怎么分、gate 放哪、失败怎么退 | 为一个服务画出端到端 pipeline 和 rollback 方案 |
| [02 GitLab CI](02-gitlab-ci.md) | `.gitlab-ci.yml` 怎么写、runner/cache 怎么排障 | 写出带 DAG、environment、review app 的可用配置 |
| [03 GitOps 与 ArgoCD](03-gitops-argocd.md) | 声明式持续交付、drift 与同步策略 | 搭起 app-of-apps 并安全地自动同步 |
| [04 Secret 管理](04-secrets-management.md) | 凭据放哪、怎么注入、怎么轮换 | 用 Vault/AWS/K8s 方案替换明文 secret |

## 推荐阅读顺序

1. [流水线设计](01-pipeline-design.md)：先建立阶段、gate、部署策略和 rollback 的整体模型。平台语法是次要的。
2. [GitLab CI](02-gitlab-ci.md)：把模型落到具体配置；重点看 `rules`、`needs`、cache/artifacts 的区别。
3. [GitOps 与 ArgoCD](03-gitops-argocd.md)：理解 CI 产出镜像、CD reconcile 集群的分工，以及 `prune`/`selfHeal` 的边界。
4. [Secret 管理](04-secrets-management.md)：把前面三步里出现的 token、密码从流水线和 Git 中拿出去。

这四篇有依赖关系：没有阶段模型直接抄 YAML，通常会在 gate 位置和 rollback 上出错；没有 secret 方案就上 GitOps，会把 secret 提交进 Git。

## 前置知识

- Linux 命令行、Shell 脚本和退出码语义（`set -euo pipefail`）。
- Git 分支、merge request、tag 的基本操作。
- 容器基础：`Dockerfile`、镜像 tag/digest、registry 登录。
- Kubernetes 基础：`Deployment`、`Service`、`Namespace`、`kubectl rollout`。
- YAML 的锚点与合并键（`&`、`*`、`<<`）会帮助阅读 GitLab 模板，但不是必需。

不要求先学 Helm；需要时看 [Helm](../02-kubernetes-delivery/01-helm.md) 和 [原生 Manifests](../02-kubernetes-delivery/02-manifests.md)。

## 与其他主题的边界

- **Kubernetes 交付**：本主题负责"什么时候、以什么策略把交付物送进集群"；Helm chart 和 manifest 本身属于 [02-kubernetes-delivery](../02-kubernetes-delivery/README.md)。GitOps 仓库里的 `apps/` 通常直接引用这些交付物。
- **可观测性**：本主题定义"用什么指标做发布 gate"，但 SLI、PromQL、告警规则属于 [04-observability](../04-observability/README.md)。没有可靠的指标，自动 canary 分析只会得到 inconclusive。
- **数据库迁移**：部署 rollback 不等于数据 rollback。迁移的 expand/contract、向前兼容和 rollback 脚本见 [03-database/01-migrations.md](../03-database/01-migrations.md)，流水线设计只负责在正确时点触发迁移。
- **SRE 与事故响应**：发布失败后的升级、沟通和 postmortem 属于 [05-sre-incident](../05-sre-incident/README.md)；本主题提供"如何自动 rollback"和"rollback 后检查什么"。

## 一条最小学习路径

适合一个工作日完成，全部可在本地 kind/minikube 或测试 GitLab 项目里做：

1. 读 [流水线设计](01-pipeline-design.md) 的核心概念和决策表，为一个示例服务写出 7 个阶段的骨架（不要求可运行）。
2. 按 [GitLab CI](02-gitlab-ci.md) 的注解 YAML，在测试项目里跑通 build → test → package；故意制造一次 cache miss，按排障清单定位。
3. 在 kind 集群安装 ArgoCD，按 [GitOps](03-gitops-argocd.md) 的 Application 示例同步一个 Deployment；手动改副本数，观察 `selfHeal`。
4. 按 [Secret 管理](04-secrets-management.md) 用 Vault dev server 存取一个 secret，并写一条只允许读该路径的 policy，验证越权被拒绝。
5. 回到练习：让一次部署故意失败，确认验证脚本返回非 0 且 rollback 命令可执行。

每一步的验收标准写在各篇的"动手练习"里。

## 约定

- 示例中的域名、集群名、镜像仓库、角色 ARN 均为占位符，需要替换。
- 标注"需按环境验证"的步骤依赖具体 GitLab/ArgoCD/Vault 版本或网络环境，上生产前应对照官方文档复核。
- 平台语法以当前官方文档为准；本手册强调模型和取舍，不追求穷举字段。
