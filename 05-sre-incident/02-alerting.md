# 告警：从症状出发，把噪声变成可执行信号

## 一句话定位

当你已经知道"什么算不可靠"（见 [SLO](01-slo.md)），这篇讲如何把它变成一个**只在该喊人时喊人、喊了人就知道做什么**的告警系统；适用于 Prometheus/Alertmanager 或 Grafana Alerting 的生产告警设计。

## 学习目标

- 区分症状型与原因型告警，为每类找到正确用途。
- 用黄金信号（latency/traffic/errors/saturation）设计告警而不是堆资源阈值。
- 定义 severity 分级与路由、分组、抑制、静默策略。
- 写出带注解、带 Runbook 链接、可被 `promtool` 校验的 Prometheus 规则。
- 用可量化指标治理告警疲劳。

## 核心概念 / 心智模型

### 告警的本质：一条可执行的工单

告警不是"监控数据的推送"，而是"有人必须现在做一件具体的事"。匿名、无动作的告警都是噪声。每条告警必须回答四点：**谁**响应（severity + 路由）、**什么**坏了（用户视角症状）、**先做什么**（`runbook_url`）、**怎么确认恢复**（可验证判据）。

### 症状型 vs 原因型

| 类型 | 例子 | 优点 | 缺点 | 用法 |
| --- | --- | --- | --- | --- |
| 症状型 (symptom) | 错误率 > 5%、SLO 燃烧过快、p95 延迟超阈 | 直接对应用户痛苦，漏报少 | 定位需再查 | **page 的主力** |
| 原因型 (cause) | CPU 高、磁盘 80%、Pod 重启、依赖 5xx | 指向根因，便于抢修 | 可能不影响用户，误报多 | 用于容量预警或诊断，不要单独 page |

原则：**page 用症状，ticket 用原因，看板放全部。** CPU 100% 但用户无感，不该吵醒人；用户请求已经失败，哪怕 CPU 只有 20% 也必须告警。

### 黄金信号

| 信号 | 含义 | 典型指标 | 告警形态 |
| --- | --- | --- | --- |
| Latency | 请求耗时 | `http_request_duration_seconds_bucket` | p95/p99 超阈，或"低于阈值的占比" |
| Traffic | 请求量 | `rate(http_requests_total[5m])` | 骤降（可能上游故障）比骤升更值得报 |
| Errors | 失败比例 | `status=~"5.."`、gRPC code | 错误率或 SLO 燃烧速率 |
| Saturation | 资源接近上限 | 内存、连接池、队列长度、磁盘剩余时间 | `predict_linear` 预测耗尽时间 |

四种信号里，**最容易被忽略的是"流量骤降"**——服务挂了但没请求，错误率=0，所有阈值告警都沉默。用"请求量相对历史基线下降 50%"补这个盲区。

### Severity 分级

| 级别 | 判据 | 响应 | 路由 |
| --- | --- | --- | --- |
| `critical` / page | 用户可见故障，或快速燃烧（1h 烧 2% 预算） | 立即，5–15 分钟内确认 | PagerDuty / On-call |
| `warning` / ticket | 慢速燃烧、容量趋势、非核心降级 | 工作时间内 | Slack + 工单 |
| `info` | 仅记录，供看板与复盘 | 无 | 仅写入，不发通知 |

分级不是按"严重程度形容词"拍脑袋，而是绑定**响应时限和预算影响**。同一个 alertname 在不同环境可以不同 severity（staging 一律 info）。

### 路由、分组、抑制、静默

