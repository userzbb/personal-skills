# On-call：一套可 handoff 的工程系统

## 一句话定位

On-call 不是"谁手机响谁上"，而是一套从 alert routing、severity response、escalation 到 handoff 与 postmortem 的运行机制；它的目标是稳定地缩短 ack 与 recovery 时间（MTTA / MTTR），同时不把 on-call 的人烧穿。

## 学习目标

- 说清 on-call 工程师的职责边界，以及哪些事不该由他独自承担。
- 用 severity 决定"是否 page、多久 ack、找谁 escalation、多久同步一次"。
- 在 30 分钟重叠窗口内完成一次信息无损的 shift handoff（context transfer）。
- 在 incident 进行中 handoff Incident Commander（IC）角色而不丢上下文。
- 用 rotation、alert 降噪和 follow-up 控制 on-call fatigue。

## 核心概念 / 心智模型

### On-call 的三条主线

| 主线 | 具体内容 | 产出 |
| --- | --- | --- |
| Response | ack alert、判断 impact、按 runbook 缓解、决定 rollback | 恢复的服务 + timeline |
| Communication | 声明 incident、指定 IC、按节奏更新 status page 和相关方 | 一致的对外口径 |
| Record | 记录关键决策与时间戳、写 handoff、提名 postmortem | 可 handoff 的上下文 |

### Alert 必须可行动

每一条 page 都应该带三样东西：impact（哪个用户功能）、处置入口（runbook）、证据入口（dashboard / 查询）。没有 runbook 的 page 是待办事项，不是规范。Alert 质量直接决定 on-call 负担，参见 [alerting](02-alerting.md) 与 [Runbook](03-runbooks.md)。

### Severity 与 response

下表是**示例基线**，必须按团队规模、SLO 和合同校准；与 [SLO](01-slo.md) 的 error budget burn rate 对齐时，分级会更客观。

| Severity | 典型判定（示例） | Response | Ack 目标 | Auto-escalation | Communication |
| --- | --- | --- | --- | --- | --- |
| P1 | 全站或核心链路不可用、数据丢失、security incident | 立即 page + 声明 incident + 指定 IC | 5 分钟 | 10 分钟未 ack → 二级；30 分钟未缓解 → 经理/IC | 每 30 分钟 status page |
| P2 | 核心功能显著降级，或 error budget 快速燃烧 | page | 15 分钟 | 30 分钟未 ack → 二级 | 每 1 小时 |
| P3 | 局部降级、有可用 workaround | 工作时间 ticket，不 page | 1 个工作日 | 3 天未处理 → team lead | 按需 |
| P4 | 无用户影响的技术债/观察项 | 进 backlog | 不适用 | 不适用 | 无 |

Ack 指人已在 incident channel 回应并开始判断，不等于已修复。Severity 一旦确定就写进 channel 标题，避免每个人心里有不同的级别。有的团队用 SEV1–SEV4，与 P1–P4 的映射必须在团队内固定。

### Escalation 是正确 action，不是失败

Escalation 分两类：**auto-escalation**（ack 超时、alert 重复）和**手动 escalation**（需要无 permission 的系统、impact 跨服务、涉及数据/security、决策超出个人授权）。团队要明确说"escalation 不扣分"，否则 on-call 的人会拖到无法收拾才叫人。

Escalation chain 保持短而确定：Primary → Secondary → 团队负责人/IC → 相关方（security、legal、厂商）。Grafana IRM 建议 chain 不超过 4 级，并且最后一步必须是确定 action（通知到人、转 ticket 或自动恢复），不能悬空。

### Rotation 与 fatigue 控制

- **Primary / Secondary**：二级不是"备用手机"，而是能在 ack 超时后接手并具备同等 permission 的人。
- **Rotation**：以一周为单位、单班不超过 12 小时；跨时区团队用 follow-the-sun，避免长期夜班。
- **Load 红线**：若某人一夜被 page 超过 2 次、或连续两周 on-call，必须 review alert 质量，而不是要求"再坚持一下"。
- **Compensation 与保护**：on-call 后的调休、on-call 津贴、非 on-call 时间的免打扰，是机制的一部分，不是福利点缀。

### Handoff 的五个组件

| 组件 | 回答的问题 |
| --- | --- |
| Active incidents | 现在什么还坏着？谁在负责？下次更新何时？ |
| Ongoing investigations | 哪些问题在查？查到哪一步？下一步是什么？ |
| Recent changes | 过去 7 天 deployment / config / 基础设施改了什么？ |
| Known issues & workarounds | 有哪些已知坑和临时绕法？ |
| Upcoming events | 下一班将遇到哪些 maintenance、release、流量高峰？ |

推荐 30 分钟重叠：outgoing 提前 15 分钟写文档；重叠前 15 分钟 incoming 读文档，后 15 分钟双方同步并验证 alert routing。时间不够时用异步模板，但**验证 page 能到达 incoming** 这一步不能省。

### Incident Commander 做什么

