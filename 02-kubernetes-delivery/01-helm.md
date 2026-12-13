# Helm：把 Kubernetes 应用打包成可发布的 Chart

## 一句话定位

当同一组 Kubernetes 资源需要在多个环境、多个团队之间重复交付，并且需要版本、依赖和 rollback 语义时，用 Helm 把资源模板化，以 release 为单位管理生命周期。

## 学习目标

- 能解释 Chart、values、release、revision 四者的关系，以及状态存在哪里。
- 能从零搭出可维护的 chart，掌握 values 优先级与模板函数，独立修复渲染错误。
- 能执行 install / upgrade / rollback / test，并把 chart 发布到 OCI registry。
- 能让 chart 默认值满足非 root、resources/limits、probe 等生产基线。

## 核心概念 / 心智模型

Helm 只做三件事：**渲染**（Go template + values → YAML）、**打包**（Chart → tgz）、**记账**（release revision）。它不负责让集群收敛，apply 之后属于 Kubernetes controller 和 GitOps。

```mermaid
flowchart LR
  C["Chart + 默认 values"] --> R["helm template 渲染"]
  V["-f / --set 覆盖"] --> R
  R --> M["manifests"] --> A["apply"]
  A --> Rel["Release revision N"] -->|rollback| Old["revision N-1"]
```

- **Chart version** 是交付物版本，遵循 SemVer；**appVersion** 是 image 版本，只是元数据，不会自动改 image tag。
- 一个 release = 名字 + namespace 内的一次安装，每次操作产生新 revision；Helm 3 把状态存为同 namespace 的 Secret（`sh.helm.release.v1.*`），**删 namespace 等于删 release 记录**。

| 路径 | 作用 | 注意点 |
| --- | --- | --- |
| `Chart.yaml` | 元数据、类型、依赖 | `version` 每次发布必须递增 |
| `values.yaml` / `values.schema.json` | 默认值 + JSON Schema 校验 | 每个键写注释；schema 能挡住类型与拼写错误 |
| `templates/` + `_helpers.tpl` | 资源模板与命名/labels 复用 | 下划线文件不渲染成资源 |
| `templates/NOTES.txt` + `tests/` | 安装提示、`helm test` 用的 Pod | test Pod 用 `helm.sh/hook: test` 标记 |
| `charts/` | 打包后的依赖 | 由 `helm dependency update` 生成 |
| `crds/` | CRD | **不模板化、不随 upgrade 更新、不随 uninstall 删除** |

## 标准工作流

1. **定契约**：先写 `values.yaml` 和 `values.schema.json`，明确哪些是用户可调参数；image、replica、resources、暴露方式是第一批。
2. **搭骨架**：`helm create demo`，删掉用不到的 ingress/hpa 模板，避免"脚手架即架构"。
3. **写 helpers 和模板**：命名与 labels 只定义一处；模板里只做取值、条件、循环。
4. **本地验证**：`helm lint --strict` → `helm template` → 与上一版渲染结果 diff，确认差异符合预期。
5. **服务端预演**：`helm upgrade --install --dry-run`（较新 Helm 支持 `--dry-run=server`，会走 API 校验）。
6. **Release 与验证**：`--atomic --wait --timeout` 失败自动 rollback；`helm test` 冒烟、`helm history` 确认 revision。
7. **分发**：`helm package` 推到 OCI registry；不要让使用者直接 `git clone` chart 目录。

## 关键命令与配置

### Chart.yaml：版本与依赖声明

```yaml
apiVersion: v2
name: demo
type: application          # library 类型不能直接安装，只能被依赖
version: 0.2.0             # chart 版本：模板/默认值变更时递增
appVersion: "1.8.3"        # 应用版本：通常与 image tag 对齐
kubeVersion: ">=1.24.0"    # 明确支持的集群范围，避免装到不兼容 API
dependencies:
  - name: postgresql
    version: "12.0.0"      # 精确固定；范围版本会让不同时间渲染出不同结果
    repository: https://charts.bitnami.com/bitnami
    condition: postgresql.enabled
```
### values.yaml：只暴露需要的旋钮

