# Postmortem：把 incident 变成可追踪的系统改进

## 一句话定位

Postmortem 是 incident 结束后的结构化文档：用证据还原 timeline、量化 impact、区分已确认的 root cause 与 contributing factors，并产出有 owner 和 due date 的 action item；它分析系统条件，不审判个人。

## 学习目标

- 判断一起事件需要完整 postmortem、快速 postmortem 还是不做。
- 用 alert、deployment、logs 和聊天记录拼出可追溯的 timeline。
- 区分已确认的 root cause、contributing factors 和未确认假设，避免把理论写成结论。
- 设计具体、可完成、可追踪的 action item，而不是"加强培训"。
- 主持 60 分钟 postmortem meeting 并推动 action item 闭环。

## 核心概念 / 心智模型

### Blameless culture

| 指责式 | Blameless |
| --- | --- |
| "谁干的？" | "什么条件允许它发生？" |
| "某人犯了错" | "系统允许了这个错误" |
| 惩罚个人 | 改进系统 |
| 隐藏信息 | 公开学习 |
| 不敢说话 | 心理安全 |

Blameless 不是"不追究事实"。事实要精确到命令、时间、change；但结论指向系统条件：为什么这个操作没有护栏、为什么 alert 没提前、为什么测试没覆盖。点名批评会让下一场 incident 的信息在发生时就消失。

### Postmortem triggers

满足任一条就应做 postmortem：SEV1/SEV2（团队若用 P1/P2 命名，按固定映射等价处理）；customer-facing 故障超过 15 分钟；数据丢失或 security incident；差一点造成严重后果的 near-miss；从未见过的新 failure mode；需要非常规手段才恢复的事件。小 incident 也值得快速 postmortem，它们往往暴露同一类模式。

### Timeline

```text
Day 0      incident 发生，保留现场与时间戳
Day 1–2    建文档、拉证据、写初稿
Day 3–5    postmortem meeting（60 分钟）
Day 5–7    定稿、建 ticket、publish
Week 2+    action item 执行与验证
每季度      跨 incident 看模式，而不是逐篇重读
```

### Root cause 与 contributing factors

- **Root cause**：被证据确认的、去掉它故障就不发生的条件。确认方式只有两种：复现，或用单一 change 隔离。
- **Contributing factors**：让故障更容易发生或更难恢复的条件，如 alert threshold 过高、staging 流量低、rollback 慢。
- **未确认假设**：有证据支持但还没复现的解释。只能写成 "not yet confirmed"，并列出支持/反对证据。

关键规则：**只有确认过的原因才能写进 Root Cause 和 5 Whys**。多个假设并存时，5 Whys 停在最后一步有证据的地方，并新增"确认原因"的 action item。Recovery action 只进 timeline；如果两个 action 一分钟内先后发生，或错误在 action 之前就恢复了，不能把恢复归功于其中任何一个。

### Detection 与 response 分析

- **Detection**：第一个信号是什么？alert 在 deployment 后多久触发？有没有"用户先发现"的缺口？MTTD（发现时间）能否缩短？
- **Response**：ack 用了多久？何时关联到最近 change？rollback / 切流耗时多少？communication 是否及时？哪些工具或 permission 拖慢了 action？

把 "detection gap" 和 "response gap" 写成独立小节，比笼统的"response 及时"有用得多。证据通常来自 [alerting](02-alerting.md)、[Loki logs](../04-observability/03-loki.md)和 [tracing](../04-observability/04-opentelemetry-tracing.md)。

### Impact 要量化

| 维度 | 指标示例 | 口径 |
| --- | --- | --- |
| 客户 | 受影响用户数、功能、持续时长、support ticket、CSAT | 去重用户，注明估算方法 |
| 业务 | revenue loss、SLA 赔付、support cost、工程人时 | 给出单价与区间 |
| 技术 | 数据丢失、replica lag、下游过载、需人工修复的数据 | 明确是否可逆 |

### Action item 的质量

好 action item 满足：具体到可执行 change、有单一 owner（人而非团队）、有 due date、有 ticket、能验证是否生效。类型分三类：prevention（消除条件）、detection（更早发现）、mitigation（缩短恢复）。只写"加强 review""提高警惕"不是 action item，因为无法验证完成。

### Publish 与 follow-up

默认在内部分享，SEV1 或 customer-facing incident 按需对外 publish（经 support / legal 审核，移除个人信息与凭据）。Action item 进入 ticketing system，每周检查 P0/P1，季度看跨 incident 模式；完成后要验证效果，无效则 reopen，而不是勾掉。

## 标准工作流

1. **触发与建单（Day 0–1）**：incident channel 里指定作者和 facilitator，从模板建文档，收集 alert history、deployment record、dashboard snapshot、聊天记录、logs 与 trace。
2. **先写 timeline（Day 1–2）**：按时间戳列事实，区分"系统事件"和"人的 action"；每个时间点尽量附来源。
3. **写 impact 与 detection / response**：量化客户、业务、技术 impact；列出 what worked / what didn't / where we got lucky。
4. **Postmortem meeting（Day 3–5，60 分钟）**：5 分钟重申 blameless；15 分钟走 timeline；20 分钟分析；15 分钟定 action item；5 分钟收尾。
5. **定稿与跟进（Day 5–7 起）**：回答遗留问题；未确认的明确标注；建 ticket；状态改为 Final；每周看 action item，季度看模式，无效则 reopen。

