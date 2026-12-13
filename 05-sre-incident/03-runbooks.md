# Runbook：让 on-call 的人不必临场设计处置方案

## 一句话定位

Runbook 是给"已经收到 alert、正在压力下操作"的人看的步骤文档：每条 action 对应一条可复制的命令、一个 expected result 和一条 failure branch，目标是让没参与过该系统设计的同事也能在几分钟内完成标准处置。

## 学习目标

- 用四个问题判断一项操作该写成 runbook、playbook 还是 checklist。
- 按 Trigger → Preconditions → Steps → Verification → Rollback → Escalation 的结构写出可执行流程。
- 把危险操作改造成"read-only 检查 → 明确 target → 二次 confirmation → reversible"的安全序列。
- 用 drill、版本管理和 alert 直链让 runbook 不腐烂。
- 识别并删除"看起来专业、实际没法照做"的步骤。

## 核心概念 / 心智模型

### Runbook 是操作界面，不是知识库

凌晨两点被叫醒的人认知资源很少。他需要的不是架构背景，而是"现在敲什么、看到什么算成功、失败找谁"。所以 runbook 的默认读者是**没参与过系统设计的人**，不是作者自己。背景知识放链接里，步骤放正文。

### 三种文档的分工

| 类型 | 回答的问题 | 形态 | 例子 |
| --- | --- | --- | --- |
| Runbook | 这个已知问题具体怎么处置？ | 线性 steps + 命令 + expected result | 把 checkout rollback 到上一版本 |
| Playbook | 这类症状可能是什么，先查哪条？ | 决策树，分支到具体 runbook | 支付成功率下降排查 |
| Checklist | 人容易漏掉什么？ | 勾选项，无分支 | release 前检查、on-call handoff |
| 自动化 | 能否不叫人？ | 脚本 / Operator | 自动扩容、自动 rollback |

### 什么值得写成 runbook

同时满足以下多数条件：会重复发生或后果高、有时间压力、步骤顺序重要且容易错、需要特定 permission 或工具、有明确的成功判据和 rollback 方式。反例：一次性排障、架构说明、纯管理策略——这些写成文档也会在第一次用时失效。

### 解剖结构

```mermaid
flowchart LR
  A[alert / incident] --> B{Trigger 匹配?}
  B -- 否 --> C[转 playbook 排查]
  B -- 是 --> D[Preconditions 检查]
  D --> E[Step 1..N]
  E --> F{Verification 通过?}
  F -- 是 --> G[结束并记录]
  F -- 否 --> H[Rollback]
  H --> I[Escalation]
```

### 一条 step 只做一件事

每步固定四段：目的、命令、expected result、failure branch。把"检查 + 修改 + 验证"塞进同一步，执行者在中途失败后不知道该退回哪里。步骤必须编号，便于在 incident channel 里说"卡在 Step 4"。

### 可复制，但不是无脑粘贴

命令要能直接运行：变量在文档开头统一定义，占位符不嵌在管道中间，不让读者自己拼 `grep`/`awk`。但"可复制"不等于"无保护"：所有会改变 state 的 action 都必须先 echo target 环境并二次 confirmation。

## 标准工作流

1. **从真实处置提取**：翻 incident channel 的命令记录、终端历史和 postmortem timeline，按实际顺序还原，而不是凭记忆重写。
2. **分类**：确定性步骤 → runbook；需要判断 → playbook + 子 runbook；纯核对 → checklist。
3. **写元数据**：owner、频率、最后验证时间、适用环境/版本。没有 owner 的 runbook 等于没有。
4. **实测**：在 staging 或 read-only 环境走一遍，expected result 必须来自真实输出，不能凭想象。
5. **陌生人测试**：找没做过这件事的人照文档执行；他卡住的地方就是文档缺陷。
6. **Publish 并挂接**：放到稳定 URL，把链接写进 alert annotation 和服务目录。
7. **Maintenance**：每次使用后更新 Last Run 和摩擦点；每季度或系统 change 后复审；过时即删。

决策点：如果某步需要"看情况"，不要写成大段散文，写成 runbook 内的小决策表；如果 80% 情况可脚本化，先自动化，runbook 只保留 break-glass 路径。

## 关键命令与配置

### 带注释的 runbook 模板

````markdown
## Runbook: checkout rollback 到上一版本
<!-- 标题用"动词 + 对象"，让人从 alert 标题就能判断是否匹配 -->
**Owner:** payments-sre | **Frequency:** 按需 | **Last Updated:** 2026-12-01
**Last Verified:** 2026-12-01（staging） | **适用:** prod / ns=checkout / chart 1.8.x

### Trigger
<!-- 写可观测条件，不写"感觉不对" -->
- alert `CheckoutErrorBudgetBurnFast` 或 `CheckoutTrafficDrop` 持续 5 分钟，且 15 分钟内有过 checkout deployment。
- logs 出现 `CartDeserializationException`，且本次 release 不含 irreversible DB migration。