```yaml
replicaCount: 3
autoscaling: {enabled: false}   # 开启后 replicas 由 HPA 管理
image: {repository: registry.example.com/demo/api, tag: "", pullPolicy: IfNotPresent}
service: {type: ClusterIP, port: 80, targetPort: http}   # named port，改 container port 时 Service 不用动
resources:                 # requests 决定 scheduling 与 QoS，limits 防止单 Pod 拖垮节点
  requests: {cpu: 250m, memory: 256Mi}
  limits:   {cpu: 500m, memory: 512Mi}
podSecurityContext: {runAsNonRoot: true, runAsUser: 1000, fsGroup: 1000, seccompProfile: {type: RuntimeDefault}}
securityContext: {allowPrivilegeEscalation: false, readOnlyRootFilesystem: true, capabilities: {drop: [ALL]}}
livenessProbe: {httpGet: {path: /health/live, port: http}}
readinessProbe: {httpGet: {path: /health/ready, port: http}}
```

### _helpers.tpl：命名和 labels 只定义一次

```yaml
{{- define "demo.name" -}}
{{- default .Chart.Name .Values.nameOverride | trunc 63 | trimSuffix "-" -}}
{{- end -}}
{{- define "demo.fullname" -}}
{{- printf "%s-%s" .Release.Name (include "demo.name" .) | trunc 63 | trimSuffix "-" -}}
{{- end -}}
{{- define "demo.selectorLabels" -}}
app.kubernetes.io/name: {{ include "demo.name" . }}
app.kubernetes.io/instance: {{ .Release.Name }}
{{- end -}}
{{- define "demo.labels" -}}
helm.sh/chart: {{ printf "%s-%s" .Chart.Name .Chart.Version | replace "+" "_" }}
{{ include "demo.selectorLabels" . }}
app.kubernetes.io/version: {{ .Chart.AppVersion | quote }}
app.kubernetes.io/managed-by: {{ .Release.Service }}
{{- end -}}
```

`selectorLabels` 是不可变 selector，**只能放稳定标识**；版本号放普通 labels，否则升级会被 API server 拒绝。

### Deployment 模板：把 values 安全地拼进去

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: {{ include "demo.fullname" . }}
  labels:
    {{- include "demo.labels" . | nindent 4 }}
spec:
  {{- if not .Values.autoscaling.enabled }}
  replicas: {{ .Values.replicaCount }}   # HPA 开启时不要固定 replicas
  {{- end }}
  selector:
    matchLabels:
      {{- include "demo.selectorLabels" . | nindent 6 }}
  template:
    metadata:
      labels: {{- include "demo.selectorLabels" . | nindent 8 }}
    spec:
      securityContext: {{- toYaml .Values.podSecurityContext | nindent 8 }}
      containers:
        - name: app
          image: "{{ .Values.image.repository }}:{{ .Values.image.tag | default .Chart.AppVersion }}"
          ports: [{name: http, containerPort: 8080}]
          resources: {{- toYaml .Values.resources | nindent 12 }}
          securityContext: {{- toYaml .Values.securityContext | nindent 12 }}
```

### values 优先级与升级行为

从低到高：chart 内 `values.yaml` → 父 chart 覆盖 → 多个 `-f`（后者覆盖前者）→ `--set` / `--set-string` / `--set-file`。

```bash
# 显式传环境文件，永远不要依赖上一次 release 的隐式 values
helm upgrade --install demo ./demo -n demo \
  -f values.yaml -f values-prod.yaml \
  --set-string image.tag=1.8.3   # tag 用 string，避免被解析成浮点数
