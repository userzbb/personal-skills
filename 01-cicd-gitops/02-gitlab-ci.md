# GitLab CI：从 `.gitlab-ci.yml` 到可排障的流水线

## 一句话定位

当你已经想清楚阶段和 gate（见 [流水线设计](01-pipeline-design.md)），这篇负责把它写成可维护、可缓存、可并行、能在 runner 上稳定运行的 GitLab CI 配置。

## 学习目标

- 解释 pipeline → stage → job 的关系，以及 runner 如何挑选并执行 job。
- 用 `rules` 控制何时创建 job，用 `needs` 建立 DAG 并缩短反馈时间。
- 区分 cache 与 artifacts，知道各自存在哪里、什么时候会丢。
- 写出带 Docker 构建、Kubernetes 部署、environment、review app 的配置。
- 按症状排查 runner 与 cache 问题，而不是盲目重跑。

## 核心概念 / 心智模型

GitLab CI 的执行模型：

```mermaid
flowchart LR
  C[commit / MR] --> P[Pipeline]
  P --> S1[stage: build]
  P --> S2[stage: test]
  P --> S3[stage: deploy]
  S1 --> R[Runner]
  S2 --> R
  S3 --> R
  R --> E[Executor: docker / k8s / shell]
```

必须分清的几组概念：

| 概念 | 作用 | 关键事实 |
| --- | --- | --- |
| stage | 默认顺序屏障 | 同 stage 的 job 并行；下一 stage 等上一 stage 全部成功 |
| `needs` | 打破 stage 顺序的 DAG | 只等指定 job；可跨 stage 提前开始 |
| `rules` | 是否创建 job | 自上而下首个匹配生效；替代 `only/except` |
| cache | 加速重复下载/编译 | 默认存 runner 本地，可能 miss；不保证存在 |
| artifacts | 在 job 间传递文件 | 由 GitLab 存储，下游 job 默认下载；可设过期 |
| environment | 部署目标与记录 | 提供 URL、历史、停止动作；不是资源本身 |

心智模型：**cache 是性能优化，artifacts 是正确性依赖**。需要保证下游拿到的文件用 artifacts；可以重建的依赖目录才用 cache。

## 标准工作流

1. MR 打开：`rules` 创建 build、test 等非部署 job；安全扫描可按团队模板加入。
2. 合并到 main：创建完整 pipeline，构建镜像并推送。
3. 部署 staging：`environment: staging`，跑 smoke/E2E。
4. 生产：manual job 或受保护环境审批；`resource_group` 保证串行。
5. MR 预览：review app 按分支创建，合并/关闭后自动停止（`on_stop`）。
6. 失败：先看 job log 的 cache/artifact 提示，再决定重跑、清缓存还是改配置。

决策点：**这个 job 在哪些 ref 上跑**（rules）、**它依赖谁的产物**（needs/artifacts）、**它是否允许并发**（resource_group）、**失败是否阻塞**（allow_failure）。

## 关键命令与配置

以下配置覆盖常用能力，按注释理解即可；镜像版本、runner tag、集群凭据需按环境替换。

