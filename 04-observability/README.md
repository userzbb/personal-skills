# 04 · 可观测性：Metrics、Logs、Traces 与 Dashboards

## 这个主题解决什么问题

线上出问题时，最贵的成本通常不是修复，而是定位：用户说"慢"，你知道是入口、某个下游、还是数据库？改动上线后 error rate 升高，是代码问题还是流量结构变化？

可观测性把"猜"变成"查"：先用 metrics 判断**是否受影响、影响多大**，再用 tracing 判断**慢在哪个环节**，最后用 logs 和变更事件确认**具体原因**。它同时也是一套成本工程：信号越多越贵，必须只保留能支持判断的那部分。

本文件夹覆盖四个能力：

- 用 Prometheus scrape 和 query metrics，理解 pull、TSDB、rules 与 cardinality；
- 用 PromQL 把原始 counter 变成 rate、quantile、error budget；
- 用 Grafana 把 query 组织成 on-call 能在一屏内读完的 dashboard；
- 用 Loki 与 OpenTelemetry/Tracing 补齐 logs 和跨服务 trace。

## 三支柱：各自回答什么问题

| 支柱 | 回答的问题 | 数据形态 | 成本 | 典型工具 |
| --- | --- | --- | --- | --- |
| Metrics | 是否异常、异常多大、趋势如何 | 带 label 的数值时间序列 | 低，可长期聚合 | Prometheus、Mimir、Thanos |
| Logs | 具体发生了什么、错误内容是什么 | 带时间戳的文本/结构化事件 | 高，随流量线性增长 | Loki、Elasticsearch |
| Traces | 一次请求慢在哪个服务/调用 | 带 trace_id 的 span 树 | 中，通常采样 | Tempo、Jaeger、OTel Collector |

```mermaid
flowchart LR
  A[应用 / exporter] -->|/metrics scrape| P[Prometheus]
  A -->|logs push| L[Loki]
  A -->|OTLP spans| C[OTel Collector] --> T[Tempo]
  P --> G[Grafana]
  L --> G
  T --> G
  P -->|alerts| AM[Alertmanager]
```

三者不是替代关系。真正好用的组合是：metrics 触发 alert 并给出 service/version 维度，exemplar 把异常 sample 链接到 trace，trace 里的 `trace_id` 出现在 logs 中，logs 的 `service`、`env`、`version` label 与 metrics label 对齐。这样从"哪个服务"到"哪条请求"再到"哪行 log"才是连续路径。

## 文档地图

| 文档 | 核心问题 | 读完能做什么 |
| --- | --- | --- |
| [01 Prometheus 与 PromQL](01-prometheus-promql.md) | metrics 怎么 scrape、怎么存、怎么写 query 和 rules | 独立配置 scrape/relabel，写出可信的 rate、quantile 和 burn rate query |
| [02 Grafana Dashboard](02-grafana-dashboards.md) | dashboard JSON 怎么组织、怎么做成代码 | 用 provisioning/API 交付一个 on-call 可用的 dashboard |
| [03 Loki](03-loki.md) | logs 怎么聚合、LogQL 怎么过滤 | 用低成本的 label 索引查 logs，并与 metrics/traces 关联 |
| [04 OpenTelemetry 与 Tracing](04-opentelemetry-tracing.md) | traces 怎么产生、传播、采样和存储 | 给服务接入 OTel，定位跨服务延迟 |

## 推荐阅读顺序

1. [Prometheus 与 PromQL](01-prometheus-promql.md)：先建立"metrics 是带 label 的时间序列"这个模型，再学 query。不要先背函数。
2. [Grafana Dashboard](02-grafana-dashboards.md)：把 query 变成视图。重点看 `gridPos`、variable、threshold 和 dashboard as code 的交付方式。
3. [Loki](03-loki.md)：logs 的索引模型与 metrics 完全不同，先理解 label 成本，再写 LogQL。
4. [OpenTelemetry 与 Tracing](04-opentelemetry-tracing.md)：最后接入 tracing，用 metrics 和 logs 缩小范围后，再用 trace 定位单次调用。

依赖关系：02 假设你会写基本 PromQL；03/04 可以独立读，但只有和 01/02 的 label 约定对齐，才能在 Grafana 里互相跳转。metrics 到 SLO 的部分继续看 [SLO](../05-sre-incident/01-slo.md) 和 [alerting](../05-sre-incident/02-alerting.md)。

## 前置知识

- Linux 命令行、HTTP 基础：状态码、header、JSON；会用 `curl` 和 `jq`。
- YAML 能读懂缩进、列表和锚点；能写 Docker Compose。
- 容器与 Kubernetes 基础：Pod、Service、Namespace、label/annotation。Kubernetes service discovery 会直接用到这些对象。
- 基础统计：average、quantile、ratio、counter 与 gauge 的区别。至少知道 p95 不是"95% 的请求都小于这个值"这么简单。
- 不需要先学 PromQL 或 LogQL；但需要有一个可以随便重启的本地环境。

## 与其他主题的边界