```

Helm 3 升级默认以 chart 默认值为基础，除非显式 `--reuse-values`。GitOps 场景**不要用 `--reuse-values`**：它让集群旧值反向污染声明式配置，制造不可复现的漂移。
### 常用模板函数

| 函数 | 用途 | 典型错误 |
| --- | --- | --- |
| `include` | 渲染命名模板并返回字符串，可继续管道 | 用 `template` 导致无法 `nindent` |
| `required` | 值为空时渲染失败并给消息 | 对可选字段滥用，导致 chart 不通用 |
| `quote` | 给字符串加引号 | 版本号被 YAML 解析成数字 |
| `toYaml` + `nindent` | 把 map/list 展开成 YAML 并缩进 | 只用 `indent` 导致首行不换行 |
| `lookup` | 查询集群现有对象 | 让渲染依赖集群，破坏 GitOps 可复现性 |

### 依赖、hook 与测试

```yaml
# 数据库迁移：pre-upgrade 执行，失败阻断发布
apiVersion: batch/v1
kind: Job
metadata:
  name: {{ include "demo.fullname" . }}-migrate
  annotations:
    "helm.sh/hook": pre-install,pre-upgrade
    "helm.sh/hook-weight": "-5"
    "helm.sh/hook-delete-policy": before-hook-creation,hook-succeeded
```

- hook 资源**不属于 release 的正常清单**，`helm uninstall` 不会清理；`hook-succeeded` 会删掉成功 Job，日志也随之消失。
- 迁移更适合放在 CI 独立步骤，hook 只适合"必须与发布同生命周期"的短任务；`tests/` 下的 Pod 用 `helm.sh/hook: test` 标记，由 `helm test` 创建。

```bash
helm dependency update ./demo    # 拉依赖生成 Chart.lock，lock 要提交；CI 用 build 按 lock 重建
helm lint ./demo --strict
helm template demo ./demo -f values-prod.yaml --debug > /tmp/rendered.yaml
helm upgrade --install demo ./demo -n demo --create-namespace \
  --atomic --wait --timeout 5m -f values-prod.yaml
