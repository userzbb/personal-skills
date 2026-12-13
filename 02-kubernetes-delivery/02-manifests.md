# 生产级 Manifests：从能跑到能扛

## 一句话定位

当你需要把 Deployment、Service、配置、autoscaling 和 NetworkPolicy 写成可上生产的 YAML，并理解每个字段背后的故障模式时，读这篇。

## 学习目标

- 能写出带 probe、resources/limits、`securityContext` 和 graceful shutdown 的 Deployment。
- 能通过 labels/selectors 把 Deployment、Service、PDB、NetworkPolicy 正确串起来。
- 能配置 ConfigMap/Secret、HPA、PDB、Ingress 和 default-deny 的 NetworkPolicy。
- 能区分 rolling update、rollback 和"配置变更后重启"，并用 kubectl 定位常见故障。
- 能针对团队场景选择原生 YAML、Kustomize 或 Helm，而不是默认上 Helm。

## 核心概念 / 心智模型

Kubernetes 是**声明式控制器循环**：你提交期望状态，控制器不断把实际状态拉回来。YAML 不是脚本，写进去的每个字段都应是"长期期望"，而不是一次性命令。

资源之间的连接几乎都靠 **labels/selectors**：

```mermaid
flowchart LR
  I[Ingress] --> S[Service]
  S --> E[EndpointSlice] --> P[Pod]
  D[Deployment] --> P
  H[HPA] --> D
  PDB[PDB] --> P
  CM[ConfigMap/Secret] --> P
```

这张图解释了三类高频故障：Service 的 selector 与 Pod labels 不匹配 → Endpoints 为空；Ingress 的 backend 指向不存在的 Service/port → 404/502；PDB 的 selector 选不到 Pod → eviction 不受保护。

另一个不可变约束：**Deployment 的 `spec.selector` 创建后不能改**。selector 只能放稳定标识（name、instance），版本号放 Pod 模板的普通 labels，否则升级会被 API server 拒绝。

## 标准工作流

1. **建 namespace**：先定边界和 Pod Security 级别，再放 workload。
2. **配置先行**：ConfigMap/Secret 先于 Deployment 创建；引用不存在的配置会让 Pod 卡在 `CreateContainerConfigError`。
3. **写 Deployment**：image 用 digest 或 immutable tag；probe、resources、`securityContext` 一次写全。
4. **写 Service**：用 named `targetPort`，selector 与 Pod 模板 labels 保持一致。
5. **补策略**：PDB 保可用性、HPA 处理负载、NetworkPolicy 收窄流量、Ingress 暴露入口。
6. **静态验证**：`kubectl diff`、`kubectl apply --dry-run=server`，再跑 kubeconform/kube-linter（工具可选）。
7. **发布与观察**：`kubectl rollout status` → 看 Endpoints → 看 metrics/logs；失败按 `rollout undo` 或 Git revert 处理。

## 关键命令与配置

### Namespace 与 Pod Security

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: shop
  labels: {pod-security.kubernetes.io/enforce: restricted}  # 需集群启用 PSA
