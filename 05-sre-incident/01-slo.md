# SLO：用错误预算定义"够用的可靠性"

## 一句话定位

当团队争论"要不要为稳定性牺牲发布速度"时，用 SLI 测量、SLO 目标和错误预算把争论变成数字决策。适用于用户可感知的在线服务，不适用于一次性批处理或内部工具。

## 学习目标

- 区分 SLA、SLO、SLI，并写出以用户为中心的 SLI。
- 根据用户期望与成本选择目标数值和统计窗口。
- 从 SLO 推导错误预算，并用燃烧速率（burn rate）做告警。
- 写一份区分"测量值 / 提议目标 / 已批准目标"的 SLO 文档，走完评审。
- 识别常见测量陷阱（低流量、平均化、数据缺失）。

## 核心概念 / 心智模型

### 三层结构

```
SLA  对外合同，违约有赔偿。通常比内部目标宽松。
 ↓
SLO  内部目标，例如 99.5% 的 30 天窗口可用性。
 ↓
SLI  实际测量，例如 非 5xx 请求 / 总请求。
```

**SLA 是承诺，SLO 是内控，SLI 是证据。** 不要让 SLO 等于 SLA：内部目标必须更严，才能留出缓冲，否则你会在客户投诉时才发现违约。

### SLI 必须从用户视角出发：同一服务，视角不同，SLI 差别巨大

| 视角 | 错误写法 | 用户中心写法 |
| --- | --- | --- |
| 可用性 | 进程存活 = 1 | 用户请求成功率（非 5xx / 总请求） |
| 延迟 | CPU 使用率 < 70% | 服务端处理时间 < 阈值的请求占比 |
| 完整性 | 队列长度 | 写入成功且可读回的请求占比 |

判断标准：**如果这个指标恶化，用户会不会感知到？** 不会，它就不是主 SLI，最多当诊断信号。

### 错误预算与燃烧速率

```
错误预算 = 1 - SLO 目标
```

SLO 99.5%（30 天窗口）→ 预算 0.5%。按请求占比算，即每 1000 个请求允许 5 个失败；换算成时间是 30 天 × 0.5% ≈ 3.6 小时（仅对时间型可用性成立，请求型预算要按流量换算，见"常见坑"）。

**燃烧速率**表示"当前消耗预算的速度是正常速度的几倍"：

```
burn_rate = 当前错误率 / (1 - SLO)
```

burn_rate = 1 表示按此速度刚好在窗口结束时耗尽预算；14.4 表示 1 小时就烧掉 30 天预算的约 2%。这直接给出多窗口告警的阈值（Google SRE Workbook 的推荐组合）：

| 长窗口 | 短窗口 | 燃烧阈值 | 消耗预算 | 处置 |
| --- | --- | --- | --- | --- |
| 1h | 5m | 14.4x | 1h 内 2% | page，立即响应 |
| 6h | 30m | 6x | 6h 内 5% | page 或高优 ticket |
| 3d | 6h | 1x | 3d 内 10% | ticket，工作时间内处理 |

**只用一个窗口会在瞬时抖动上误报**；长短窗口同时超阈值，才能区分"真的在烧"和"已经恢复"。

### 目标数值参考（不是推荐值）
| SLO | 每月不可用 | 每年不可用 |
| --- | --- | --- |
| 99.9% | 43.2 分钟 | 8.76 小时 |
| 99.95% | 21.6 分钟 | 4.38 小时 |
| 99.99% | 4.32 分钟 | 52.56 分钟 |

这些只是数学换算，**不要直接采用示例数字**；目标由业务与用户期望决定并经评审。

## 标准工作流

```mermaid
flowchart LR
  A[选旅程+SLI] --> B[测 30 天] --> C[提候选目标]
  C --> D{评审批准?} -- 否 --> C
  D -- 是 --> E[记录规则+燃烧告警+预算策略] --> F[周/月复盘]
```

1. **选旅程**：挑一条用户真正走的路径（下单、登录、搜索），不要从基础设施组件出发。
2. **定 SLI 查询**：明确分子、分母、状态码范围、延迟阈值，写进文档而不只写进代码。
3. **测当前值**：从 Prometheus 取 30 天真实数据，记录测量值。
4. **提出候选目标**：给两个选项（如 99.5% / 99.9%），比较成本与用户期望。
5. **评审批准**：只有评审明确同意才算 approved，沉默不算；未批准前预算与告警标记 pending。
6. **落地记录规则与燃烧告警**（见 [告警](02-alerting.md)），并写死预算耗尽时的冻结规则。

## 关键命令与配置

### 记录规则：把 SLI 固化成时间序列

