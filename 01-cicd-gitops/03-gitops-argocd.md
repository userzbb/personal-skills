# GitOps 与 ArgoCD：让集群持续向 Git 对齐

## 一句话定位

当镜像已经由 CI 产出（见 [GitLab CI](02-gitlab-ci.md)），这篇讲如何把"部署"从一次性 `kubectl apply` 变成控制器持续 reconcile：Git 是期望状态，ArgoCD 负责发现并消除 drift。

## 学习目标

- 用 OpenGitOps 四条原则判断一个流程是否真的算 GitOps。
- 安装 ArgoCD，写出可用的 `Application` 和 `AppProject`。
- 解释 `automated`、`prune`、`selfHeal`、`syncOptions` 的行为和风险。
- 用 app-of-apps 管理一组应用，用 ApplicationSet 管理多集群。
- 识别 drift、选择正确的 rollback 方式，并把 secret 排除在 Git 之外。

## 核心概念 / 心智模型

OpenGitOps 四条原则：

1. **Declarative**：系统整体以声明式描述，而不是命令序列。
2. **Versioned and Immutable**：期望状态存在 Git 中，有历史、可审计。
3. **Pulled Automatically**：集群内的 agent 主动拉取，而不是 CI 推入。
4. **Continuously Reconciled**：agent 持续比较实际状态与期望状态并收敛。

```mermaid
flowchart LR
  Dev[开发者] -->|commit| Git[(Git 仓库)]
  CI[CI pipeline] -->|push image| Reg[(镜像仓库)]
  Git -->|watch/pull| Argo[ArgoCD]
  Reg -.->|image tag/digest| Git
  Argo -->|apply/diff| K8s[Kubernetes]
  K8s -->|live state| Argo
  Argo -->|OutOfSync / Degraded| Alert[通知]
```

关键分工：**CI 负责构建和测试，产出不可变镜像；CD 负责把 Git 中的期望状态同步到集群**。CI 不应该持有集群写权限。ArgoCD 的"部署"本质是持续 reconcile，因此手工 `kubectl edit` 会被 `selfHeal` 撤销，这正是期望行为。

## 标准工作流

1. 应用仓库的 CI 构建镜像并推送，更新 GitOps 仓库中的镜像 tag/digest（可用 CI 提交或 PR）。
2. GitOps 仓库按环境/应用组织目录；每个目录包含 Kustomize/Helm 渲染入口，见 [Helm](../02-kubernetes-delivery/01-helm.md) 与 [Manifests](../02-kubernetes-delivery/02-manifests.md)。
3. ArgoCD 注册仓库，创建 `AppProject` 限定可用的 repo 和 destination。
4. 创建 `Application`（或 app-of-apps 根应用），选择自动或手动 sync。
5. 观察 `Synced/Healthy`；用 `argocd app diff` 定位 drift。
6. rollback 时优先 `git revert`，让期望状态回到旧版本；必要时用 ArgoCD history 应急。
7. 同步失败/降级接入告警，而不是只盯 UI。

决策点：**自动同步还是手动**、**是否 prune**、**是否 selfHeal**、**哪些字段忽略差异**、**多集群用 Application 还是 ApplicationSet**。

## 关键命令与配置

### 安装与登录

```bash
kubectl create namespace argocd
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
# 生产考虑 HA：
# kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/ha/install.yaml

kubectl -n argocd get secret argocd-initial-admin-secret \
  -o jsonpath='{.data.password}' | base64 -d
kubectl port-forward svc/argocd-server -n argocd 8080:443
argocd login localhost:8080 --username admin
```

Helm 安装、Ingress、SSO、RBAC 的细节见源 skill 的 `references/argocd-setup.md`；装完后应立刻修改初始密码并启用 SSO，而不是长期用 admin。

### Application

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: my-app
  namespace: argocd
  finalizers:
    - resources-finalizer.argocd.argoproj.io   # 删除 Application 时级联删除资源
spec:
  project: my-team
  source:
    repoURL: https://github.com/org/gitops-repo.git
    targetRevision: main
    path: apps/production/my-app
    # 若用 Helm：helm.valueFiles: [values-prod.yaml]
  destination:
    server: https://kubernetes.default.svc
    namespace: my-team-production
  syncPolicy:
    automated:
      prune: true        # Git 中删除的资源也从集群删除
      selfHeal: true     # 手工改动会被纠正
      allowEmpty: false  # 渲染结果为空时拒绝同步，防误删
    syncOptions:
      - CreateNamespace=true
      - PrunePropagationPolicy=foreground
      - ApplyOutOfSyncOnly=true
    retry:
      limit: 5
      backoff: {duration: 5s, factor: 2, maxDuration: 3m}
  revisionHistoryLimit: 10