| 相邻主题 | 本文件夹负责 | 对方负责 |
| --- | --- | --- |
| [SRE 与事故响应](../05-sre-incident/README.md) | metrics/logs/traces 的 collection、query、可视化与 alerting rule 实现 | SLO 目标、error budget 政策、alert 分级与路由、on-call、postmortem |
| [CI/CD 与 GitOps](../01-cicd-gitops/README.md) | instrumentation 接入、dashboard 与 rules 的版本化交付 | 流水线、Deployment 策略、GitOps 同步、密钥注入 |
| [Kubernetes 交付](../02-kubernetes-delivery/README.md) | exporter、ServiceMonitor、采集组件的运行与排障 | chart/manifest 的打包、升级与回滚 |
| [数据库](../03-database/README.md) | 数据库 metrics、slow query log、连接池监控 | schema 变更、migration 与数据回滚 |

一个常见越界：把 alert threshold 写进 dashboard 里。threshold 应该来自 SLO 和 alerting rule（见 [alerting](../05-sre-incident/02-alerting.md)），dashboard 只负责展示当前值和历史，不负责决定叫醒谁。

## 一条最小学习路径

适合一个工作日，全部在本地 Docker Compose 完成：

1. 读 [Prometheus 与 PromQL](01-prometheus-promql.md) 的核心概念和决策表，为一个示例服务列出 RED metrics（Rate、Errors、Duration）。
2. 按该篇练习启动 Prometheus + node-exporter，验证 `up`、`rate`、`histogram_quantile`，并用 `promtool test rules` 跑一条 recording rule。
3. 按 [Grafana Dashboard](02-grafana-dashboards.md) 增加 Grafana，用 provisioning 文件接入 Prometheus，再用 `POST /api/dashboards/db` 推送一个 dashboard 并回读验证。
4. 读 [Loki](03-loki.md)，接入一个 log source，写一条带 label 过滤的 LogQL，并在 dashboard 里加到同一时间范围。
5. 读 [OpenTelemetry 与 Tracing](04-opentelemetry-tracing.md)，用 SDK 或 Collector 发一条 trace，确认能从 metrics/logs 跳转到它。
6. 回到 [SLO](../05-sre-incident/01-slo.md)，把第 2 步的 error rate query 改写成 burn rate alert。

每一步的验收标准写在对应文档的"动手练习"里。本地环境建议固定端口：Prometheus `9090`、node-exporter `9100`、Grafana `3000`、Loki `3100`；端口冲突时只改宿主机映射，不改容器内端口。

## 本地实验环境

本文件夹的练习可以共用一套 Compose。最小拓扑是 Prometheus + node-exporter + Grafana；Loki 在 [Loki](03-loki.md) 的练习里增量加入。

```yaml
services:
  prometheus:
    image: prom/prometheus:v3.2.1
    working_dir: /etc/prometheus
    command: ["--config.file=/etc/prometheus/prometheus.yml", "--storage.tsdb.path=/prometheus", "--storage.tsdb.retention.time=15d"]
    ports: ["9090:9090"]
    volumes: ["./prometheus.yml:/etc/prometheus/prometheus.yml:ro", "./rules:/etc/prometheus/rules:ro", "prom-data:/prometheus"]
  node-exporter:
    image: prom/node-exporter:v1.8.2
    ports: ["9100:9100"]
  grafana:
    image: grafana/grafana:11.3.0
    environment: {GF_SECURITY_ADMIN_PASSWORD: admin}
    ports: ["3000:3000"]
    volumes: ["./grafana/provisioning:/etc/grafana/provisioning:ro", "./grafana/dashboards:/var/lib/grafana/dashboards:ro"]
volumes:
  prom-data:
```

对应目录至少包含 `prometheus.yml`、`rules/`、`tests/`、`grafana/provisioning/`、`grafana/dashboards/`。启动后按以下标准验收：

- [ ] `curl -s localhost:9090/api/v1/targets | jq '.data.activeTargets[].health'` 全部为 `"up"`。
- [ ] Grafana `3000` 能登录（admin/admin），Prometheus data source 是 default，且至少一个 dashboard 能渲染。
- [ ] `promtool test rules tests/lab_test.yml` 通过；recording rule 生成的 metric 能在 `/api/v1/query` 查到。
- [ ] `POST /api/dashboards/db` 返回 `status=success`，`GET /api/dashboards/uid/<uid>` 能回读到相同 panel 数。
- [ ] `docker compose restart` 后 dashboard 和 data source 仍在，说明 provisioning 文件生效，而不是只改了容器内状态。

## 读完自检

- [ ] 能说清 metrics、logs、traces 各自最适合回答什么问题，以及为什么不能只靠其中一种。
- [ ] 能解释为什么 PromQL 里必须先 `rate()` 再 `sum()`。
- [ ] 能说出 `histogram_quantile` 必须保留 `le` 的原因。
- [ ] 能判断一个 dashboard 是"给人看的"还是"给机器 alerting 用的"，并把两者分开。
- [ ] 知道本文件夹与 SLO/alerting 文档的边界，不把策略问题混进 collection config。

## 来源

- 源 skills：`~/.agents/skills/prometheus-configuration/`、`promql/`、`grafana-dashboards/`、`dashboarding/`、`loki/`、`opentelemetry/`、`distributed-tracing/`
- Prometheus 文档：<https://prometheus.io/docs/>
- Grafana 文档：<https://grafana.com/docs/grafana/latest/dashboards/>
- OpenTelemetry 文档：<https://opentelemetry.io/docs/>
