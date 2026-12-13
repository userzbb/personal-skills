# DevOps / SRE 学习手册

这套文档把本机安装的 20 个 DevOps/SRE skills 逆向整理成面向人的学习材料，并补充 agent 开发流程和 Linux 服务运维文档。目标不是解释"某个 skill 怎么用"，而是把背后的**概念模型、工作流、决策依据和常见坑**讲清楚，让你能在真实项目里独立设计和排障。

- 源 skills：`~/.agents/skills/<skill>/`
- 本文档：`/root/personal-skills/`
- 写作约定：[STYLE.md](STYLE.md)
- 整理时间：2026-12-13

> 这些文档是学习材料，不是官方规范。命令和配置在用于生产前，请结合当前版本官方文档和目标环境复核。

## 目录

| 文件夹 | 主题 | 文档 |
| --- | --- | --- |
| [01-cicd-gitops](01-cicd-gitops/README.md) | CI/CD、GitLab CI、ArgoCD/GitOps、密钥管理 | 流水线设计、GitLab CI、GitOps/ArgoCD、Secrets |
| [02-kubernetes-delivery](02-kubernetes-delivery/README.md) | Kubernetes 交付物 | Helm、原生 Manifests |
| [03-database](03-database/README.md) | 数据库变更 | Schema/Data Migration、零停机、回滚 |
| [04-observability](04-observability/README.md) | Metrics、Logs、Traces、Dashboards | Prometheus/PromQL、Grafana、Loki、OpenTelemetry/Tracing |
| [05-sre-incident](05-sre-incident/README.md) | SRE 与事故响应 | SLO、告警、Runbook、On-call、Postmortem |
| [06-agent-development](06-agent-development/01-spec-kit.md) | Agent 开发流程 | Spec Kit、spec-driven development、混合 agent 团队 |
| [07-linux-services](07-linux-services/README.md) | Linux 服务运维 | Samba 文件共享、认证、权限、故障排查 |

## 推荐学习路线

### 路线 A：CI/CD 与 GitOps

1. [流水线设计](01-cicd-gitops/01-pipeline-design.md)：先建立"阶段、门禁、部署策略、回滚"的整体模型。
2. [GitLab CI](01-cicd-gitops/02-gitlab-ci.md)：把模型落到具体 pipeline 配置。
3. [GitOps 与 ArgoCD](01-cicd-gitops/03-gitops-argocd.md)：把"部署"变成 Git 声明式同步。
4. [Kubernetes 交付](02-kubernetes-delivery/README.md)：Helm 与 manifests。
5. [Secrets 管理](01-cicd-gitops/04-secrets-management.md)：把凭据从流水线里拿出去。
6. [数据库迁移](03-database/01-migrations.md)：处理部署中最容易造成不可逆损坏的一环。

### 路线 B：可观测性

1. [Prometheus 与 PromQL](04-observability/01-prometheus-promql.md)：指标模型、抓取、查询。
2. [Grafana 看板](04-observability/02-grafana-dashboards.md)：把指标变成可操作视图。
3. [Loki](04-observability/03-loki.md)：日志聚合与 LogQL。
4. [OpenTelemetry 与 Tracing](04-observability/04-opentelemetry-tracing.md)： traces、采样、跨服务定位。

### 路线 C：SRE 与事故响应

1. [SLO](05-sre-incident/01-slo.md)：用错误预算定义"多可靠才算够"。
2. [告警](05-sre-incident/02-alerting.md)：从症状出发，而不是从资源阈值出发。
3. [Runbook](05-sre-incident/03-runbooks.md)：把处置步骤写成可执行文档。
4. [On-call](05-sre-incident/04-on-call.md)：交接、升级、上下文传递。
5. [Postmortem](05-sre-incident/05-postmortem.md)：复盘、根因、行动项。

### 路线 D：Agent 开发

1. [Spec Kit 与 Agent 开发流程](06-agent-development/01-spec-kit.md)：用 constitution/spec/plan/tasks/converge 开发 agent，并组织 omp、Claude Code 等混合团队。

### 路线 E：Linux 服务运维

1. [Samba 文件共享](07-linux-services/01-samba.md)：SMB/CIFS、认证共享、Linux 权限、445/139、常见故障与安全基线。

## 文档结构

每篇文档遵循同一结构：

1. 一句话定位
2. 学习目标
3. 核心概念 / 心智模型
4. 标准工作流
5. 关键命令与配置（带解释）
6. 决策与取舍
7. 常见坑 / 反模式
8. 动手练习
9. 自检清单
10. 对应 skill 与延伸阅读

## 来源映射

| 文档 | 来源 skill |
| --- | --- |
| `01-cicd-gitops/01-pipeline-design.md` | `deployment-pipeline-design` |
| `01-cicd-gitops/02-gitlab-ci.md` | `gitlab-ci-patterns` |
| `01-cicd-gitops/03-gitops-argocd.md` | `gitops-workflow` |
| `01-cicd-gitops/04-secrets-management.md` | `secrets-management` |
| `02-kubernetes-delivery/01-helm.md` | `helm-chart-scaffolding` |
| `02-kubernetes-delivery/02-manifests.md` | `k8s-manifest-generator` |
| `03-database/01-migrations.md` | `database-migration` |
| `04-observability/01-prometheus-promql.md` | `prometheus-configuration` + `promql` |
| `04-observability/02-grafana-dashboards.md` | `grafana-dashboards` + `dashboarding` |
| `04-observability/03-loki.md` | `loki` |
| `04-observability/04-opentelemetry-tracing.md` | `opentelemetry` + `distributed-tracing` |
| `05-sre-incident/01-slo.md` | `slo-implementation` |
| `05-sre-incident/02-alerting.md` | `alerting-irm` |
| `05-sre-incident/03-runbooks.md` | `runbook` |
| `05-sre-incident/04-on-call.md` | `on-call-handoff-patterns` + `oncall-irm` |
| `05-sre-incident/05-postmortem.md` | `postmortem-writing` |
| `06-agent-development/01-spec-kit.md` | 外部工具：`github/spec-kit` |
| `07-linux-services/01-samba.md` | 外部工具：Samba |

## 使用建议

- 先走一条路线，不要按文件夹顺序硬啃。
- 每篇的"动手练习"至少做一遍；只看不练很难形成可迁移的直觉。
- 把文档里的检查清单带进真实项目，按团队约束裁剪。
- 遇到与官方文档冲突的地方，以官方文档和实际环境验证结果为准。