helm test demo --logs
helm history demo -n demo
helm rollback demo 3 -n demo --wait
```

`--atomic` 隐含 `--wait`：等待资源 Ready，失败自动 rollback 到上一个成功 revision。它不能替代业务指标观察，但能挡住"image 拉不下来却继续 release"。

### 打包与 OCI registry

```bash
helm package ./demo                      # 生成 demo-0.2.0.tgz
helm registry login registry.example.com
helm push demo-0.2.0.tgz oci://registry.example.com/charts
helm install demo oci://registry.example.com/charts/demo --version 0.2.0 -n demo
```

OCI 分发要求 Helm 3.8+；本地 HTTP registry 需要 `--plain-http`。**每次改 chart 必须升 `version`**：`helm push` 默认会覆盖同名 tag（除非 registry 开启 immutable tags），否则同一版本会对应不同内容。

## 决策与取舍

| 决策 | 选项 A | 选项 B | 选择依据 |
| --- | --- | --- | --- |
| 参数化方式 | Helm values | Kustomize overlay | 需对外分发、依赖管理、release 历史 → Helm；只做内部环境差异 → Kustomize |
| 数据库迁移 | Helm pre-upgrade hook | CI 独立 Job | 迁移需可重试、可观测、与 rollback 解耦 → 独立 Job；强绑定 release → hook |
| 依赖管理 | 子 chart 依赖 | 外部 Operator/托管服务 | 一键起完整栈 → 子 chart；生产数据库 → 托管服务或 Operator |
| 环境差异 | 每环境一个 values 文件 | 一个 values + 大量 `--set` | 文件可审查、可复现；`--set` 只用于临时调试 |

Helm 的代价是**多一层抽象**：模板错误在渲染期才暴露，`lookup`/hook 让结果依赖集群状态。团队没有能力维护模板时，Kustomize 或原生 YAML 更诚实。完整对比见 [02-manifests.md](02-manifests.md)。

## 常见坑 / 反模式

| 症状 | 原因 | 修复 |
| --- | --- | --- |
| `error converting YAML to JSON: did not find expected key` | `toYaml` 用了 `indent` 而非 `nindent`，首行没换行 | 统一 `nindent`；`helm template --debug` 看结果 |
| 渲染出的两个字段粘在一行 | `{{-` 把必要换行也 trim 了 | 只在块边界用 `-`，对比渲染前后 |
| `nil pointer evaluating interface {}.hosts` | 父级 map 不存在就取子键 | 用 `if`/`with` 保护，或给空默认值 |
| 升级报 `field is immutable` | 改了 Deployment/StatefulSet 的 selector | selector 只用稳定 labels；确需改则删重建 |
| `ImagePullBackOff`，tag 看起来正常 | tag 被 YAML 解析成数字，或私有仓库缺 secret | tag 加引号/`--set-string`；配置 `imagePullSecrets` |
| Job hook 第二次升级失败 | 旧 Job 同名且未删除 | 设置 `before-hook-creation` 删除策略 |
| GitOps 永久 OutOfSync | 模板里有 `lookup` 或随机函数 | 移除集群查询/随机值，保持确定性 |

另一个反模式是**把 Secret 明文写进 values**。values 会进入 release Secret 和 Git 历史，等于双重泄漏；只引用外部注入的 Secret 名称，见 [Secrets 管理](../01-cicd-gitops/04-secrets-management.md)。

## 动手练习

1. `helm create demo`，把 `values.yaml` 改成上面的安全基线；`helm install demo ./demo -n demo --create-namespace` 后用 `kubectl port-forward` 访问。
2. 执行 `helm test demo --logs`，确认测试 Pod 成功。
3. 把 `image.tag` 改成不存在的版本，用 `--atomic` 升级，观察失败并自动 rollback；再升级正常 tag，`helm history` 应看到成功 revision，手动 `helm rollback` 到上一版。
4. 起本地 registry：`docker run -d -p 5000:5000 registry:2`，`helm package` 后 `helm push ... oci://localhost:5000/charts --plain-http`。

验收标准：

- [ ] `helm history` 至少包含一次 failed 和一次 deployed，rollback 后 Pod 恢复 Ready。
- [ ] `helm template` 输出能通过 `kubectl apply --dry-run=server -f -`，且容器非 root、`readOnlyRootFilesystem`、requests/limits 齐全。
- [ ] chart 成功 push 到 OCI registry，并能用 `oci://` 地址安装（无 registry 时说明跳过原因）。

## 自检清单

- [ ] 能说清 chart version 与 appVersion 各自何时递增。
- [ ] 能画出 values 合并顺序，并解释为什么生产不用 `--reuse-values`。
- [ ] 能独立定位 `nindent`、nil pointer、immutable selector 三类错误。
- [ ] 知道 hook 资源不随 uninstall 清理，且新 chart 默认满足 `securityContext` 基线。
- [ ] Release 流程包含 lint → template → dry-run → atomic upgrade → test → 观察指标。

## 对应 skill 与延伸阅读

- 源 skill：`~/.agents/skills/helm-chart-scaffolding/`（`SKILL.md`、`references/chart-structure.md`、`references/details.md`）
- [Helm Chart Template Guide](https://helm.sh/docs/chart_template_guide/)
- [Helm Best Practices](https://helm.sh/docs/chart_best_practices/)
- [Helm Hooks](https://helm.sh/docs/topics/charts_hooks/)
- [Helm OCI Registries](https://helm.sh/docs/topics/registries/)
- [Helm Values Schema](https://helm.sh/docs/topics/charts/#schema-files)
- 相关：[GitOps 与 ArgoCD](../01-cicd-gitops/03-gitops-argocd.md)、[Pipeline 设计](../01-cicd-gitops/01-pipeline-design.md)、[生产级 Manifests](02-manifests.md)