```yaml
# 只对 MR 和默认分支建 pipeline，避免重复的 branch pipeline
workflow:
  rules:
    - if: $CI_PIPELINE_SOURCE == "merge_request_event"
    - if: $CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH

stages: [build, test, package, deploy]

default:
  image: node:20
  interruptible: true          # 新 commit 可取消旧 pipeline
  tags: [docker]               # 必须匹配 runner 的 tag
  cache:
    key:
      files: [package-lock.json]   # lockfile 变则换 key
    paths: [node_modules/]
    policy: pull-push

build:
  stage: build
  script:
    - npm ci
    - npm run build
  artifacts:
    paths: [dist/]
    expire_in: 1 day

test:unit:
  stage: test
  needs: [build]
  script: [npm run lint, npm test]
  artifacts:
    when: always
    reports:
      junit: junit.xml
      coverage_report: {coverage_format: cobertura, path: coverage/cobertura-coverage.xml}

package:
  stage: package
  needs: [test:unit]
  rules: [{if: '$CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH'}]
  image: docker:24
  services: [docker:24-dind]
  variables:
    DOCKER_TLS_CERTDIR: "/certs"
  before_script:
    - echo "$CI_REGISTRY_PASSWORD" | docker login -u "$CI_REGISTRY_USER" --password-stdin "$CI_REGISTRY"
  script:
    - docker build -t "$CI_REGISTRY_IMAGE:$CI_COMMIT_SHA" .
    - docker push "$CI_REGISTRY_IMAGE:$CI_COMMIT_SHA"

# 用 YAML 锚点复用部署前置；也可用 extends 或 !reference
.deploy:
  image: bitnami/kubectl:1.31
  before_script:
    - kubectl config set-cluster k8s --server="$KUBE_URL" --certificate-authority="$KUBE_CA_CERT_FILE" --embed-certs=true
    - kubectl config set-credentials ci --token="$KUBE_TOKEN"
    - kubectl config set-context ci --cluster=k8s --user=ci
    - kubectl config use-context ci

deploy:staging:
  extends: .deploy
  stage: deploy
  rules:
    - if: $CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH
  environment: {name: staging, url: https://staging.example.com}
  script:
    - kubectl apply -f k8s/ -n staging
    - kubectl rollout status deploy/app -n staging

deploy:review:
  extends: .deploy
  stage: deploy
  rules:
    - if: $CI_PIPELINE_SOURCE == "merge_request_event"
  environment:
    name: review/$CI_COMMIT_REF_SLUG
    url: https://$CI_COMMIT_REF_SLUG.review.example.com
    on_stop: stop:review
    auto_stop_in: 2 days
  script:
    - export REVIEW_NS="review-$(echo "$CI_COMMIT_REF_SLUG" | cut -c1-55)"
    - kubectl create namespace "$REVIEW_NS" --dry-run=client -o yaml | kubectl apply -f -
    - kubectl apply -f k8s/ -n "$REVIEW_NS"
    - kubectl rollout status deploy/app -n "$REVIEW_NS"

stop:review:
  extends: .deploy
  stage: deploy
  rules: [{if: '$CI_PIPELINE_SOURCE == "merge_request_event"', when: manual, allow_failure: true}]
  environment: {name: "review/$CI_COMMIT_REF_SLUG", action: stop}
  script:
    - export REVIEW_NS="review-$(echo "$CI_COMMIT_REF_SLUG" | cut -c1-55)"
    - kubectl delete namespace "$REVIEW_NS" --ignore-not-found

deploy:production:
  extends: .deploy
  stage: deploy
  needs: [deploy:staging]
  rules:
    - if: $CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH
      when: manual
      allow_failure: false
  environment: {name: production, url: https://app.example.com}
  resource_group: production       # 同一环境一次只跑一个部署
  script:
    - kubectl set image deploy/app app="$CI_REGISTRY_IMAGE:$CI_COMMIT_SHA" -n production
    - kubectl rollout status deploy/app -n production --timeout=10m
```

几个容易忽略的点：

- **`needs` 默认下载依赖 job 的 artifacts**；若只要顺序不要文件，加 `artifacts: false`。
- **`resource_group` 是跨 pipeline 的锁**，不是 stage 内并行限制；生产部署必须设置。
- **environment + `on_stop`/`action: stop`** 才会在 GitLab 里形成可停止的 review app；只写 URL 不会自动清理。
- **`rules` 中 `when: manual` 仍会等待**；要给审批人通知和超时策略，否则 pipeline 静默悬挂。
- **`include`/`extends`**：`include: local/template/project` 复用配置，`extends` 覆盖键；模板随 GitLab 版本变化，需锁定。
- **protected/masked variables**：protected 只注入受保护 ref；masked 只隐藏符合格式的单行值，拼接/编码会绕过；证书用 file 类型。

## 决策与取舍

| 选择 | 适用 | 代价/风险 |
| --- | --- | --- |
| cache 依赖目录 | `node_modules`、`vendor`、包管理器缓存 | 跨 runner 可能 miss；不应作为正确性依赖 |
| artifacts 传构建产物 | `dist/`、二进制、测试报告 | 占用存储；默认下游全量下载，注意 `expire_in` |
| shared runner | 通用构建、开源项目 | 资源竞争；敏感部署不宜 |
| group/project runner | 需要固定网络、GPU、更大机器 | 运维成本；需自己升级和监控 |
| Kaniko/Buildah | 无特权构建、K8s executor | 缓存/兼容性需额外配置 |

## 常见坑 / 反模式

| 症状 | 原因 | 修复 |
| --- | --- | --- |
| 每次 pipeline 都重新 `npm ci` | cache key 用了 `$CI_COMMIT_SHA`，每次都是新 key | 用 lockfile 的 `cache:key:files` 或 `${CI_COMMIT_REF_SLUG}` |
| 下游 job 找不到 `dist/` | 把构建产物放进了 cache 而非 artifacts | 构建产物用 artifacts；cache 只放可重建依赖 |
| 受保护变量在分支上为空 | protected variable 只在受保护分支/tag 可用 | 保护 `main`/`develop`，或把变量放到正确的 environment scope |
| Docker build 报 TLS/daemon 错误 | dind 未启用 privileged 或证书目录配置不对 | 配置 `DOCKER_TLS_CERTDIR`；或改用 Kaniko |
| `needs` 指向的 job 被 rules 跳过 | DAG 依赖了不存在的 job，pipeline 创建失败 | 让依赖 job 的 rules 对齐，或用 `needs:optional` |