```

### AppProject

```yaml
apiVersion: argoproj.io/v1alpha1
kind: AppProject
metadata:
  name: my-team
  namespace: argocd
spec:
  sourceRepos:
    - https://github.com/org/gitops-repo.git
  destinations:
    - server: https://kubernetes.default.svc
      namespace: "my-team-*"
  clusterResourceWhitelist: []          # 默认禁止改集群级资源
  namespaceResourceBlacklist:
    - group: ""
      kind: ResourceQuota
  syncWindows:
    - kind: deny
      schedule: "0 22 * * *"
      duration: 8h
      applications: ["*"]
      manualSync: true                  # 窗口内仍允许人工应急
```

`AppProject` 是 RBAC 的边界：限制能读哪些 repo、能写哪些集群/namespace，避免一个团队的应用误改别人的资源。

### 常用操作

```bash
argocd app list
argocd app get my-app
argocd app diff my-app                 # 实际状态 vs Git 期望
argocd app sync my-app                 # 手动同步
argocd app sync my-app --prune         # 同时删除 Git 中已移除的资源
argocd app history my-app              # 同步历史（含 revision）
argocd app rollback my-app 3           # rollback 到历史 ID 3（应急）
argocd app terminate-op my-app         # 终止卡住的 sync
```

### app-of-apps

根 Application 指向存放其他 Application manifest 的目录，ArgoCD 递归创建子应用：

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: root
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/org/gitops-repo.git
    targetRevision: main
    path: argocd/applications        # 该目录下全是 Application YAML
  destination:
    server: https://kubernetes.default.svc
    namespace: argocd
  syncPolicy:
    automated: {prune: true, selfHeal: true}
```

注意：根应用开 `prune` 后，删掉目录里的一个 Application 文件会**删除对应子应用及其资源**。生产上常见做法是根应用自动同步，子应用按环境手动/审批。

### 多集群与渐进式发布

- 多集群：`destination.server` 指向不同集群（先 `argocd cluster add <context>`）；规模化时用 `ApplicationSet` 的 cluster generator 按集群标签生成 Application。
- 渐进式发布：把 `Deployment` 换成 Argo Rollouts 的 `Rollout`，由 ArgoCD 同步，Rollouts 控制器执行 canary/blueGreen 和 `AnalysisTemplate` 指标判定。分析逻辑与 [流水线设计](01-pipeline-design.md) 中的 gate 一致。
- Secret：不要把明文 Secret 提交进 Git。用 External Secrets Operator 从 Vault/AWS 拉取，或 Sealed Secrets/SOPS 加密后提交；见 [Secret 管理](04-secrets-management.md)。

## 决策与取舍

### 同步策略

| 配置 | 行为 | 适用 | 风险 |
| --- | --- | --- | --- |
| 手动 sync | 只有人/CI 触发才应用 | 生产核心服务、合规要求 | drift 会一直存在，需告警提醒 |
| `automated` 无 prune | 自动应用新增/修改，不删资源 | 保守的自动同步 | Git 删除资源后集群残留 |
| `automated` + prune | 完全以 Git 为准 | 非生产、成熟团队 | 误删风险，渲染为空可能清空 namespace |
| `automated` + selfHeal | 撤销手工改动 | 禁止手改的环境 | 与 HPA/operator 写字段冲突时反复同步 |
| syncWindows deny | 时间窗外禁止同步 | 变更窗口、冻结期 | 紧急修复可能被挡，需保留 manual 覆盖 |

### ArgoCD 与 Flux

| 维度 | ArgoCD | Flux |
| --- | --- | --- |
| 形态 | 有 UI/API 的中心化控制器 | 一组 GitOps Toolkit 控制器 |
| 多租户 | AppProject + RBAC 成熟 | 依赖 Kubernetes RBAC 组合 |
| 学习曲线 | 概念多但可视化强 | 更"原生"，调试偏控制器日志 |
| 渐进式发布 | 配合 Argo Rollouts 顺滑 | 配合 Flagger |
| 适合 | 平台团队统一管理多团队/多集群 | 偏声明式、轻量、无 UI 需求 |