| 机制 | 作用 | 关键参数 | 注意 |
| --- | --- | --- | --- |
| Routing | 按 label 决定发给谁 | `matchers`（如 `severity="critical"`） | 从上到下匹配，子路由可覆盖父级 |
| Grouping | 把同类告警合成一条通知 | `group_by: [alertname, cluster, service]` | `group_by` 漏掉区分 label 会导致不同故障被合并 |
| `group_wait` / `group_interval` | 首次等待攒同类 / 同组新增的发送间隔 | 10–30s / 5m | 太短连发，太长延迟 |
| `repeat_interval` | 未恢复时重复提醒 | 4h（critical）/12h | 太短制造疲劳 |
| Inhibition | 高优告警存在时压制低优 | `source_matchers` + `target_matchers` + `equal` | 典型：节点宕机时抑制该节点上的所有 Pod 告警 |
| Silence | 按 matcher 临时静音，**不停止评估** | matcher + 起止时间 + 创建人 | 必须有到期时间和原因 |

**抑制是自动的因果压制，静默是手动、可审计的临时操作**；长期静默一类告警等于删除它。

### 告警疲劳的量化

用三个数字代替"感觉告警太多"：
- **每班 page 数**：健康团队通常 < 2 条/12h 班；> 5 条说明分级或阈值有问题。
- **可执行率**：触发后产生了实际动作的比例，目标 > 80%。
- **重复率**：同一 alertname 一周内触发次数；> 3 次且无新信息，应合并或删除。

治理手段按优先级：删除无动作的告警 → 提高 `for` → 改多窗口燃烧 → 聚合分组 → 最后才调阈值。

## 标准工作流

1. 从 SLO 或黄金信号选一个**用户可感知**的症状。
2. 写规则：表达式、`for`、severity、team、summary/description/`runbook_url`。
3. `promtool check rules` 校验语法，`promtool test rules` 用合成序列验证触发边界。
4. 配 notification policy / route，把 severity 映射到接收器；在 staging 强制触发验证。
5. 为每条 page 级告警写 [Runbook](03-runbooks.md)，并每周统计 page 数与可执行率，删除无动作规则。

## 关键命令与配置

### 注解齐全的 Prometheus 规则

```yaml
# alerts.yaml —— 指标名/job 需按环境验证
groups:
  - name: checkout-symptoms
    interval: 1m
    rules:
      # 症状 1：SLO 快速燃烧（page 主力）
      - alert: CheckoutErrorBudgetBurnFast
        expr: slo:checkout:burn_rate_1h > 14.4 and slo:checkout:burn_rate_5m > 14.4
        for: 2m                      # 过滤瞬时抖动；燃烧本身已持续 1h
        labels:
          severity: critical          # → 路由到 PagerDuty
          team: checkout
          service: checkout-api
        annotations:
          summary: "checkout-api 错误预算快速燃烧"
          description: "当前 {{ $value | printf \"%.1f\" }}x，约 1h 烧掉 2% 月预算"
          runbook_url: "https://runbooks.example.com/checkout-burn-fast"

      # 症状 2：流量骤降（服务可能整体不可用但无错误）
      - alert: CheckoutTrafficDrop
        expr: |
          (sum(rate(http_requests_total{job="checkout-api"}[5m])) or vector(0))
          < 0.5 * sum(rate(http_requests_total{job="checkout-api"}[1h] offset 1d))
        for: 10m
        labels:
          severity: critical
          team: checkout
        annotations:
          summary: "checkout-api 请求量较昨日同期下降 >50%"
          description: "可能是上游故障、路由错误或服务未就绪"
          runbook_url: "https://runbooks.example.com/checkout-traffic-drop"
```

`or vector(0)` 让完全无请求时仍能比较；另外用 `up{job="checkout-api"} == 0` 或 `absent(...)` 单独检测抓取丢失，避免把 scrape 故障误判成流量下降。

饱和类告警用预测而非当前值，例如 `predict_linear(node_filesystem_avail_bytes[6h], 4*3600) < 0` 表示磁盘将在 4 小时内写满；它是 capacity ticket，不进 page。

逐项解释：