```yaml
# slo-rules.yaml —— 需按环境验证指标名与 job 标签
groups:
  - name: checkout_sli
    interval: 30s
    rules:
      # 可用性 SLI：非 5xx 占比（30d 窗口）
      - record: sli:checkout_availability:ratio_30d
        expr: |
          sum(rate(http_requests_total{job="checkout-api",status!~"5.."}[30d]))
          /
          sum(rate(http_requests_total{job="checkout-api"}[30d]))

  - name: checkout_burn
    interval: 1m
    rules:
      # 通用燃烧速率：错误率 / 预算。SLO=99.5% ⇒ 预算 0.005
      - record: slo:checkout:burn_rate_5m
        expr: |
          (1 - (
            (sum(rate(http_requests_total{job="checkout-api",status!~"5.."}[5m])) or vector(0))
            /
            sum(rate(http_requests_total{job="checkout-api"}[5m]))
          )) / 0.005
      - record: slo:checkout:burn_rate_1h
        expr: |
          (1 - (
            (sum(rate(http_requests_total{job="checkout-api",status!~"5.."}[1h])) or vector(0))
            /
            sum(rate(http_requests_total{job="checkout-api"}[1h]))
          )) / 0.005
      - record: slo:checkout:burn_rate_6h
        expr: |
          (1 - (
            (sum(rate(http_requests_total{job="checkout-api",status!~"5.."}[6h])) or vector(0))
            /
            sum(rate(http_requests_total{job="checkout-api"}[6h]))
          )) / 0.005

      # 剩余预算百分比
      - record: slo:checkout:budget_remaining
        expr: |
          (sli:checkout_availability:ratio_30d - 0.995) / (1 - 0.995) * 100
```

`or vector(0)` 让分子在完全没有成功请求时不至于变成空向量（否则整个表达式无结果）。注意：`rate(...[30d])` 要求数据保留期 ≥ 30 天，且代价高；长期存储（Thanos/Mimir）场景要确认窗口可查——**需按环境验证**。

### 燃烧速率告警（两种窗口同时超阈）

```yaml
groups:
  - name: checkout_slo_alerts
    rules:
      - alert: CheckoutErrorBudgetBurnFast
        expr: |
          slo:checkout:burn_rate_1h > 14.4
          and
          slo:checkout:burn_rate_5m > 14.4
        for: 2m
        labels:
          severity: critical
        annotations:
          summary: "checkout-api 错误预算快速燃烧"
          description: "1h 燃烧速率 {{ $value | printf \"%.1f\" }}x，预算即将耗尽"
          runbook_url: "https://runbooks.example.com/checkout-burn-fast"
```

`and` 的作用：长窗口证明"持续"，短窗口证明"此刻仍在烧"。缺一个都会产生误报或漏报。

### 面板查询

`sli:checkout_availability:ratio_30d * 100` 显示当前 SLI，`slo:checkout:budget_remaining` 显示剩余预算，`slo:checkout:budget_remaining / 100 * 30 * 24 / slo:checkout:burn_rate_1h` 估算可支撑小时数。面板设计见 [Grafana 看板](../04-observability/02-grafana-dashboards.md)。

### 错误预算策略

```yaml
error_budget_policy:
  - remaining: 100%
    action: 正常发布节奏
  - remaining: 50%
    action: 评估高风险变更，优先修可靠性债
  - remaining: 10%
    action: 冻结非关键功能，可靠性修复优先
  - remaining: 0%
    action: 功能冻结，发布需 SRE/负责人双签
```

策略的价值在于**事先约定**——事故中再讨论停不停发布，只会变成政治博弈。

## 决策与取舍

| 决策点 | 选项 | 适用场景 | 代价 |
| --- | --- | --- | --- |
| 目标数值 | 99% / 99.5% | 内部工具、早期服务、成本敏感 | 用户可感知的偶发失败 |
| | 99.9% | 大多数面向用户的 API | 需冗余、自动化、值班 |
| | 99.95%+ | 支付、核心交易 | 成本陡增，变更受限 |
| 窗口 | 7d | 快速反馈、高频发布 | 噪声大，易被单次事故占满 |
| | 30d | 与月度复盘对齐（推荐起点）；28d 也可，但阈值和面板要同步 | 一次事故影响持续一个月 |
| | 90d | 低频关键系统 | 反馈慢，难以指导日常 |
| 告警方式 | 多窗口燃烧速率 | 有稳定流量、已定义 SLO | 需要记录规则与调参 |
| | 静态阈值（错误率 > 5%） | 流量小、SLO 尚未批准 | 与预算脱节，易误报 |
| 预算耗尽后 | 硬冻结 / 软冻结 | 核心系统 vs 快速迭代 | 硬冻结阻塞紧急修复；软冻结易被特批绕过 |