IC 对**协调**负责，不对具体修复负责：宣布 severity、指定 Ops Lead / Comms Lead / Scribe、控制节奏、决定是否 escalation 或 rollback、维护单一信息源、在结束时宣布恢复。IC 亲自 debug 会让 communication 和记录同时断档；小团队里 IC 可以兼操作，但必须在 channel 里明确声明"我现在兼任 Ops"。

## 标准工作流

1. **Shift 开始前**：读 handoff 文档，确认 PagerDuty/Slack routing（发一条测试 alert），检查 VPN、cluster permission、dashboard 和近期 change 日历。
2. **Shift 中 ack**：在目标时间内 ack；判断 impact 和 severity；P1/P2 立即开 incident channel 并声明 severity。
3. **Shift 中处置**：指定角色，按 runbook 缓解；每个关键 action 在 channel 留时间戳；按 severity 节奏更新 status page。
4. **Handoff**：提前 15 分钟写文档，重叠 30 分钟（前 15 分钟读/问，后 15 分钟复述与验证）；outgoing 离线后 15 分钟内仍可被联系。
5. **Shift 后**：把模糊项转成 ticket，更新失效的 runbook，提名需要 postmortem 的 P1/P2，标记噪音 alert。

决策点：**page 还是 ticket** 看 severity 表；**继续处理还是 escalation** 看时间盒（例如 P1 15 分钟无进展就叫人）；**是否声明 incident** 看是否有客户 impact 或不确定性——宁可早声明后降级。

## 关键命令与配置

### Alertmanager → Grafana IRM/OnCall

```yaml
# alertmanager.yml：把 alert 送进 IRM，由它做 routing 和 escalation
receivers:
  - name: grafana-oncall
    webhook_configs:
      - url: https://<stack>.grafana.net/integrations/v1/alertmanager/<id>/
        send_resolved: true     # 恢复时自动关闭 alert group
        max_alerts: 100         # 防止超大 payload 被丢弃

route:
  receiver: grafana-oncall
  group_by: [alertname, cluster]
  group_wait: 30s
  group_interval: 5m
  repeat_interval: 4h
```

Grafana OnCall OSS 已进入 maintenance mode，云上用户使用 IRM；integration、route、escalation chain、schedule 的概念相同。URL 与 `<id>` 需按实际 stack 替换。

### Escalation chain 示例

```text
1. 通知 Primary On-Call（Important Notifications）
2. 5 分钟未 ack → 再次通知 Primary On-Call
3. 10 分钟未 ack（P1）→ Secondary；30 分钟未 ack（P2）→ Secondary
4. 30 分钟未缓解 → 经理/IC 与相关方
5. 触发 webhook（转 PagerDuty / ticket）
```

上线前用 UI 的 "Send demo alert" 或 `amtool alert add foo severity=critical team=platform` 打一条测试 alert，确认 routing、on-call 人和 Slack channel 都对。Slack 消息支持 Acknowledge / Resolve / Silence，`/escalate` 与 `/oncall` 可直接在 channel 操作。

### 用 Terraform 管理 rotation

```hcl
resource "grafana_oncall_schedule" "platform" {
  name   = "Platform On-Call"
  type   = "calendar"
  shifts = [grafana_oncall_on_call_shift.weekday.id]
}
resource "grafana_oncall_on_call_shift" "weekday" {
  name           = "Weekday"
  type           = "rolling_users"
  start          = "2026-01-05T09:00:00"
  duration       = 3600 * 8
  frequency      = "weekly"
  users_per_slot = 1
  rolling_users  = [["user-a"], ["user-b"], ["user-c"]]
  # 字段名、start 与 duration 需按当前 Grafana provider 文档验证
}
```

### 确认"现在谁 on-call"

```bash
TOKEN=<api-key>
curl -s "https://<stack>.grafana.net/api/v1/schedules/<schedule_id>/next_oncall/" \
  -H "Authorization: Bearer $TOKEN" \
  -H "X-Grafana-URL: https://<stack>.grafana.net" | jq '.users[0]'
```

### Handoff 模板