- `for` 不是越小越好：燃烧告警只需过滤抖动（长窗口已保证持续性），资源告警应更长。
- `severity`、`team`、`service` 是路由与分组的契约，缺一个就会落到默认接收器。
- `summary` 说"什么坏了"，`description` 补数值，page 级必须带 `runbook_url`；`offset 1d` 做同日基线，避开日周期。

### 路由与抑制（Alertmanager 风格）

```yaml
route:
  receiver: slack-default
  group_by: [alertname, cluster, service]
  group_wait: 30s
  group_interval: 5m
  repeat_interval: 12h
  routes:
    - matchers: [severity="critical"]
      receiver: pagerduty-critical
      group_wait: 10s
      repeat_interval: 4h
    - matchers: [severity="warning"]
      receiver: slack-warnings

inhibit_rules:
  # 节点宕机时，抑制该节点上所有 Pod/磁盘告警；两边都要有 node label
  - source_matchers: [alertname="NodeDown"]
    target_matchers: [severity=~"warning|critical"]
    equal: [cluster, node]
```

`equal` 决定"哪些维度必须相同才抑制"。漏掉 `cluster` 会导致跨集群误抑制；NodeDown 与 Pod/磁盘告警必须都带 `node` label，否则应缩小 `target_matchers`——这是生产常见事故。

### 静默（有到期时间、可审计）

```bash
# 维护窗口：只静默 staging 的 HighErrorRate，2 小时后自动失效
amtool silence add alertname="HighErrorRate" env="staging" \
  --duration=2h --comment="staging migration, OPS-123" --author="oncall@example.com"
amtool silence query                 # 查看所有生效中的静默
amtool silence query --within=1h     # 只看 1 小时内将过期的静默
```


**永远不要**用 `alertname=~".*"` 这种全量静默"让值班清净"；那是把监控关掉。

### 接入 IRM / On-call

1. 在 IRM（Grafana IRM、PagerDuty 等）建 integration，拿到 webhook URL。
2. 在 Alertmanager/Grafana 加一个 webhook receiver 指向该 URL。
3. 用 notification policy 把 `severity="critical"` 路由过去。
4. 配 escalation：N 分钟未确认则升级到二级值班/经理；用 `amtool alert add` 注入测试告警，确认 IRM 在 ~30s 内出现并完成升级。

值班排班、交接与升级细节见 [On-call](04-on-call.md)；事故中谁当 IC、如何对外沟通也由 IRM 承载。

### 校验与测试

```bash
promtool check rules alerts.yaml        # 语法校验
promtool test rules alerts_test.yaml    # 用合成数据验证触发/不触发边界
```

`alerts_test.yaml` 里为 `slo:checkout:burn_rate_1h` 构造超过 14.4 的序列，断言 `CheckoutErrorBudgetBurnFast` 在 `for` 之后进入 firing；再构造只超 5m 未超 1h 的序列，断言**不**触发。这一步能在上线前抓住大部分逻辑错误。

## 决策与取舍

| 决策点 | 选项 | 适用场景 | 代价 |
| --- | --- | --- | --- |
| page 依据 | SLO 多窗口燃烧 | 有 SLO、流量稳定 | 需要记录规则与调参 |
| `for` 时长 | 短（1–2m） | 燃烧告警（长窗口已保证持续） | 抖动风险仍存在 |
| | 长（10–30m） | 资源/容量告警 | 发现延迟 |
| 分组维度 | `[alertname, cluster, service]` | 大多数场景 | 缺维度会导致错误合并 |
| 抑制 | 因果规则（NodeDown → Pod 告警） | 大规模基础设施 | 配置错误会屏蔽真故障 |
| 通知渠道 | PagerDuty/IRM 电话+推送 | page | 成本、需维护排班 |
| | Slack/邮件 | ticket/info | 容易被忽略 |
| 噪声治理 | 删除无动作告警 | 首选 | 需要每周投入 |

## 常见坑 / 反模式