### Preconditions
<!-- 缺一不可；不满足就 escalation，不要"先试试" -->
- [ ] 具备 prod cluster `rollout undo` permission（已在 staging 验证同等 RBAC）。
- [ ] 已确认本次 release 没有 irreversible schema change；有则转 DB rollback runbook。
- [ ] incident channel 已建立，IC 知晓并同意 rollback。
- [ ] 当前 image 已记录：
  `kubectl -n checkout get deploy checkout -o jsonpath='{.spec.template.spec.containers[0].image}'`

### Steps

#### Step 1: 核对 context 与 target
```bash
kubectl config current-context
kubectl -n checkout get deploy checkout -o wide
```
**Expected:** context 为 `prod-*`，deployment 为 `checkout`，replica 数符合预期。
**If it fails:** context 不对 → 停止，换 kubeconfig；不要在生产 context 里试命令。

#### Step 2: 查 release history，选定 target revision
```bash
kubectl -n checkout rollout history deploy/checkout
kubectl -n checkout get deploy checkout -o jsonpath='{.metadata.annotations.deployment\.kubernetes\.io/revision}'
kubectl -n checkout get rs -o wide
```
**Expected:** 用 image/change-cause 识别当前版本与已知良好版本；不要按 revision 位置推断（rollback 后位置会反转）。
**If it fails:** 历史缺失或无法判断 → escalation，不要猜。

#### Step 3: 执行 rollback（唯一改变 state 的步骤）
```bash
GOOD_REVISION=3        # 按 image/change-cause 人工核对，不要按位置推断
PREVIOUS_REVISION=4    # 当前 revision，用于撤销本次 rollback
kubectl -n checkout rollout undo deploy/checkout --to-revision="$GOOD_REVISION"
```
**Expected:** 输出 `deployment.apps/checkout rolled back`。
**If it fails:** permission 或冲突错误 → 停止并 escalation；不要连续重试。

#### Step 4: 观察 rollout
```bash
kubectl -n checkout rollout status deploy/checkout --timeout=180s
```
**Expected:** `deployment "checkout" successfully rolled out`。
**If it fails:** timeout → 执行下方撤销 action 并 escalation。

### Verification
- [ ] alert `CheckoutErrorBudgetBurnFast` / `CheckoutTrafficDrop` 在 10 分钟内恢复。
- [ ] Dashboard 上 5xx < 1%，P99 回到 baseline。
- [ ] 用测试账号完成一次下单，logs 无新异常。

### Rollback（撤销本 runbook 的 action）
- 若 rollback 后 error rate 更高：`kubectl -n checkout rollout undo deploy/checkout --to-revision="$PREVIOUS_REVISION"` 回到刚才的 revision，立即 escalation。
- 不删除 Deployment / ReplicaSet；保留现场供分析。

### Escalation
| 情况 | 联系 | 方式 |
| --- | --- | --- |
| 15 分钟未恢复 | payments 二级 on-call | PagerDuty |
| 涉及 DB migration | DBA on-call | #dba-oncall |
| 客户影响扩大 | IC → incident channel | #inc-* |
````

### 危险命令的护栏

先给命令分类，再决定需要多少保护。默认路径永远是最小 permission 的 read-only 检查。

| 类别 | 例子 | 必需护栏 |
| --- | --- | --- |
| Read-only | `get` / `describe` / `logs` | 无，可随时执行 |
| Dry run | `--dry-run=server`、`terraform plan` | 确认 target 环境，保存输出 |
| Reversible change | `rollout undo`、扩容 | echo context/namespace + 输入名称 confirmation + rollback 路径 |
| Irreversible | 删除 PVC、DB DDL、清空 cache | two-person review + backup + change window + IC 批准，默认不写进快捷区 |

一个可复用的 guard 包装，改变 state 前先自证 target：

```bash
#!/usr/bin/env bash
set -euo pipefail
: "${NS:?export NS first}"
: "${DEPLOY:?export DEPLOY first}"
ctx="$(kubectl config current-context)"
printf 'context=%s namespace=%s deployment=%s\n' "$ctx" "$NS" "$DEPLOY"
case "$ctx" in
  prod-*) ;;                                  # 只在预期生产 context 继续
  *) echo "refusing: not a prod context" >&2; exit 1 ;;
esac
read -r -p "输入 deployment 名称确认: " confirm
[[ "$confirm" == "$DEPLOY" ]] || { echo "aborted"; exit 1; }
: "${GOOD_REVISION:?export GOOD_REVISION first}"
kubectl -n "$NS" rollout undo "deploy/$DEPLOY" --to-revision="$GOOD_REVISION"
```

把"清空生产 cache""批量删除资源""直接执行 DB DDL"之类放进 "Quick Reference" 是不合格 runbook 的典型特征：irreversible、无 target confirmation、无 backup。确实需要时，单独写成 break-glass 文档，要求 two-person review、先 snapshot、限定 change window，并由 IC 批准。

### 把 runbook 挂到 alert 上