```markdown
# On-Call Handoff：platform / 2026-12-13 09:00 UTC
**Outgoing:** @alice（12-06 → 12-13） | **Incoming:** @bob（12-13 → 12-20）
<!-- 时间统一 UTC；shift 边界写清，避免"今天"歧义 -->

## 1. Active incidents
- 无。<!-- 写"无"，不要删小节：空小节与漏写无法区分 -->

## 2. Ongoing investigations
### checkout 间歇 timeout（ENG-1234）— Investigating
- Impact：约 0.1% 请求 timeout，集中在 02:00–03:00 UTC
- 已做：增加 logs（PR #567）；已排除 release 相关
- 下一步：对比 backup 窗口 logs；若确认，调整 backup 时间
- 链接：dashboard / runbook / thread / ticket
<!-- "已做 / 下一步 / 证据链接"三件套，避免下一位重复劳动 -->

## 3. Recent changes（近 7 天）
| 时间 | Change | 风险 |
| --- | --- | --- |
| 12-12 | api-gateway v3.2.1 | 低，已观察 24h |
| 12-11 | rate limit 1000 → 1500 RPS | 中，关注 429 |

## 4. Known issues & workarounds
- Grafana 周一早晨加载慢：等 08:00 UTC cache 预热；OPS-456

## 5. Upcoming events
| 时间 | 事件 | Impact | 联系人 |
| --- | --- | --- | --- |
| 12-15 02:00 | DB maintenance | 5 分钟 read-only | @dba |
| 12-16 | v5.0 release | 重点 monitoring | @release |

## 6. Escalation reminders
| 问题 | 一线 | 二线 |
| --- | --- | --- |
| 支付 | @payments-oncall | @payments-lead |
| 数据库 | @dba | @infra-lead |

## 7. Handoff 前验证
- [ ] 测试 alert 已发，incoming 在 PagerDuty + Slack 收到
- [ ] incoming 能复述 top 3 风险
- [ ] permission / VPN / dashboard 可用
<!-- 未完成以上项不算 handoff 完成 -->
```

进行中的 incident handoff 要额外写：current state、已知事实、已做 action、接下来必须做什么、关键角色、对外 communication 状态。Outgoing 即使下线，也应保持 15 分钟可联系。

## 决策与取舍

| 方案 | 适用 | 代价 |
| --- | --- | --- |
| 单一 Primary + auto-escalation | 小团队、alert 量低 | 单点 fatigue；节假日风险高 |
| Primary + Secondary | 有明确 backup 责任人 | 需要两套 permission 与培训 |
| Follow-the-sun | 跨时区、7×24 服务 | 协调成本高，handoff 质量要求高 |
| 工作时间 on-call（P3/P4 转 ticket） | 非核心业务 | 夜间故障恢复慢，需明确合同边界 |

## 常见坑 / 反模式

| 症状 | 原因 | 修复 |
| --- | --- | --- |
| Incoming 漏掉关键问题 | handoff 文档只写"无异常" | 每节必须有内容或显式"无"；设 handoff 门禁 |
| Incident 中没人对外 communication | IC 同时在 debug | 明确 IC 只协调；指定 Comms Lead |
| Alert 半夜狂响却无人处理 | alert 不可行动、无 runbook | alert 评审，降噪并补处置入口 |
| On-call 的人越来越疲惫 | 长期夜班、无 load 红线 | rotation、follow-the-sun、按 page 量整改 |
| Escalation 拖到不可收拾 | 文化上把 escalation 当失败 | 公开说"escalation 是正确 action"，设时间盒 |

## 动手练习

两人一组，做一次 30 分钟的完整 handoff drill，材料可以是真实 shift 或构造场景。

1. Outgoing 用模板写文档：2 个进行中 investigation、1 个已解决 incident、1 个即将 release、1 个已知 workaround。
2. Incoming 先独立读文档 15 分钟，再开 15 分钟同步；outgoing 只回答，不替对方总结。
3. Incoming 触发一条测试 alert，确认 PagerDuty 与 Slack 都能收到。
4. Incoming 复述 top 3 风险、对应 runbook 和下次更新时间。
5. 追加一次 incident 中 handoff：IC 转交，写清 current state / what we know / what we've done / what needs to happen / key people / comms。

**验收标准**

- 每个小节都有内容或显式"无"，没有空白。
- Incoming 5 分钟内收到测试 page，且能指出 routing 配置。
- Incoming 能说出至少 3 个风险及其 runbook 链接。
- Incident handoff 后 15 分钟内，outgoing 仍可被联系。
- 文档含时间戳、链接和 owner，不以"问我就行"作为唯一信息源。
- Drill 中发现的模糊项至少产生一个 ticket。

## 自检清单

- [ ] 每条 page 都有 impact、runbook、dashboard 链接。
- [ ] P1/P2 有明确 ack 时限和 auto-escalation 路径。
- [ ] Escalation chain 不超过 4 级，最后一步是确定 action。
- [ ] 有 Primary/Secondary 或等效 backup 机制。
- [ ] 每次 handoff 有文档、有同步、有测试 page。
- [ ] Incoming 能复述当前风险和下一步。
- [ ] IC 角色和 Ops/Comms/Scribe 分工已定义。
- [ ] On-call load 被度量，噪音 alert 有整改闭环。
- [ ] Shift 后 follow-up 进入 ticket 和 postmortem 流程。

## 对应 skill 与延伸阅读

- 源 skill：`/root/.agents/skills/on-call-handoff-patterns/SKILL.md`、`/root/.agents/skills/oncall-irm/SKILL.md`
- 相关文档：[SLO](01-slo.md)、[alerting](02-alerting.md)、[Runbook](03-runbooks.md)、[Postmortem](05-postmortem.md)
- Grafana OnCall 文档：https://grafana.com/docs/oncall/latest/
- Grafana Cloud IRM：https://grafana.com/docs/grafana-cloud/alerting-and-irm/
- Google SRE Book — Being On-Call：https://sre.google/sre-book/being-on-call/