### Runner 与 cache 排障

cache 出问题的典型日志是 `Checking cache for <key>...` 后跟 `WARNING: file does not exist` 或直接 `cache not found`。按顺序排查：

1. **job 是否落在同一 runner**：本地 cache 存在 runner 的磁盘上。共享 runner 池或 autoscaling 环境下，下一次可能换机器。看 job log 顶部的 runner 名称/ID。
2. **是否配置了分布式 cache**：多 runner 需要 S3/GCS/Azure 等共享存储。检查 runner 的 `config.toml`：

   ```bash
   gitlab-runner list
   gitlab-runner verify
   sudo grep -A8 '\[runners.cache\]' /etc/gitlab-runner/config.toml
   ```

3. **key 是否稳定**：`$CI_COMMIT_SHA`、`$CI_JOB_ID` 会让每次 key 都不同；分支间是否要共享由你决定。
4. **policy 是否只 pull 不 push**：所有 job 都是 `policy: pull` 时，没有任何 job 上传 cache。
5. **路径是否相对项目目录**：`paths` 相对 `$CI_PROJECT_DIR`；写在子目录里的文件要用相对路径。
6. **job 是否在缓存上传前失败**：cache 在 job 结束时归档；失败得太早可能没有上传。
7. **确认不是 artifacts 问题**：cache 不保证存在，关键产物一律用 artifacts；受保护分支的 cache 隔离也可能是预期行为。

## 动手练习

在一个测试 GitLab 项目（可用本地 GitLab 或 gitlab.com 私有项目）完成：

1. 用上面的 YAML 建 pipeline，让 `build` 产出 `dist/`，`test:unit` 通过 `needs` 读取它。
2. 连续跑两次 pipeline，确认第二次 `npm ci` 命中 cache（日志出现 `Successfully extracted cache`）。
3. 把 cache key 改成 `$CI_COMMIT_SHA`，再跑一次，观察 cache miss 并解释原因。
4. 制造两个 pipeline 同时进入 `deploy:production`，确认 `resource_group` 让它们排队而不是并发。
5. 建一个 MR，确认 review app 创建；关闭 MR 后手动执行 `stop:review`，确认 namespace 被删除。

**验收标准**：

- 能指着 job log 说明 cache 命中/未命中的证据。
- `dist/` 通过 artifacts 传递，删除 cache 后 pipeline 仍能成功。
- 生产部署不会并发执行，审批 job 有明确的手动触发记录。
- review app 的环境 URL 可访问，停止 job 执行后资源被清理。
- 能说出一次 cache miss 的三个可能原因及对应检查命令。

## 自检清单

- [ ] 镜像使用具体 tag，生产用 commit SHA 或 digest，不用 `latest`。
- [ ] cache 与 artifacts 的职责没有混用。
- [ ] 关键 job 的 `needs` 与 `rules` 一致，不会引用被跳过的 job。
- [ ] runner 的 tag、executor、cache 后端与配置一致；review app 有 `on_stop`，protected/masked variables 只在正确 ref 注入。

## 对应 skill 与延伸阅读

- 源 skill：`/root/.agents/skills/gitlab-ci-patterns/SKILL.md`（基础 pipeline、Docker、Terraform、缓存、动态子 pipeline）。
- [GitLab CI/CD YAML 参考](https://docs.gitlab.com/ee/ci/yaml/)
- [`rules`](https://docs.gitlab.com/ee/ci/yaml/#rules) 与 [`needs`](https://docs.gitlab.com/ee/ci/yaml/#needs)
- [Cache 与 artifacts](https://docs.gitlab.com/ee/ci/caching/)
- [GitLab Runner 配置](https://docs.gitlab.com/runner/configuration/advanced-configuration/)
- [Review apps](https://docs.gitlab.com/ee/ci/review_apps/)
- 相关文档：[流水线设计](01-pipeline-design.md)、[GitOps 与 ArgoCD](03-gitops-argocd.md)、[Secret 管理](04-secrets-management.md)、[原生 Manifests](../02-kubernetes-delivery/02-manifests.md)
