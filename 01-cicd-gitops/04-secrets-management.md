# Secret 管理：让凭据离开 Git、日志和镜像层

## 一句话定位

当流水线和 GitOps 已经能自动部署（见 [GitLab CI](02-gitlab-ci.md)、[GitOps 与 ArgoCD](03-gitops-argocd.md)），这篇解决最后一个高风险环节：密码、token、证书放在哪里，如何注入、轮换、审计，以及泄露后如何止损。

## 学习目标

- 画出 secret 从创建到销毁的生命周期，并识别主要泄露路径。
- 在 CI 中安全注入 secret，避免日志、构建参数和产物泄露。
- 用 Vault、AWS Secrets Manager 和 Kubernetes Secret 解决不同层的问题。
- 用 External Secrets Operator 把外部 secret 同步进集群而不提交明文。
- 设计轮换、最小权限和审计，能处理一次已发生的泄露。

## 核心概念 / 心智模型

Secret 的风险不在"存储"单点，而在**它经过的每一跳**：

| 暴露面 | 典型场景 | 缓解 |
| --- | --- | --- |
| Git 历史 | `.env`、Helm values、测试 fixture 明文 | secret scanning、提交前拦截、泄露后轮换 |
| CI 日志 | `echo $TOKEN`、`set -x`、错误堆栈 | 禁止打印、mask、缩短日志保留 |
| 构建层 | `docker build --build-arg`、`COPY .env` | BuildKit secret mount、`.dockerignore` |
| 产物 | 打包进 jar/前端 bundle、上传 artifacts | 构建时注入、运行期读取 |
| Runner/节点 | 被入侵的 runner、共享缓存、临时磁盘 | 隔离 runner、临时凭据、最小权限 |
| 集群 | etcd 未加密、过宽 RBAC、Secret 挂载 | 静态加密、namespace 隔离、只读挂载 |
| 人员/第三方 | 过度共享、离职未撤销、供应商访问 | 审计、短期 token、定期复核 |

心智模型：**secret 应该是短命的、按需获取的、可审计的**。长期静态 secret（永不轮换的 AWS key、共享数据库密码）把一次泄露放大成永久失守。

生命周期：

```text
创建/生成 → 存入 secret store → 授权引用 → 运行时注入 → 使用 → 轮换 → 撤销旧值 → 审计
```

## 标准工作流

1. **分类**：区分必须人工保管的根凭据、可自动轮换的应用凭据、可动态生成的数据库凭据。
2. **存储**：应用凭据放 Vault/AWS Secrets Manager；集群内只保留短期同步出来的 Kubernetes Secret。
3. **注入**：CI 用 OIDC/短期 token 在运行时读取；K8s 用 ExternalSecret 或 CSI driver 挂载。
4. **最小权限**：每个应用/环境一个身份，只允许读自己的路径/ARN/namespace。
5. **轮换**：优先自动轮换；不能自动的至少定期手动轮换，并设计双凭据过渡。
6. **审计**：开启 store 的审计日志，监控异常读取；定期扫描仓库历史。
7. **泄露响应**：先撤销/轮换，再清理历史；只删 commit 不能消除已复制的凭据。

决策点：**这个 secret 谁能读**、**寿命多长**、**如何轮换而不停机**、**泄露后多快能撤销**。

## 关键命令与配置

### HashiCorp Vault

```bash
# 仅用于本地学习；生产必须用持久化存储、TLS 和正式 unseal 流程
vault server -dev
export VAULT_ADDR='http://127.0.0.1:8200'
export VAULT_TOKEN='root'

# dev server 已在 secret/ 挂载 kv-v2，无需再 enable
vault kv put secret/database/config username=app password='S3cure!'
vault kv get -field=password secret/database/config
```

策略只授予所需路径的读权限：

```hcl
# db-read.hcl
path "secret/data/database/config" {
  capabilities = ["read"]
}
```

```bash
vault policy write db-read db-read.hcl
vault token create -policy=db-read -ttl=1h
# 用该 token 读允许路径成功，读其他路径应返回 403
```

生产环境不要让 CI 持有长期 `VAULT_TOKEN`：用 Vault 的 JWT/OIDC 或 Kubernetes auth 换取短期 token，并绑定到具体 role。