```yaml
# PrometheusRule / Alertmanager annotation
annotations:
  summary: "checkout 5xx error rate 超过 5%"
  runbook_url: "https://wiki.example.com/runbooks/checkout-rollback"
  dashboard_url: "https://grafana.example.com/d/checkout"
```

Alert 没有可点击的处置入口，就只是噪音；这一点与 [alerting](02-alerting.md) 直接相关。

### 测试与 maintenance

- **陌生人测试**：每季度让一名未接触过的工程师在 staging 按文档执行一次。
- **Game day**：把 rollback、切流、恢复 backup 放进 drill，记录实际耗时并回填文档。
- **Change 联动**：deployment 方式、permission 模型、服务名变化时，在同一 PR 里更新 runbook。
- **版本管理**：Markdown 放 Git，PR review + CODEOWNERS；wiki 只做渲染入口。
- **生命周期**：长期未验证（如 180 天）自动标记 stale，由 owner 复审或删除。

## 决策与取舍

| 方案 | 适用场景 | 代价 |
| --- | --- | --- |
| Wiki 页面 | 跨团队可见、需非工程师阅读 | 易过期，缺少 review 门禁 |
| Git Markdown + PR | 需要版本、审计、与代码同仓 | on-call 时多一步找入口 |
| Alert annotation 直链 | 缩短从 alert 到 action 的时间 | 只覆盖有 alert 的场景 |
| 脚本 / 自动化 | 高频、低判断、后果可控 | 开发维护成本；仍需保留 break-glass |

## 常见坑 / 反模式

| 症状 | 原因 | 修复 |
| --- | --- | --- |
| on-call 时没人打开 runbook | 入口藏在 wiki 三级目录 | 链接进 alert annotation、服务目录、handoff 文档 |
| 步骤执行到一半卡住 | 一步含多个 action，失败后无分支 | 拆分步骤，每步一个 expected result 和一个 failure action |
| Expected result 对不上 | 命令/版本已变，文档未更新 | 记录 Last Verified；change 时同 PR 更新 |
| 照做后故障扩大 | 缺少 preconditions 和 target echo | read-only 预检 + 二次 confirmation + 明确停止条件 |
| "问作者"成为唯一信息源 | 关键上下文只在人脑里 | 把决策依据写进 Trigger 和 Preconditions |
| Rollback 本身失败 | 只写了正向流程 | 为 rollback 写 rollback，并保留现场 |
| Runbook 变成架构长文 | 作者想解释一切 | 背景放链接，正文只留可执行内容 |

## 动手练习

在本地 kind/minikube cluster 或测试环境，为一个真实操作写 runbook（推荐"rollback 一个 Deployment"或"证书 rotation"）。

1. 选一个过去三个月执行过至少两次、或一次失误就高后果的操作。
2. 用本文模板写全 Trigger、Preconditions、Steps、Verification、Rollback、Escalation。
3. 所有命令在测试环境实测，把真实输出填进 expected result。
4. 找一位没做过该操作的同事，只给文档，不给口头提示，记录每次卡顿。
5. 给改变 state 的步骤加 target echo 与二次 confirmation；补一条 read-only 预检。
6. 把 runbook 链接写进对应 alert 的 `runbook_url` annotation。

**验收标准**

- 陌生人 15 分钟内完成主流程，全程无需作者口头帮助。
- 每步只有一个 action，均有 expected result 与 failure branch。
- Change 前至少有一条 read-only 预检，change 命令有 target echo 和 confirmation。
- Rollback 路径经过实际 drill，且不删除现场。
- 从 alert annotation 能一步点到正确小节。
- 文末有 owner、Last Updated、Last Verified。

## 自检清单

- [ ] Trigger 是可观测条件，而不是主观描述。
- [ ] Preconditions 包含 permission、工具、输入、审批和 backup 状态。
- [ ] 每步只有一个 action，并有 expected result 和 failure branch。
- [ ] 危险操作有 target confirmation、二次 confirmation、backup 和停止条件。
- [ ] Verification 有量化判据，不是"看起来正常"。
- [ ] Rollback 可执行，且写了 rollback 失败后的 action。
- [ ] Escalation 有联系人、方式和时限。
- [ ] 已由未参与编写的人实测通过。
- [ ] Alert、服务目录、handoff 文档都能链到它；文末有 owner 与 Last Verified。

## 对应 skill 与延伸阅读

- 源 skill：`/root/.agents/skills/runbook/SKILL.md`
- 相关文档：[SLO](01-slo.md)、[alerting](02-alerting.md)、[On-call](04-on-call.md)、[Postmortem](05-postmortem.md)
- Google SRE Book — Being On-Call：https://sre.google/sre-book/being-on-call/
- Kubernetes — `kubectl rollout`：https://kubernetes.io/docs/reference/kubectl/generated/kubectl_rollout/
- Prometheus Alerting — alert rule 与 annotation：https://prometheus.io/docs/prometheus/latest/configuration/alerting_rules/