| 症状 | 原因 | 修复 |
| --- | --- | --- |
| 同一故障收到几十条通知 | 没有 `group_by` 或维度太细 | 按 `alertname+service+cluster` 分组 |
| 告警发了但没人处理 | severity 与路由不匹配，或进了无人看的频道 | 用测试告警验证接收器；page 必须进 IRM |
| 节点挂了，Pod 告警刷屏 | 缺抑制规则 | 配 `NodeDown` 抑制同节点告警 |
| 低流量服务天天误报 | 错误率分母太小 | 加最小请求量条件，或改用更长窗口 |
| 通知里没有处置步骤 | 注解只写 "error rate high" | 强制 `runbook_url` + 具体数值 |
| `for` 设成 0 | 想"第一时间知道" | 瞬时抖动必然误报；燃烧告警靠长窗口而非 `for=0` |
| 告警长期静默 | 用静默代替修复 | 静默必须有工单号与到期日；到期复查 |

## 动手练习：为 checkout-api 设计一套告警

**步骤**：

1. 写 4 条规则：SLO 快速燃烧（critical）、慢速燃烧（warning，6h/30m 6x）、流量骤降（critical）、磁盘 4h 写满（warning）。
2. 每条都带 `severity`、`team`、`service`、`summary`、`description`、`runbook_url`。
3. 写 `alerts_test.yaml`，至少覆盖：快速燃烧触发、只有短窗口超标不触发、磁盘预测触发。
4. 配路由：critical → PagerDuty，warning → Slack；并加一条 `NodeDown` 抑制规则。
5. 用 `promtool check rules` 与 `promtool test rules` 校验，再用 `amtool alert add` 注入测试告警，确认路由到正确接收器且通知含 Runbook 链接。

**验收标准**：

- [ ] `promtool check rules` 输出 `SUCCESS`，`promtool test rules` 全部通过；critical 进 IRM/PagerDuty，warning 只进 Slack。
- [ ] 快速燃烧规则使用两个窗口（1h 与 5m）且都为 `> 14.4`。
- [ ] 每条 page 级告警的 `runbook_url` 可打开且步骤可执行。
- [ ] 抑制规则在 `NodeDown` 触发时确实压掉了同节点 Pod 告警（测试环境验证）。
- [ ] 计算：这套规则在最近一周会产生多少条 page？若 > 5 条/班，说明哪条该降级。

## 告警质量检查清单

对每条规则逐项打勾：

- [ ] 它对应一个**用户可感知**的症状，或明确的容量风险。
- [ ] 触发后有一个**具体动作**；说不出动作的规则删除。
- [ ] 有 `severity` 且与响应时限/路由一致。
- [ ] `summary` 说清"什么坏了"，`description` 带关键数值。
- [ ] page 级告警有可用的 `runbook_url`。
- [ ] 有对应的 `promtool test rules` 用例，覆盖触发与不触发。
- [ ] 同因果链上的低优告警有抑制规则。
- [ ] 低流量场景有最小请求量保护。
- [ ] 没有长期静默或 `alertname=~".*"` 的静默。

## 对应 skill 与延伸阅读

- 源 skill：`~/.agents/skills/alerting-irm/`（`SKILL.md`、`references/alerting.md`、`references/irm.md`、`references/slo.md`）
- 相关：[SLO](01-slo.md)、[Runbook](03-runbooks.md)、[On-call](04-on-call.md)、[Postmortem](05-postmortem.md)
- 指标与查询：[Prometheus 与 PromQL](../04-observability/01-prometheus-promql.md)；可视化：[Grafana 看板](../04-observability/02-grafana-dashboards.md)
- Prometheus alerting rules: <https://prometheus.io/docs/prometheus/latest/configuration/alerting_rules/>
- Alertmanager configuration: <https://prometheus.io/docs/alerting/latest/configuration/>
- Grafana Alerting: <https://grafana.com/docs/grafana/latest/alerting/>
- Google SRE Workbook — Alerting on SLOs: <https://sre.google/workbook/alerting-on-slos/>
