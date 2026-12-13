# SRE 与事故响应

这个主题解决一个核心问题：**如何用可度量的可靠性目标，把"系统够不够稳"变成可执行的日常决策**。它覆盖从 SLO 定义、告警设计，到 Runbook、值班交接、事后复盘的完整闭环。适合已经能部署服务、开始承担生产责任，但还没有形成"可靠性工程"方法的工程师。

## 这个主题解决什么问题

- 告警太多、真假难辨，值班被噪声淹没。
- 没有"多可靠才算够"的共识，可靠性投入靠拍脑袋。
- 故障发生时靠个人经验救火，处置步骤散落在聊天记录里。
- 复盘停留在"下次注意"，行动项没人跟踪。

这套文档的答案是：**SLO 定义目标 → 错误预算量化风险 → 基于预算的告警 → Runbook 承接处置 → On-call 保证响应 → Postmortem 闭环改进**。

```mermaid
flowchart LR
  A[SLI 测量] --> B[SLO 目标 + 错误预算]
  B --> C[告警: 预算燃烧速率]
  C --> D[Runbook 处置]
  D --> E[On-call 响应/升级]
  E --> F[Postmortem 复盘]
  F --> B
```

## 文档列表与推荐顺序

| 顺序 | 文档 | 内容 | 产出物 |
| --- | --- | --- | --- |
| 1 | [SLO](01-slo.md) | SLI/SLO/SLA、目标与窗口选择、错误预算、燃烧速率告警 | 一份可评审的 SLO 定义 + 记录规则 |
| 2 | [告警](02-alerting.md) | 症状 vs 原因、黄金信号、分级、路由、分组/抑制/静默、疲劳治理 | 一组带 Runbook 链接的告警规则与路由策略 |
| 3 | [Runbook](03-runbooks.md) | 把处置步骤写成可执行文档 | 每个告警对应的可执行 Runbook |
| 4 | [On-call](04-on-call.md) | 排班、交接、升级、上下文传递 | 值班手册与交接模板 |
| 5 | [Postmortem](05-postmortem.md) | 无责复盘、根因、行动项跟踪 | 复盘文档与可验证行动项 |

先读 1、2 建立"目标—告警"的因果链，再读 3、4、5 补齐响应流程。不要先写 Runbook 再想告警——顺序反了会得到一堆没人触发的文档。

## 前置知识

- **Prometheus 与 PromQL**：至少会写 `rate()`、`sum by()`、直方图分位数，理解 counter 与 label。见 [Prometheus 与 PromQL](../04-observability/01-prometheus-promql.md)。
- **Grafana 看板**：知道如何把查询放到面板上、如何看时间范围。见 [Grafana 看板](../04-observability/02-grafana-dashboards.md)。
- **基础 Kubernetes / Linux**：能看懂 Pod、Service、HTTP 状态码、磁盘与负载。
- **HTTP 服务的基本认知**：状态码分类、请求延迟、吞吐。

## 与其他主题的边界

| 主题 | 归它管 | 不归它管 |
| --- | --- | --- |
| [可观测性](../04-observability/README.md) | 指标/日志/链路的采集、存储、查询、可视化 | 可靠性目标怎么定、告警该不该发 |
| 本主题（SRE） | 目标设定、错误预算、告警策略、响应流程、复盘 | 具体 Prometheus 部署、Grafana 面板实现 |
| CI/CD | 发布流水线、部署策略、回滚执行 | 发布后是否触发错误预算冻结（由本主题定义） |

一句话：**可观测性提供"眼睛"，SRE 决定"看什么、什么时候喊人、喊人之后做什么"**。SLO 是二者的接口。

## 最小学习路径

1. 读 [SLO](01-slo.md)，用一个真实服务测出当前 SLI，写"测量值 / 提议目标 / 已批准目标"三列，把目标标成 *proposed*，直到评审通过。
2. 按 [告警](02-alerting.md) 的模板写 2–3 条告警：一条快速燃烧（page）、一条慢速燃烧（ticket）、一条饱和预测；全部带 `runbook_url`。
3. 为 page 级告警写 [Runbook](03-runbooks.md)，在测试环境强制触发一次，按文档走一遍并记录卡点。
4. 读 [On-call](04-on-call.md)，把升级链和交接模板落到团队 wiki。
5. 用一次真实或演练故障写 [Postmortem](05-postmortem.md)，行动项必须可验证、有 owner 和截止日期。

## 一条判断原则

任何"可靠性改进"提案，先问三个问题：

1. 它保护的是哪条 SLI？——保护不了用户感知的改动，优先级要降。
2. 它消耗或补充多少错误预算？——说不出量级的投入，无法和功能开发比较。
3. 它让值班更安静还是更吵？——新增告警必须有明确的处置动作，否则就是负债。

## 来源 skill 映射

| 文档 | 来源 skill |
| --- | --- |
| `01-slo.md` | `slo-implementation` |
| `02-alerting.md` | `alerting-irm` |
| `03-runbooks.md` | `runbook` |
| `04-on-call.md` | `on-call-handoff-patterns` + `oncall-irm` |
| `05-postmortem.md` | `postmortem-writing` |

## 官方文档

- Google SRE Book: <https://sre.google/sre-book/table-of-contents/>
- Google SRE Workbook — Alerting on SLOs: <https://sre.google/workbook/alerting-on-slos/>
- Grafana Alerting: <https://grafana.com/docs/grafana/latest/alerting/>
- Prometheus Alerting: <https://prometheus.io/docs/practices/alerting/>
- Prometheus Alertmanager: <https://prometheus.io/docs/alerting/latest/alertmanager/>