### AWS Secrets Manager

```bash
aws secretsmanager get-secret-value \
  --secret-id production/database/password \
  --query SecretString --output text
```

在 CI 中读取后必须立即遮蔽，且不要再次输出：

```yaml
- name: Load secret
  run: |
    SECRET=$(aws secretsmanager get-secret-value \
      --secret-id production/database/password \
      --query SecretString --output text)
    echo "::add-mask::$SECRET"          # GitHub Actions；其他平台用等价机制
    echo "DB_PASSWORD=$SECRET" >> "$GITHUB_ENV"
```

IAM 只允许读特定 secret（ARN 末尾的 `-*` 用于版本后缀）：

```json
{"Effect": "Allow", "Action": "secretsmanager:GetSecretValue",
 "Resource": "arn:aws:secretsmanager:us-east-1:123456789012:secret:production/database/password-*"}
```

### Kubernetes Secret：安全创建

`base64` 只是编码，不是加密。创建时避免把值写进 shell history 或进程参数：

```bash
umask 077
read -rsp "DB password: " DB_PASSWORD; echo
printf '%s' "$DB_PASSWORD" > /tmp/db-password
unset DB_PASSWORD

kubectl create secret generic db-credentials \
  --from-file=password=/tmp/db-password \
  --dry-run=client -o yaml | kubectl apply -f -

shred -u /tmp/db-password    # 尽力清理；tmpfs/日志型文件系统不保证
```

不推荐 `--from-literal=password=...`：值会进入 shell history，并可能出现在进程列表。创建后验证：

```bash
kubectl get secret db-credentials -o jsonpath='{.data.password}' | base64 -d | wc -c
```

### External Secrets Operator

`SecretStore` 定义如何访问 Vault；`ExternalSecret` 声明要同步哪些字段。集群里只有 ESO 生成的 Secret，Git 中没有明文。

```yaml
apiVersion: external-secrets.io/v1beta1
kind: SecretStore
metadata:
  name: vault-backend
  namespace: production
spec:
  provider:
    vault:
      server: "https://vault.example.com:8200"
      path: "secret"
      version: "v2"
      auth:
        kubernetes:
          mountPath: "kubernetes"
          role: "production"
---
apiVersion: external-secrets.io/v1beta1
kind: ExternalSecret
metadata:
  name: db-credentials
  namespace: production
spec:
  refreshInterval: 1h
  secretStoreRef:
    name: vault-backend
    kind: SecretStore
  target:
    name: db-credentials
    creationPolicy: Owner
  data:
    - secretKey: username
      remoteRef:
        key: database/config
        property: username
    - secretKey: password
      remoteRef:
        key: database/config
        property: password
```

`refreshInterval` 到期会更新 Secret，但**不会自动重启 Pod**；需要 Reloader、rolling 重启或应用支持热加载。ESO 的 API 版本随版本演进（`v1beta1`/`v1`），部署前按当前官方文档确认。

### 轮换

自动轮换优先：AWS Secrets Manager 的 Lambda 轮换、Vault 动态数据库凭据。手动轮换遵循双凭据过渡：

1. 生成新凭据，在存储端同时保留新旧两个有效值。
2. 更新 secret store。
3. rolling 重启/重载应用，确认新值生效。
4. 观察错误率和连接数，确认无旧值流量。
5. 撤销旧凭据，记录轮换时间和操作者。

数据库密码轮换要协调连接池和只读副本；迁移相关风险见 [数据库迁移](../03-database/01-migrations.md)。

## 决策与取舍

| 方案 | 定位 | 优点 | 代价 | 适用 |
| --- | --- | --- | --- | --- |
| HashiCorp Vault | 集中式 secret 平台 | 动态凭据、细粒度 policy、审计强 | 运维复杂、需 unseal/HA | 多环境多团队、需要动态 secret |
| AWS Secrets Manager | AWS 原生托管 | 托管、与 RDS 轮换集成、IAM | 绑定 AWS、按 secret 计费 | AWS 上的应用和数据库 |
| Kubernetes Secret | 集群内载体 | 原生、Pod 直接引用 | 默认仅 base64；RBAC/etcd 风险 | 运行期注入，不作为唯一可信源 |
| Sealed Secrets | Git 内加密 | 可提交密文、无需外部 store | 集群私钥丢失则无法解密；轮换弱 | 小团队、简单 GitOps |
| External Secrets Operator | 同步桥 | Git 中无明文、可对接多后端 | 多一个控制器和故障点 | 已用 Vault/AWS 的 GitOps |

