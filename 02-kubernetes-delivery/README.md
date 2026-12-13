# Kubernetes 交付物

## 一句话定位

把"已经构建好的 container image"变成"可审查、可复现、支持 rollback 的集群状态"；当你需要决定用 Helm、Kustomize 还是原生 YAML 描述应用时，从这里开始。

## 这个主题解决什么问题

CI 的产物是 image，集群要的是声明式状态，中间还差一层**交付物（delivery artifact）**：

| 层 | 典型产物 | 回答的问题 |
| --- | --- | --- |
| 构建产物 | `registry/app@sha256:...` | 跑的是哪份代码 |
| 交付物 | Chart、manifests、overlay + values | 以什么配置、replica 数、网络与安全策略运行 |
| release record | Helm release、ArgoCD Application、Git commit | 谁在何时把哪个版本变成了什么状态 |

kubectl 能 `apply` 一个 YAML，不等于有了交付物。一个合格的交付物要满足四条判据：

- **可审查**：人能 diff，变更走 PR，而不是登录跳板机改集群。
- **可复现**：同一 commit + 同一 values 得到同一渲染结果；image 用 digest 固定。
- **可分化**：dev/staging/prod 的差异是显式参数，不是复制文件后逐渐漂移。
- **可 rollback**：能回答"上一个可用状态是什么"，并在分钟级恢复。

本文件夹讨论的是**如何描述和发布**；image 怎么构建、pipeline 怎么组织分别属于 CI 与 GitOps 主题。

## 三种描述方式

| 方式 | 核心能力 | 代价 | 典型场景 |
| --- | --- | --- | --- |
| 原生 manifests | 与 API 一一对应，零抽象 | 环境差异靠复制；无 release/rollback 记录 | 小型内部服务、学习、调试、作为 Helm/Kustomize 的 base |
| Kustomize | 无模板，用 overlay 做结构化 patch；`kubectl -k` 原生支持 | 复杂逻辑表达能力弱；跨团队分发不便 | 同一应用的多环境差异、平台团队维护 base |
| Helm | 模板、values、依赖、release 版本与 rollback、OCI 分发 | 模板调试成本；抽象泄漏；状态存在集群内 | 对外分发、多环境多团队、需要第三方依赖的应用 |

三者不是互斥关系。常见组合是：**Kustomize base 被 Helm chart 引用**，或 **Helm 渲染后再由 ArgoCD 同步**。选择依据见 [02-manifests.md](02-manifests.md) 的决策表。

## 一个交付物通常包含什么

- **资源清单**：Deployment、Service、ConfigMap、PDB、HPA、NetworkPolicy、Ingress 等，以及它们的 namespace 归属。
- **参数契约**：哪些值允许环境覆盖（replica、资源、域名、日志级别），哪些必须固定（image registry、`securityContext`）。
- **环境分化**：每环境一个 values 文件或 overlay，差异在 PR 中可见。
- **一次性任务**：数据库迁移、初始化 Job、证书引导，以及它们的失败处理。
- **运行约定**：health endpoint、metrics 端口、标准 labels、graceful shutdown 时间。
- **release metadata**：image digest、chart 版本、变更说明；这些让 rollback 有据可依。

缺失任何一项，交付物在第一次故障或第一次扩环境时就会暴露问题。

## 团队落地顺序

不要一上来就引入 Helm。按痛点升级更稳：

1. **原生 YAML + Git**：先让清单可审查、可复现，建立 `kubectl diff` 和 dry-run 习惯。
2. **Kustomize overlay**：当 dev/staging/prod 开始复制文件时，用 base + overlay 消除重复。
3. **Helm**：当需要对外分发、管理第三方依赖、或需要 release 版本与一键 rollback 时再引入。
4. **GitOps**：当"谁在什么时候 apply 了什么"成为问题时，把同步交给 ArgoCD/Flux，见 [GitOps 与 ArgoCD](../01-cicd-gitops/03-gitops-argocd.md)。

## 常见误区

- **"能 apply 就是交付物"**：没有参数契约和 release record，下一次 release 只能靠记忆。
- **"生产 values 放在 CI 变量里"**：仓库里只剩默认值，渲染结果无法复现，也无法 review。
- **"image tag 写死在模板里"**：升级要改模板，chart 版本与 image 版本纠缠。
- **"Secret 做了 base64 就算加密"**：base64 只是编码，能读 Secret 的人都能解码。
- **"rollback 就是 `kubectl rollout undo`"**：它不会 revert ConfigMap、Secret、CRD 或数据库 schema。