```
### Deployment spec：生产字段一次写全

```yaml
spec:   # 完整对象还需 apiVersion/kind/metadata
  replicas: 3
  strategy:
    type: RollingUpdate
    rollingUpdate: {maxSurge: 1, maxUnavailable: 0}  # 先起新 Pod 再停旧 Pod
  progressDeadlineSeconds: 600
  selector:
    matchLabels: {app.kubernetes.io/name: api, app.kubernetes.io/instance: shop-prod}
  template:
    metadata:
      labels: {app.kubernetes.io/name: api, app.kubernetes.io/instance: shop-prod, app.kubernetes.io/version: "1.8.3"}
      annotations: {prometheus.io/scrape: "true", prometheus.io/port: "9090", prometheus.io/path: /metrics}
    spec:
      serviceAccountName: api
      imagePullSecrets: [{name: regcred}]
      terminationGracePeriodSeconds: 30
      securityContext: {runAsNonRoot: true, runAsUser: 1000, fsGroup: 1000, seccompProfile: {type: RuntimeDefault}}
      containers:
        - name: api
          image: registry.example.com/shop/api@sha256:REPLACE_ME  # digest 比 tag 可复现
          ports: [{name: http, containerPort: 8080}, {name: metrics, containerPort: 9090}]
          resources:
            requests: {cpu: 250m, memory: 256Mi}   # requests 决定 scheduling 与 QoS
            limits:   {cpu: 500m, memory: 512Mi}   # memory limit 过低会 OOMKilled
          securityContext: {allowPrivilegeEscalation: false, readOnlyRootFilesystem: true, capabilities: {drop: [ALL]}}
          startupProbe: {httpGet: {path: /health/startup, port: http}, periodSeconds: 5, failureThreshold: 30}
          readinessProbe: {httpGet: {path: /health/ready, port: http}, periodSeconds: 5}
          livenessProbe: {httpGet: {path: /health/live, port: http}, periodSeconds: 10}
          lifecycle: {preStop: {exec: {command: ["sh", "-c", "sleep 10"]}}}
          volumeMounts: [{name: tmp, mountPath: /tmp}]
      volumes: [{name: tmp, emptyDir: {}}]
```
`readOnlyRootFilesystem: true` 要求把所有写路径挂成 `emptyDir`/PVC；否则程序一启动就因权限失败。probe 的取舍：readiness 用"能否服务请求"，liveness 只判断"进程是否卡死"，不要把数据库连通性放进 liveness。
### ConfigMap、Secret 与 Service

```yaml
apiVersion: v1
kind: ConfigMap
metadata: {name: api-config, namespace: shop}
data: {LOG_LEVEL: info, APP_MODE: production}
---
apiVersion: v1
kind: Service
metadata: {name: api, namespace: shop}
spec:
  type: ClusterIP
  selector: {app.kubernetes.io/name: api, app.kubernetes.io/instance: shop-prod}
  ports: [{name: http, port: 80, targetPort: http}]
```

```bash
# Secret 由受控流程创建，不把明文写进仓库
kubectl create secret generic api-secret -n shop --from-file=API_KEY=/secure/path/api-key
kubectl create secret docker-registry regcred -n shop \
  --docker-server=registry.example.com --docker-username=robot --docker-password="$REGISTRY_TOKEN"
```
Secret 的 `data` 只是 base64，不是加密；能读 Secret 的人都能解码。生产应使用 External Secrets/Vault 等注入，见 [Secrets 管理](../01-cicd-gitops/04-secrets-management.md)。ConfigMap/Secret 变更**不会自动触发 Deployment rolling update**：要么用 Helm 的 checksum 注解，要么显式 `kubectl rollout restart`，并接受它不 revert 旧配置。

### PDB、HPA 与 NetworkPolicy

```yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata: {name: api, namespace: shop}
spec:
  minAvailable: 2                 # 3 个 replica 时最多主动 eviction 1 个
  selector: {matchLabels: {app.kubernetes.io/name: api, app.kubernetes.io/instance: shop-prod}}
---
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata: {name: api, namespace: shop}
spec:
  scaleTargetRef: {apiVersion: apps/v1, kind: Deployment, name: api}
  minReplicas: 3
  maxReplicas: 12
  metrics: [{type: Resource, resource: {name: cpu, target: {type: Utilization, averageUtilization: 70}}}]