## 常见坑 / 反模式

| 症状 | 原因 | 修复 |
| --- | --- | --- |
| 永远 OutOfSync | 控制器/webhook 改写字段（副本数、默认值、caBundle） | 用 `ignoreDifferences` 指定 jsonPointer/jqPath，或 `managedFieldsManagers` |
| 自动同步后 HPA 失效 | Git 里写死 replicas，selfHeal 反复改回 | 移除 replicas 或忽略该字段 |
| 删除文件导致整站消失 | 根应用 prune + 渲染为空 | `allowEmpty: false`；目录变更走 PR 审核 |
| rollback 后又被同步回新版本 | 自动同步 + selfHeal，history rollback 不是期望状态 | GitOps 下用 `git revert`；应急 rollback 先暂停 auto-sync |
| Secret 出现在 Git 历史 | 直接提交 Secret 或 Helm values 明文 | 改用 ESO/Sealed Secrets；轮换已泄露凭据 |
| 同步卡在 Progressing | CRD 无 health check，ArgoCD 不知道何时完成 | 配置 custom health check 或资源钩子 |
| 生产被误同步 | 所有环境共用自动同步 + 同一分支 | 环境分目录/分支，生产手动或 syncWindow |

## 动手练习

在本地 kind 集群完成（需可访问 GitHub 或本地 Git 服务）：

1. 安装 ArgoCD，修改 admin 密码，创建一个 `AppProject`，限制只能部署到 `demo-*` namespace。
2. 准备一个 Git 仓库，包含 `apps/demo/deployment.yaml` 和 `service.yaml`，创建 Application 指向它，开启 `automated: {prune: true, selfHeal: true}`。
3. 同步后手动 `kubectl scale deploy/demo --replicas=5`，等待一个同步周期，确认被改回 Git 中的副本数。
4. 在 Git 中删除 Service 并 push，确认 ArgoCD prune 掉它；再从 Git 恢复。
5. 把镜像 tag 改成一个不存在的值，观察 `Degraded/Progressing`，然后 `git revert` 并确认恢复。
6. 用 `argocd app diff` 在同步前查看一次差异。

**验收标准**：

- `argocd app get` 显示 `Synced` 且 `Healthy`，UI/CLI 都能看到资源树。
- 手工改动被 selfHeal 撤销，日志中能看到对应 sync 记录。
- prune 行为符合预期，且你设置了 `allowEmpty: false` 防止空渲染。
- rollback 通过 Git revert 完成，集群状态与 revert 后的 commit 一致。
- 能说出至少两个需要 `ignoreDifferences` 的字段及原因。

## 自检清单

- [ ] Git 是唯一期望状态来源，CI 不直接写集群。
- [ ] 镜像使用不可变 tag/digest，Git 中能追溯版本。
- [ ] 每个团队/环境有 AppProject 边界，destination 不被滥用。
- [ ] 自动同步的 prune、selfHeal、allowEmpty 是有意选择。
- [ ] 生产有审批或 syncWindow，紧急覆盖路径已文档化。
- [ ] drift 与同步失败有告警，不依赖人盯 UI。
- [ ] rollback 策略明确：优先 revert，history rollback 仅应急。

## 对应 skill 与延伸阅读

- 源 skill：`/root/.agents/skills/gitops-workflow/`
  - `SKILL.md`：OpenGitOps、ArgoCD/Flux、app-of-apps、渐进式发布。
  - `references/argocd-setup.md`：安装方式、Ingress、SSO、RBAC。
  - `references/sync-policies.md`：自动/手动同步、sync window、重试、health check。
- [ArgoCD 官方文档](https://argo-cd.readthedocs.io/)
- [Application 与 syncPolicy](https://argo-cd.readthedocs.io/en/stable/user-guide/auto_sync/)
- [AppProject](https://argo-cd.readthedocs.io/en/stable/user-guide/projects/)
- [ApplicationSet](https://argo-cd.readthedocs.io/en/stable/operator-manual/applicationset/)
- [Argo Rollouts](https://argoproj.github.io/argo-rollouts/)
- [OpenGitOps](https://opengitops.dev/)
- 相关文档：[流水线设计](01-pipeline-design.md)、[GitLab CI](02-gitlab-ci.md)、[Secret 管理](04-secrets-management.md)、[Helm](../02-kubernetes-delivery/01-helm.md)、[可观测性](../04-observability/README.md)