决策点：**完整还是快速**看 severity 与学习价值；**root cause 是否确认**看证据而非直觉；**是否对外 publish**看客户 impact 与合同义务。

## 关键命令与配置

### 带注释的 postmortem 模板

````markdown
# Postmortem: checkout 5xx 故障
**Date:** 2026-12-01 | **Authors:** @alice, @bob | **Status:** Draft
**Severity:** SEV2 | **Duration:** 47 min
<!-- 日期、作者、状态、severity、时长是检索和统计的最小字段 -->

## Executive Summary
2026-12-01，checkout 因 DB connection 耗尽出现 47 分钟 5xx，约 12,000 名用户无法下单。
Rollback v2.3.4 并扩大 connection pool 后恢复。<!-- 3–5 句：发生了什么、impact、如何恢复 -->

**Impact**
- 12,000 名用户下单失败；847 张 support ticket
- 估算 revenue loss $45,000（按客单价 × 失败订单，区间 ±20%）

## Timeline（UTC）
| 时间 | 事件 | 来源 |
| --- | --- | --- |
| 14:23 | v2.3.4 deployment 完成 | CD 记录 |
| 14:31 | `payment_error_rate > 5%` alert | Alertmanager |
| 14:33 | on-call ack | incident channel |
| 14:45 | 定位 connection 耗尽 | dashboard |
| 14:52 | 决定 rollback | incident channel |
| 14:58 | rollback initiated | incident channel |
| 15:10 | rollback 完成，error rate 下降 | monitoring |
| 15:18 | 恢复，宣布结束 | incident channel |

## Root Cause Analysis
<!-- 只有被复现或单一 change 隔离的原因才能写在这里 -->
**Root cause:** v2.3.4 中 `PaymentRepository` 用直连替换了 connection pool，单请求新建 connection 导致 pool 耗尽。
**Evidence:** connection 数在 deployment 后达到 100/100；rollback 该版本后恢复；staging 复现。

### Contributing Factors
- Code review 只关注业务逻辑，未注意 connection 获取方式
- 缺少 connection pool 行为的 integration test

### 5 Whys（停在证据支持处）
1. 为什么服务失败？→ DB connection 耗尽。
2. 为什么耗尽？→ 每个请求新建 connection，未用 pool。
3. 为什么绕过 pool？→ 重构时替换了获取方式（PR #1234）。
4. 为什么没被发现？→ 无 integration test，review 未覆盖基础设施 change。
<!-- 到此证据足够；不要为凑五层编造抽象结论 -->

## Detection
- **Worked:** error rate alert 在 deployment 后 8 分钟触发；dashboard 清楚显示 connection 尖峰。
- **Didn't:** connection 数 threshold 过高；没有 deployment 关联 alert；canary 缺失。
- **Gap:** 14:23 deployment 到 14:31 alert，8 分钟；deployment-aware alert 可更早发现。

## Response
- **Worked:** 快速定位 DB；rollback 决策明确；channel communication 清晰。
- **Improved:** 花 10 分钟才关联到最近 deployment；rollback 耗时 12 分钟。

## Lessons Learned
- **Went well:** alert 先于客户报告；rollback 流程可用；协作顺畅。
- **Went wrong:** review 与 test 缺口；staging 不真实；threshold 未调。
- **Got lucky:** 发生在工作时段，全员在线；DB 没有彻底崩溃。

## Action Items
| 优先级 | Action | 类型 | Owner | Due | Ticket |
| --- | --- | --- | --- | --- | --- |
| P0 | 增加 connection pool 行为的 integration test | prevention | @alice | 12-08 | ENG-1234 |
| P0 | connection 数 alert threshold 降到 70% | detection | @bob | 12-03 | OPS-567 |
| P2 | 评估 canary release | mitigation | @charlie | 12-31 | ENG-1235 |
````

### Root cause 未确认时的写法

```markdown
## Root Cause Analysis
Root cause: not yet confirmed.

| 假设 | 支持证据 | 反对证据 |
| --- | --- | --- |
| v412 序列化 change | deployment 后开始出现反序列化异常 | cache eviction 在 deployment 前 2 分钟已开始 |
| cache 内存不足触发 eviction | 14:30 起 eviction，logs 有 cache miss | 单凭 miss 解释不了反序列化异常 |

Recovery action 在 timeline 中：rollback 14:44、failover 14:45、错误恢复 14:51；两个 action 相隔 1 分钟，均不归因。
5 Whys（停在证据处）：
- 为什么 checkout 失败？→ 购物车读取出现反序列化异常和 cache miss。
- 为什么读取失败？→ 未确认，见上表。
Action: 在 staging 分别复现两个假设。Owner: @omar，Due: 12-04。
```