---
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata: {name: api-traffic, namespace: shop}
spec:
  podSelector: {matchLabels: {app.kubernetes.io/name: api}}
  policyTypes: [Ingress, Egress]   # 未列出的方向一律拒绝
  ingress:
    - from:
        - namespaceSelector: {matchLabels: {kubernetes.io/metadata.name: ingress-nginx}}
          podSelector: {matchLabels: {app.kubernetes.io/name: ingress-nginx}}
      ports: [{protocol: TCP, port: 8080}]
  egress:   # 仅示例 DNS；数据库等依赖需按实际追加
    - to:
        - namespaceSelector: {matchLabels: {kubernetes.io/metadata.name: kube-system}}
          podSelector: {matchLabels: {k8s-app: kube-dns}}
      ports: [{protocol: UDP, port: 53}, {protocol: TCP, port: 53}]
```

HPA 依赖 metrics-server 和容器 `requests`；没有 requests 时 CPU 利用率无法计算。NetworkPolicy 需要 CNI 支持（Calico/Cilium 等），Flannel 默认不执行；写完必须用测试 Pod 验证 DNS 和跨 namespace 访问，否则"策略生效"只是错觉。

### Ingress 与外部入口

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: api
  namespace: shop
  annotations: {nginx.ingress.kubernetes.io/proxy-body-size: "8m"}   # controller 相关
spec:
  ingressClassName: nginx
  tls: [{hosts: [api.example.com], secretName: api-tls}]   # Secret 由证书流程创建
  rules:
    - host: api.example.com
      http:
        paths:
          - {path: /, pathType: Prefix, backend: {service: {name: api, port: {name: http}}}}
```

Ingress 只描述路由，实际生效依赖已安装的 ingress controller 和 DNS。annotation 是 controller 私有的，换 controller 必须重验；不要把它当成 Kubernetes 标准 API。

### Release、Rollback 与 Troubleshooting

```bash
kubectl diff -f deploy/                                  # 先看会改什么
kubectl apply --server-side -f deploy/
kubectl rollout status deployment/api -n shop --timeout=120s
kubectl get endpointslices -n shop -l kubernetes.io/service-name=api
kubectl rollout history deployment/api -n shop
kubectl rollout undo deployment/api -n shop --to-revision=3
kubectl rollout restart deployment/api -n shop           # 仅重启，不 rollback 配置
kubectl logs -n shop deploy/api --previous               # 看崩溃前的日志
```

`kubectl rollout undo` 只 rollback Deployment 的 Pod 模板，**不会 rollback ConfigMap、Secret、CRD、PVC 或数据库 schema**。涉及这些变更时，rollback 计划必须单独设计；数据库迁移见 `03-database/`。
## 决策与取舍

| 维度 | 原生 manifests | Kustomize | Helm |
| --- | --- | --- | --- |
| 环境差异 | 复制文件，易漂移 | base + overlay，patch 可审查 | values 分层，参数即契约 |
| release/rollback | 只靠 `rollout undo` | 同原生 | release revision，一键 rollback |
| 分发与依赖 | 手工拷贝 | 可复用 base，但跨团队分发弱 | 打包、OCI、子 chart 依赖 |
| 可读性/debugging | 所见即所得 | 需理解 patch 合并 | 需理解模板与 values 合并 |
| 适用场景 | 小型、稳定、学习 | 内部多环境、平台 base | 对外分发、多团队、第三方依赖 |

选择顺序建议：先用原生 YAML 把字段写对；环境开始分叉时上 Kustomize；需要分发、依赖或 release 历史时再上 Helm。GitOps 三者都能接，ArgoCD 的差异对比方式不同，见 [GitOps 与 ArgoCD](../01-cicd-gitops/03-gitops-argocd.md)。

## 常见坑 / 反模式