## 文档列表与推荐顺序

1. [01-helm.md](01-helm.md)：Chart 结构、values 优先级、模板函数、依赖、hook、测试、OCI 分发与 rollback。
2. [02-manifests.md](02-manifests.md)：生产级 Deployment/Service/ConfigMap/Secret、probe、resources、PDB/HPA/NetworkPolicy/Ingress，以及 kubectl troubleshooting。

先读 Helm 再读 manifests：Helm 模板最终渲染成 manifests，不理解底层字段，模板错误只能靠猜。反过来，如果团队只用 Kustomize，可以先读 manifests，再把 Helm 当作"带 release 语义的模板层"理解。

## 前置知识

- 能读懂 Pod / Deployment / Service 的基本 YAML，知道 `kubectl get/describe/logs`。
- 理解 container image、registry、tag 与 digest 的区别。
- 有一个可用的测试集群：kind、minikube 或云上 dev 集群；本地装好 `helm`（v3）与 `kubectl`。
- 知道 Git 分支与 PR 的基本流程，因为交付物应当存放在 Git 中。

## 与其他主题的边界

| 主题 | 负责 | 与本主题的接口 |
| --- | --- | --- |
| [CI Pipeline 设计](../01-cicd-gitops/01-pipeline-design.md) | build、test、image scan、artifact promotion | 产出 image digest 和（可选）打包好的 Chart |
| [GitOps 与 ArgoCD](../01-cicd-gitops/03-gitops-argocd.md) | 监听 Git，持续同步集群状态，检测漂移 | 消费本文件夹的 Chart/manifests，负责"谁来 apply" |
| [Secrets 管理](../01-cicd-gitops/04-secrets-management.md) | Secret 的生成、加密、轮换、注入 | Secret 清单只引用外部注入的名字，不存明文 |
| [Observability](../04-observability/README.md) | metrics、logs、tracing、dashboards | 交付物暴露 `/metrics`、标准 labels、health endpoint |
| 数据库迁移 | schema 变更与 rollback 策略 | 通过 Helm hook 或独立 Job 触发，不能只靠 Deployment rolling update |

边界原则：**本文件夹决定"交付物长什么样"，GitOps 决定"如何持续收敛"，CI 决定"如何构建与晋级"。** 不要把集群凭据写进 Chart，也不要在 GitOps 仓库里手改渲染后的 YAML。

## 最小学习路径

1. 用 `helm create demo` 生成脚手架，读一遍 `Chart.yaml`、`values.yaml`、`templates/deployment.yaml`，对照 [01-helm.md](01-helm.md) 的注释理解每个块。
2. 在 kind 集群安装，执行一次 `helm upgrade` 改 image tag，再 `helm rollback`，观察 revision 变化。
3. 用 [02-manifests.md](02-manifests.md) 的清单手工部署同一应用，补上 PDB、HPA、NetworkPolicy，观察 `kubectl get endpoints` 与 `kubectl rollout status`。
4. 把 chart 推进本地 OCI registry，用 `helm install oci://...` 安装，理解"打包"和"安装"是两步。

## 练习与验收

**练习**：选一个自己写过的服务，分别用原生 YAML 和 Helm 各交付一次到测试集群。

验收标准：

- [ ] 两次部署的 Pod 都处于 `Ready`，Service 的 Endpoints 非空。
- [ ] `helm history` 至少有两个 revision，能 rollback 到上一个且 Pod 恢复 Ready。
- [ ] 清单中没有 `:latest`、没有明文密码、容器以非 root 运行。
- [ ] 能解释两份交付物各自的优缺点，以及团队应选哪个。

## 自检清单

- [ ] 能用自己的话解释 delivery artifact 与 image、release 的区别。
- [ ] 能针对一个具体团队给出 Helm / Kustomize / 原生 YAML 的选择及理由。
- [ ] 知道交付物中哪些内容绝对不能进 Git（明文 Secret、集群凭据）。
- [ ] 知道 GitOps 同步失败时，应该改 Git 还是改集群（默认改 Git）。

## 对应 skill 与延伸阅读

- `~/.agents/skills/helm-chart-scaffolding/`
- `~/.agents/skills/k8s-manifest-generator/`
- [Helm 官方文档](https://helm.sh/docs/)
- [Kubernetes 文档：配置最佳实践](https://kubernetes.io/docs/concepts/configuration/overview/)
- [Kustomize 官方文档](https://kubectl.docs.kubernetes.io/guides/introduction/kustomize/)