## 常见坑 / 反模式

| 症状 | 原因 | 修复 |
| --- | --- | --- |
| 低流量服务频繁误报 | 单个错误就让错误率飙到 50% | 设最小请求量门槛，或改用更长窗口；必要时对该服务不用燃烧告警 |
| 目标永远达不成 | 直接抄了 99.99% 或用峰值表现定目标 | 用 30 天实测 + 业务期望，标 proposed 再评审 |
| 预算显示还剩很多，但用户已在抱怨 | SLI 只算服务端 5xx，漏掉超时、客户端错误、依赖失败 | 把超时计入失败，用端到端成功率；对照真实工单校准 |
| 一次事故后预算瞬间归零 | 用累计计数而非窗口比率，或窗口太短 | 用滑动窗口比率；确认分母口径一致 |
| 延迟 SLI 好看但用户觉得慢 | 只测服务端处理时间，忽略排队和网络 | 用客户端/网关侧指标，或在 bucket 中包含排队 |
| 告警天天响，团队开始忽略 | 单窗口阈值 + 无 `for` | 改成多窗口燃烧 + `for: 2m`；见 [告警](02-alerting.md) |
| 复盘时无法解释预算变化 | 没有记录规则，历史查询不可复现 | 记录规则持久化，保留至少两个窗口长度 |

一个反模式：**把 SLO 当 KPI 考核个人**。SLO 衡量系统，不衡量人；否则会诱发隐瞒事故和篡改指标。

## 动手练习：为一个服务定义 SLO 并算预算

**场景**：`checkout-api` 最近 30 天实测：可用性 99.71%，`/checkout/complete` 有 97% 请求 < 1s，p95 = 820ms。评审会尚未批准任何目标。

**步骤**：

1. 写一份 Markdown 表，必须是四列：`SLI | 实测(30d) | 提议目标(待评审) | 已批准目标`。已批准列填 `none yet`，不要写任何数字。
2. 给出两个可用性候选（99.5% 与 99.9%），分别说明实测值是否满足、成本差异。
3. 对延迟给出候选（95% < 1s / 99% < 1s），指出当前 97% 只满足前者。
4. 假设评审最终批准 99.5% 与 99% < 1s：算出预算（0.5% → 30 天约 216 分钟，或每 1000 请求 5 个失败），写出 1h/5m 告警下 `14.4x` 的 PromQL 分母。
5. 用 `promtool check rules slo-rules.yaml` 校验记录规则语法。
6. 在 Grafana 建一个面板，展示 SLI、剩余预算、当前燃烧速率。

**验收标准**：

- [ ] 文档中没有任何未经评审的数字被写成"我们的 SLO"。
- [ ] 错误预算明确写成"请求占比 0.5%"，并注明假设的窗口长度。
- [ ] 数值换算正确：0.5% ≈ 30 天 216 分钟（按请求量时说明换算方式）。
- [ ] 告警表达式使用已批准的 0.995 与 `le="1.0"`，不是示例里的 0.999 / 0.5。
- [ ] `promtool check rules` 返回 `SUCCESS`。
- [ ] 面板能回答："现在预算还剩多少？按当前速度还能撑几小时？"

## 自检清单

- [ ] 每个 SLO 都有明确的 SLI 查询、分子、分母、窗口。
- [ ] SLI 从用户视角定义，而不是资源使用率。
- [ ] 目标数值来自实测 + 评审，文档区分测量值/提议值/批准值。
- [ ] 错误预算单位（请求占比 vs 时间）写清楚，换算假设公开。
- [ ] 告警使用至少两个窗口，长短窗口同时超阈才触发。
- [ ] 有书面的错误预算策略，规定耗尽时的发布规则。
- [ ] 低流量服务的告警有最小请求量保护。
- [ ] SLO 有周/月复盘机制，能随业务变化调整。

## 对应 skill 与延伸阅读

- 源 skill：`~/.agents/skills/slo-implementation/`（`SKILL.md`、`references/details.md`、`references/acceptance-examples.md`）
- 相关：[告警](02-alerting.md)、[Runbook](03-runbooks.md)、[On-call](04-on-call.md)、[Postmortem](05-postmortem.md)
- Prometheus 查询基础：[Prometheus 与 PromQL](../04-observability/01-prometheus-promql.md)
- Google SRE Workbook — Alerting on SLOs: <https://sre.google/workbook/alerting-on-slos/>
- Google SRE Book — Service Level Objectives: <https://sre.google/sre-book/service-level-objectives/>
- Prometheus recording rules: <https://prometheus.io/docs/prometheus/latest/configuration/recording_rules/>
- Grafana SLO docs: <https://grafana.com/docs/grafana/latest/alerting/set-up/configure-alert-rules/>