| 症状 | 原因 | 修复 |
| --- | --- | --- |
| Service 的 Endpoints 为空 | selector 与 Pod labels 不一致，或 readiness 一直失败 | 对比 labels；`kubectl get endpointslices` 与 `describe pod` |
| Pod 反复重启，日志正常 | liveness probe 过激或检查了外部依赖 | 放宽阈值；liveness 只判进程，依赖放 readiness |
| `OOMKilled` | memory limit 太低，或应用有泄漏 | 看 `lastState`；按实际用量调 limit，修泄漏 |
| rollout 一直不完成 | `maxUnavailable: 0` 但集群没容量，或 readiness 不通过 | 加节点/调 surge；`rollout status` 看卡点 |
| 上了 NetworkPolicy 后 DNS 失败 | egress 没放行 53 端口 | 放行 kube-dns 的 UDP/TCP 53 |
| ConfigMap 改了但 Pod 没变 | 配置变更不触发 rolling update | checksum 注解或 `rollout restart` |
| Ingress 502/404 | backend 名称/port 错误，或 pathType 不匹配 | 检查 Service 的 port name 与 controller 日志 |
| 节点 drain 卡住 | PDB 的 minAvailable 等于 replica 数 | 留出至少 1 个可 eviction 的 replica |

另一个反模式是 `image: repo/app:latest` + `imagePullPolicy: Always`：每次重启可能拉到不同代码，rollback 也失去意义。用 digest 或 immutable tag，并在 CI 中把 digest 写进交付物，见 [Pipeline 设计](../01-cicd-gitops/01-pipeline-design.md)。

## 动手练习

前置：kind 多节点集群（至少 1 个 worker）、kubectl、metrics-server（HPA 部分可选）。

1. 创建 `shop` namespace、ConfigMap、Secret、Deployment、Service，用 `kubectl port-forward` 访问；确认 Endpoints 非空。
2. 把 readiness 路径改成不存在的 `/health/nope`，重新 apply，观察 rollout 卡住、Endpoints 被摘除；改回后恢复。
3. 用一个不存在的 image 触发 rolling update，`kubectl rollout status` 超时；执行 `kubectl rollout undo`，确认 Pod 恢复 Ready。
4. 应用 NetworkPolicy，启动 `busybox` 测试 Pod，验证 DNS 可解析、其他 namespace 访问被拒绝；再给 worker 打 label，让 api 通过 nodeSelector 落到该节点并 `kubectl drain`，观察 PDB 如何限制 eviction。

验收标准：

- [ ] Deployment 的三个 probe、requests/limits、非 root、`readOnlyRootFilesystem` 全部生效。
- [ ] 破坏 readiness 时 Endpoints 变空但 Pod 不被重启；恢复后自动回到 Endpoints。
- [ ] rollback 后 `kubectl rollout history` 能看到对应 revision，Pod 恢复 Ready。
- [ ] NetworkPolicy 生效后 DNS 仍可用、未授权访问被拒绝；能解释 PDB 阻塞 drain 时该加 replica 还是放宽 budget。

## 自检清单

- [ ] 能画出 Ingress → Service → EndpointSlice → Pod 的解析链，并据此 troubleshooting。
- [ ] 知道 Deployment selector 不可变，版本号只放普通 labels。
- [ ] 能区分 readiness、liveness、startup 的失败后果。
- [ ] 知道 HPA、PDB、NetworkPolicy 各自依赖什么前置条件。
- [ ] 能说清 `rollout undo` 不 rollback 哪些东西，并给出原生/Kustomize/Helm 的选择及迁移路径。

## 对应 skill 与延伸阅读

- 源 skill：`~/.agents/skills/k8s-manifest-generator/`（`SKILL.md`、`references/deployment-spec.md`、`references/service-spec.md`、`references/details.md`）
- [Kubernetes Deployment](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/)
- [Configure Liveness, Readiness and Startup Probes](https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/)
- [Resource Management for Pods and Containers](https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/)
- [Pod Security Standards](https://kubernetes.io/docs/concepts/security/pod-security-standards/)
- [Network Policies](https://kubernetes.io/docs/concepts/services-networking/network-policies/)
- 相关：[Pipeline 设计](../01-cicd-gitops/01-pipeline-design.md)、[GitOps 与 ArgoCD](../01-cicd-gitops/03-gitops-argocd.md)、[Observability](../04-observability/README.md)、[Helm](01-helm.md)