## 常见坑 / 反模式

| 症状 | 原因 | 修复 |
| --- | --- | --- |
| 仓库扫描发现明文 secret | `.env`/values 被提交，历史仍在 | 立即轮换；清理历史；加 pre-commit 和 CI 扫描 |
| 镜像历史里有密码 | `--build-arg` 传入 secret，层被固化 | 用 BuildKit `--mount=type=secret`；不要 COPY `.env` |
| CI 日志出现 token | `set -x`、`echo`、错误信息打印请求头 | 关闭 xtrace；mask；审查第三方脚本输出 |
| masked 变量仍泄露 | 变量被拼接/编码/多行，mask 匹配不到 | 不打印；用 file 变量；缩短 token 寿命 |
| Secret 更新后应用仍用旧值 | 环境变量在容器启动时固定 | 挂载文件 + 热加载，或触发 rolling 重启 |
| 任何 Pod 都能读 Secret | namespace 内 RBAC 过宽、默认 SA 权限大 | 限制 `get secrets` 到具体 SA/资源名 |
| 轮换后大面积 500 | 新旧凭据不兼容、连接池缓存 | 双凭据过渡、分批重启、监控认证失败 |

## 动手练习

本地完成，不需要云账号：

1. 启动 Vault dev server，确认 `secret/` 已挂载 `kv-v2`，写入 `secret/database/config` 的 `username`/`password`。
2. 写一个只允许读 `secret/data/database/config` 的 policy，创建 1 小时 token。
3. 用该 token 读取允许路径（应成功），再读 `secret/other`（应 403）。记录两次返回码。
4. 用"安全创建"示例在 kind 集群创建 `db-credentials`，然后：
   - `kubectl get secret` 确认存在；
   - 解码验证值正确；
   - 创建一个只允许 `get` 该 Secret 名的 Role/RoleBinding，用 `kubectl auth can-i` 验证越权被拒。

**验收标准**：

- Vault policy 的允许/拒绝行为与预期一致，能展示 403 证据。
- Kubernetes Secret 的创建过程没有把密码写进 shell history。
- RBAC 验证显示目标 ServiceAccount 只能读指定 Secret，不能 `list` 全部。
- 能解释为什么 `base64 -d` 能还原 Secret，因此它不是加密方案。

## 自检清单

- [ ] Git 中没有任何明文凭据，历史也经过扫描。
- [ ] CI 使用短期身份（OIDC/JWT），没有长期云 access key。
- [ ] 每个环境/应用有独立的 secret 和最小权限策略。
- [ ] Kubernetes Secret 有 etcd 静态加密和受限 RBAC。
- [ ] 轮换有负责人、周期和双凭据过渡方案。
- [ ] 审计日志开启并有人查看异常读取；泄露响应遵循先轮换、再清理。

## 对应 skill 与延伸阅读

- 源 skill：`/root/.agents/skills/secrets-management/SKILL.md`（Vault、AWS Secrets Manager、GitHub/GitLab 变量、轮换、ESO、扫描）。
- [Vault 文档](https://developer.hashicorp.com/vault/docs)
- [Vault KV v2](https://developer.hashicorp.com/vault/docs/secrets/kv/kv-v2)
- [AWS Secrets Manager 轮换](https://docs.aws.amazon.com/secretsmanager/latest/userguide/rotating-secrets.html)
- [Kubernetes Secret 与静态加密](https://kubernetes.io/docs/concepts/configuration/secret/)
- [External Secrets Operator](https://external-secrets.io/)
- [Sealed Secrets](https://github.com/bitnami-labs/sealed-secrets)
- [TruffleHog](https://github.com/trufflesecurity/trufflehog)
- 相关文档：[流水线设计](01-pipeline-design.md)、[GitLab CI](02-gitlab-ci.md)、[GitOps 与 ArgoCD](03-gitops-argocd.md)、[数据库迁移](../03-database/01-migrations.md)