### 收集证据的常用查询

用 `kubectl -n checkout rollout history deploy/checkout` 拉 release 记录，并用 `kubectl -n checkout get events --sort-by=.lastTimestamp` 对齐事件时间。

Tracing 侧用 trace ID 还原单次失败请求的跨服务路径，参见[分布式 tracing](../04-observability/04-opentelemetry-tracing.md)。所有查询都应附时间窗和 dashboard 链接，别只贴结论。

## 决策与取舍

| 事件类型 | 文档 | Postmortem meeting | Publish 范围 |
| --- | --- | --- | --- |
| SEV1、数据丢失、security incident | 完整 | 必须，60 分钟，跨团队 | 内部全员；对外经审批 |
| SEV2、customer-facing > 15 分钟 | 完整或快速 | 必须 | 团队 + 相关方 |
| SEV3、near-miss、新 failure mode | 快速 | 可选/异步 | 团队内 |
| 重复出现的模式 | 完整 + 专题 | 必须 | 内部 + 季度汇总 |

| 证据状态 | Root cause 写法 | 5 Whys |
| --- | --- | --- |
| 已复现或单一 change 隔离 | 直接陈述 root cause | 写到证据支持处 |
| 多个假设/多个 change 同时发生 | "not yet confirmed" + 假设表 | 停在最后有证据的一步 |
| 恢复早于所有修复 action | 不归因任何 action | 停在症状层 |
| 原因永远无法确认 | 记录假设与排除项 | 明确标注未确认 |

## 常见坑 / 反模式

| 症状 | 原因 | 修复 |
| --- | --- | --- |
| 文档变成追责材料 | 用"谁"开头 | facilitator 拦截；改写为条件与系统 |
| 修了错的东西 | 把理论当 root cause | 只用复现/隔离确认；否则标未确认 |
| 5 Whys 硬凑五层 | 为了格式编造 | 停在证据处，缺的用 action item 补 |
| Action item 永远完不成 | "加强培训""更小心" | 具体 change + 单一 owner + due date + ticket |
| 把相邻 action 当成恢复原因 | 相关代替因果 | 看 action 与恢复的先后和证据 |
| 只写成功经验 | 怕暴露问题 | 强制写 what didn't work 和 got lucky |

## 动手练习

用下面的 incident 笔记（或团队最近一次 SEV2 的 channel 记录）在 45 分钟内写一篇 postmortem。

```text
14:30 Redis cart cache 达到 98% 内存，开始 evict
14:32 deploy v412 完成，改动了 cart 序列化
14:33 checkout error rate alert 触发，logs 出现 CartDeserializationException 和 cache miss
14:44 rollback 到 v411
14:45 Redis failover 到 replica
14:51 错误恢复
尚未复现；团队对原因有分歧，Omar 负责跟进
```

1. 写出带来源的 timeline，区分系统事件与人的 action。
2. 量化 impact（用户数、时长、support ticket；缺失数据给区间和假设）。
3. 写 Root Cause：若未确认，用假设表列支持/反对证据，5 Whys 停在证据处。
4. 分别写 Detection 和 Response 的 worked / didn't / gap。
5. 产出至少 3 个 action item，覆盖 prevention、detection、mitigation，均有 owner、due date、ticket。

**验收标准**

- Timeline 每个时间点有来源，且与笔记不矛盾。
- Root cause 要么被证据确认，要么明确 "not yet confirmed" 并附假设表。
- 不把 14:44 / 14:45 两个相邻 action 归因为恢复原因（错误在 14:51 恢复）。
- Impact 有数量、口径和估算方法。
- Action item 具体可验证，至少一项属于 detection。
- 全文没有个人指责语言。
- 明确写出 detection gap 或 "got lucky" 项。

## 自检清单

- [ ] 文档类型（完整/快速）合适，trigger 标准已判断。
- [ ] Timeline 完整，关键时间点有来源。
- [ ] Impact 按客户、业务、技术三维度量化。
- [ ] Root cause 已确认，或明确标注未确认并列出假设与证据。
- [ ] Contributing factors 与 root cause 分开写。
- [ ] Detection 与 Response 各有 worked / didn't / gap。
- [ ] Recovery action 只出现在 timeline，未被错误归因。
- [ ] Action item 有类型、owner、due date、ticket，且可验证。
- [ ] Publish 范围合适，敏感信息已移除；follow-up 节奏已确定。

## 对应 skill 与延伸阅读

- 源 skill：`/root/.agents/skills/postmortem-writing/SKILL.md`
- 相关文档：[SLO](01-slo.md)、[alerting](02-alerting.md)、[Runbook](03-runbooks.md)、[On-call](04-on-call.md)、[Loki](../04-observability/03-loki.md)、[OpenTelemetry tracing](../04-observability/04-opentelemetry-tracing.md)
- Google SRE Book — Postmortem Culture：https://sre.google/sre-book/postmortem-culture/
- PagerDuty Postmortem Documentation：https://postmortems.pagerduty.com/
