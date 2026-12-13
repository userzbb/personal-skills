# Prometheus 与 PromQL：把 metrics 变成可查询的事实

## 一句话定位

当你要回答"服务是否正常、error rate 多高、p95 慢在哪里、还剩多少 error budget"时，用 Prometheus scrape metrics、用 PromQL query。它适合数值型、可按 label aggregate、需要 alerting 的信号；不适合查单条 log 或完整 trace。

## 学习目标

- 画出 service discovery → scrape → TSDB → rule evaluation 链路，判断故障在 target、storage 还是 query。
- 写出 static/file_sd/Kubernetes SD 的 scrape config，用 relabel 控制 target 与 label。
- 正确使用 `rate`/`irate`/`increase`、aggregation 和 `histogram_quantile`，解释 NaN 与空结果。
- 写 recording/alerting rule，用 `promtool` 单测，并实现 SLO burn rate query。
- 用 HTTP API 和 `promtool` 定位 no data、慢 query 和 high cardinality。

## 核心概念 / 心智模型

### scrape 与 query 链路

```mermaid
flowchart LR
  A[应用 /metrics] -->|scrape| P[Prometheus]
  B[node-exporter] -->|scrape| P
  P -->|alerts| AM[Alertmanager]
  P -->|PromQL /api/v1| G[Grafana]
  P -->|remote_write / sidecar| T[(Thanos / Mimir)]
```

Prometheus 只做四件事：service discovery、按周期 scrape `/metrics`、写入本地 TSDB、按 `evaluation_interval` 做 rule evaluation。它不负责 alert routing（Alertmanager）、可视化（Grafana）和长期全局 storage（Thanos/Mimir）。排障时先分清是哪一段。

Pull 模型有三个后果：`up` 是 Prometheus 合成的健康 metric（1=成功，0=失败）；scrape interval 就是分辨率上限，15s 看不到 1s 尖峰；target 必须网络可达。跨 NAT 用 remote write；`Pushgateway` 只适合批处理任务，且不会自动清理旧 metric。

### 数据模型：series 才是身份

```text
http_requests_total{job="api", instance="10.0.0.5:8080", method="GET", status="500"} 42 1760000000  # value timestamp
```

metric name 也存在 `__name__` label 里。一个 metric name + 一组完整 label = 一个 series；任一 label 值变化都会产生新 series。**cardinality 就是活跃 series 数**，它决定内存、query 和 storage 成本。`job`、`instance` 由 scrape 自动附加。

metric 分四类：counter 只增（可 reset），用 `rate`/`increase`；gauge 可升可降，用 `avg_over_time`/`delta`；histogram 在服务端分桶，产生 `_bucket{le}`、`_sum`、`_count`，可跨 instance aggregate；summary 在客户端算 quantile，**不能**跨 instance aggregate。

### PromQL 的四种返回类型

PromQL 返回 instant vector（`up`）、range vector（`up[5m]`）、scalar（`1 - x`）或 string。range selector 只能跟在向量选择器后；对任意表达式开窗用 subquery：`avg_over_time(rate(http_requests_total[5m])[1h:5m])`。

## 标准工作流

1. **定义 SLI**：写清用户看到的坏事件，例如 5xx ratio、p95 > 300ms。SLO 与 error budget 见 [SLO](../05-sre-incident/01-slo.md)。
2. **设计 metric 与 instrumentation**：命名用 `<namespace>_<subsystem>_<name>_<unit>`，counter 加 `_total`，时间用秒、大小用 bytes。label 只放**有界**维度（service、method、status、region），不要放 user_id、request_id、原始 URL。
3. **配置 scrape 与 relabel**：选择 service discovery，设置 `scrape_interval`/`scrape_timeout`；丢弃无用 target、补 `env`/`cluster`、提取 `namespace`/`pod`，并用 `metric_relabel_configs` 丢掉 high cardinality label。
4. **验证 scrape**：看 `up`、`scrape_duration_seconds`、`scrape_samples_scraped`；`up=0` 先看 target 的 `lastError`。
5. **固化 query**：dashboard/alerting 反复使用的表达式写成 recording rule，命名 `<level>:<metric>:<operation>`。
6. **接 alerting**：alerting rule 只判断条件，grouping、inhibition、silence、routing 交给 Alertmanager，策略见 [alerting](../05-sre-incident/02-alerting.md)。

**决策点**：能用聚合 metric 回答的问题，不要引入 logs；需要单次请求细节时才上 trace/log。metric 选错，后面的 dashboard 和 alert 都建立在错误事实上。

## 关键命令与配置

### prometheus.yml（带注释）

```yaml
global:
  scrape_interval: 15s        # 分辨率与写放大
  scrape_timeout: 10s         # 必须 < scrape_interval
  evaluation_interval: 15s    # rule evaluation 周期
  external_labels: {cluster: prod-sh, replica: prom-a}  # replica 供 Thanos 去重
rule_files: ["rules/*.yml"]   # 相对 prometheus.yml 所在目录（不是 CWD）
alerting:
  alertmanagers: [{static_configs: [{targets: ["alertmanager:9093"]}]}]
scrape_configs:
  - job_name: prometheus
    static_configs: [{targets: ["localhost:9090"]}]
  - job_name: node
    static_configs: [{targets: ["node-exporter:9100"], labels: {env: prod}}]
  - job_name: kubernetes-pods
    kubernetes_sd_configs: [{role: pod}]
    relabel_configs:
      - {source_labels: [__meta_kubernetes_pod_annotation_prometheus_io_scrape], action: keep, regex: "true"}
      - {source_labels: [__meta_kubernetes_namespace], target_label: namespace}
      - {source_labels: [__meta_kubernetes_pod_name], target_label: pod}
    metric_relabel_configs:
      - {regex: "container_id|pod_uid", action: labeldrop}
```

`relabel_configs` 作用于**发现到的 target**（此时只有 `__meta_*`、`__address__`、`__scheme__` 等内部 label），`metric_relabel_configs` 作用于**scrape 后的 sample**。`keep`/`drop` 把 `source_labels` 用 `;` 拼接后做整串正则匹配；`replace` 是默认动作。改端口时用注解里的端口重写 `__address__`：`source_labels: [__address__, __meta_kubernetes_pod_annotation_prometheus_io_port]`，`regex: "([^:]+)(?::\d+)?;(\d+)"`，`replacement: "$1:$2"`，`target_label: __address__`。

### recording 与 alerting rules

```yaml
groups:
  - name: recording
    rules:
      - {record: job:http_requests:rate5m, expr: 'sum by (job) (rate(http_requests_total[5m]))'}
      - {record: job:http_errors:ratio5m, expr: 'sum by (job) (rate(http_requests_total{status=~"5.."}[5m])) / sum by (job) (rate(http_requests_total[5m]))'}
      - {record: job:http_request_duration:p95, expr: 'histogram_quantile(0.95, sum by (job, le) (rate(http_request_duration_seconds_bucket[5m])))'}
  - name: alerting
    rules:
      - alert: HighErrorBurnRate
        expr: (sum by (job) (rate(http_requests_total{status=~"5.."}[1h])) / sum by (job) (rate(http_requests_total[1h]))) / 0.001 > 14.4
        for: 5m
        labels: {severity: page}
        annotations: {summary: '{{ $labels.job }} 1h burn rate {{ printf "%.1f" $value }}x', runbook_url: 'https://runbooks.example.com/high-error-rate'}
```

recording rule 把易变、昂贵的表达式固化成新 metric，降低 dashboard query 成本；命名遵循 `<聚合层级>:<metric>:<操作与窗口>`，窗口写进名字。`for` 控制 pending → firing 的持续时间；`keep_firing_for` 可减少条件短暂恢复时的抖动。Prometheus 只把 firing 的 alert 推给 Alertmanager，**没有 Alertmanager 就不会有 notification**，但 `/alerts` 页面仍能看到状态。

### PromQL 核心模式

```promql
# 先 rate 再 aggregate；顺序反了会丢失 counter reset 语义
sum by (service) (rate(http_requests_total[5m]))
# error ratio；分母 > 0 避免 0/0
sum(rate(http_requests_total{status=~"5.."}[5m])) / (sum(rate(http_requests_total[5m])) > 0)
# p95；内层保留 le，否则 NaN
histogram_quantile(0.95, sum by (le, service) (rate(http_request_duration_seconds_bucket[5m])))
# distinct label values
count(count by (user_id) (http_requests_total))
# absent 只表示 series 消失；instance 在但 scrape 失败用 up == 0
absent(up{job="api"})
avg_over_time(up{job="api"}[5m]) < 0.9
# SLO burn rate：1h error ratio / (1 - 0.999)
(sum(rate(http_requests_total{status=~"5.."}[1h])) / sum(rate(http_requests_total[1h]))) / 0.001
```

`absent()` 只在没有匹配 series 时返回 1；如果 target 存在但 scrape 失败，`up` 仍然存在且值为 0，此时应该用 `up == 0`。两者对应两种不同故障，不能互相替代。burn rate 1 表示按当前速度到 30 天窗口结束时刚好用完 error budget；14.4 表示 1 小时烧掉 30 天预算的 2%。生产上通常用多窗口：长窗口（1h/6h/3d）确认趋势，短窗口（5m/30m）确认故障仍在发生。30 天 `increase` 的 sample 量很大，应改用 recording rule 或 Thanos 预聚合。

### query 调试工作流

```bash
# 1. target 健康与错误
curl -s localhost:9090/api/v1/targets | jq '.data.activeTargets[] | {job: .labels.job, health, lastError}'
# 2. metric/label 是否存在（空结果先查这里）
curl -sG --data-urlencode 'match[]=http_requests_total{job="api"}' localhost:9090/api/v1/series | jq '.data | length'
# 3. 固定时间点求值，排除“现在没流量”的干扰
curl -sG --data-urlencode 'query=sum(rate(http_requests_total[5m])) by (job)' --data-urlencode 'time=2026-12-13T10:00:00Z' localhost:9090/api/v1/query | jq '.data.result'
promtool check config prometheus.yml && promtool check rules rules/*.yml
curl -s localhost:9090/api/v1/status/tsdb | jq '.data.seriesCountByMetricName[:5]'
```

慢 query 的典型原因：series 太多、范围太大、正则过宽（`{__name__=~".+"}`）、在大量 series 上 aggregate。先缩小 selector 和时间窗，再把稳定表达式变成 recording rule；不要靠调大 `--query.timeout` 掩盖。
## 决策与取舍

### service discovery

| 方式 | 适用场景 | 代价与风险 |
| --- | --- | --- |
| `static_configs` | 少量固定 target、本地实验 | 改 config 要 reload；机器增减容易漏改 |
| `file_sd_configs` | CMDB/脚本生成 target 列表 | 需原子写文件；格式错误会让整批 target 消失 |
| `kubernetes_sd_configs` | Pod/Service/Endpoints 动态变化 | 需 RBAC；`__meta_*` label 多，必须 relabel 收窄 |

### storage 与 HA

| 方案 | 适用场景 | 代价 |
| --- | --- | --- |
| 单机本地 TSDB | 单集群、retention 15–30 天 | 无 HA；磁盘故障即丢历史 |
| 双 replica + Alertmanager cluster | 中小规模 HA | 双倍 storage；query 必须去重，否则 `sum` 翻倍 |
| federation（`/federate`） | 分层聚合、跨集群汇总 | 只返回 `match[]` 匹配的 series，不是全局原始 query |
| Thanos | 长期 storage、全局 query、downsampling | 组件多（sidecar/querier/store/compactor）；对象存储成本 |
| Mimir / Cortex | 多租户、大规模、水平扩展 | 运维复杂，依赖对象存储与 cache |

HA 的关键不是"起两个 Prometheus"，而是**去重**：两个 replica 用相同 `external_labels`、不同 `replica`，query 层（Thanos Querier 的 `--query.replica-label=replica`）只保留一份。alerting 侧还要用 `alert_relabel_configs` 去掉 `replica`，否则 Alertmanager 会把两个 replica 的同一 alert 当成两条。federation 只拉 `match[]` 选中的 series（配 `honor_labels: true`），适合汇总子集群的 recording rule，不适合拉原始 high cardinality metric。

`rate` 平滑整个窗口，适合 dashboard、alert、SLO；`irate` 只用最后两个 sample，只适合观察瞬时趋势，不能用于 alerting；`increase` 是窗口内总增量（带外推，可能出现小数），适合计数和 error budget；gauge 用 `delta`/`avg_over_time`，不要用 `rate`。range 至少是 scrape interval 的 4 倍：15s scrape 至少 `[1m]`，实践常用 `[5m]`。

## 常见坑 / 反模式

| 症状 | 原因 | 修复 |
| --- | --- | --- |
| error rate 量级明显偏大/偏小 | 先 `sum(counter)` 再 `rate`，或对已聚合值做 `rate` | 永远先 `rate` 再 aggregate |
| p95 返回 NaN 或明显偏低 | 内层聚合丢了 `le`；或 bucket 太少、没有 `+Inf` | `sum by (le, ...)`；检查 bucket 布局 |
| query 返回空 | range 小于 4×scrape；label 拼错；target 没被 scrape | 查 `/api/v1/series`，再核对窗口 |
| alert 不触发 | 只写了 `absent()`，但 instance 还在、只是 `up=0` | 区分 `absent(up)` 与 `up == 0` |
| Prometheus 内存持续上涨 | high cardinality label（user_id、path、error message） | 在 `metric_relabel_configs` 删除，或改存 logs |
| 磁盘被写满 | 只设了 `retention.time`，没设 `retention.size` | 两个上限都设，并监控实际增长 |
| HA query 结果翻倍 | 两个 replica 都被 query 且未去重 | Thanos `--query.replica-label` 或 Mimir 去重 |
| scrape 持续超时 | `scrape_timeout` 接近或大于 interval | timeout 降到 interval 的 50%–80%，优化 `/metrics` |

## 动手练习

用 Docker Compose 起 Prometheus + node-exporter，加一条 recording rule 和一条 alert，验证 query 与 rule（不启动 Alertmanager，alert 只在 `/alerts` 可见）。

```yaml
services:
  prometheus:
    image: prom/prometheus:v3.2.1
    working_dir: /etc/prometheus
    command: ["--config.file=/etc/prometheus/prometheus.yml", "--storage.tsdb.path=/prometheus", "--storage.tsdb.retention.time=15d", "--web.enable-lifecycle"]
    ports: ["9090:9090"]
    volumes: ["./prometheus.yml:/etc/prometheus/prometheus.yml:ro", "./rules:/etc/prometheus/rules:ro", "prom-data:/prometheus"]
  node-exporter:
    image: prom/node-exporter:v1.8.2
    ports: ["9100:9100"]
volumes:
  prom-data:
```
`prometheus.yml` 复用上文示例，保留 `prometheus` 与 `node` 两个 job，`rule_files` 指向 `rules/*.yml`。新增规则：

```yaml
# rules/lab.yml
groups:
  - name: lab
    rules:
      - {record: instance:node_cpu:utilization, expr: '100 - avg by (instance) (rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100'}
      - alert: InstanceDown
        expr: up{job="node"} == 0
        for: 1m
        labels: {severity: warning}
        annotations: {summary: "node-exporter down: {{ $labels.instance }}"}
```

在 `tests/lab_test.yml` 写一个最小单测（不要放进 `rules/`，否则会被 `rule_files: rules/*.yml` 当成规则加载）：

```yaml
rule_files: ["../rules/lab.yml"]
evaluation_interval: 1m
tests:
  - interval: 1m
    input_series:
      - series: 'node_cpu_seconds_total{instance="lab",mode="idle"}'
        values: '0+60x10'
    promql_expr_test:
      - {expr: instance:node_cpu:utilization, eval_time: 10m, exp_samples: [{labels: 'instance:node_cpu:utilization{instance="lab"}', value: 0}]}
```

步骤：

1. `docker compose up -d`，访问 `http://localhost:9090/targets`，确认两个 target 都是 UP。
2. 运行 `promtool check config prometheus.yml && promtool check rules rules/*.yml && promtool test rules tests/lab_test.yml`。
3. 在 UI 执行 `up`、`rate(node_cpu_seconds_total{mode="idle"}[5m])`、`instance:node_cpu:utilization`，确认 recording 值与手写表达式一致。
4. `docker compose stop node-exporter`，等待 1–2 分钟，在 `/alerts` 看 `InstanceDown` 从 pending 变为 firing；观察 `up{job="node"}` 与 `absent(up{job="node"})` 的变化时间差。

验收标准：

- [ ] `/api/v1/targets` 中两个 job 的 `health` 均为 `up`，且 `promtool test rules` 通过、recording metric 与手写表达式误差小于 0.01。
- [ ] 停掉 node-exporter 后 2 分钟内 alert 进入 firing；能解释为何 `absent()` 不会立刻触发。
- [ ] 能指出本实验中 series 最多的 metric，并说明哪类 label 最可能造成 cardinality 问题。

## 自检清单
- [ ] 能解释 `rate` 与 `irate` 的窗口差异，以及为什么 alerting 不用 `irate`。
- [ ] 能写出保留 `le` 的 `histogram_quantile`，并说明 bucket 布局对 p99 的影响。
- [ ] 能区分 `absent(up)`、`up == 0` 和 `avg_over_time(up[5m]) < 0.9`。
- [ ] 能为一个 99.9% SLO 写出 1h burn rate，并解释 14.4 的含义。
- [ ] 能用 `metric_relabel_configs` 删除一个 high cardinality label，并说明副作用。

## 对应 skill 与延伸阅读

- 源 skills：`~/.agents/skills/prometheus-configuration/`、`~/.agents/skills/promql/`
- [PromQL basics](https://prometheus.io/docs/prometheus/latest/querying/basics/) / [functions](https://prometheus.io/docs/prometheus/latest/querying/functions/)
- [Configuration](https://prometheus.io/docs/prometheus/latest/configuration/configuration/) / [Alerting rules](https://prometheus.io/docs/prometheus/latest/configuration/alerting_rules/) / [Thanos](https://thanos.io/tip/thanos/getting-started.md/)
- 下一步：[Grafana dashboard](02-grafana-dashboards.md)、[SLO](../05-sre-incident/01-slo.md)、[alerting](../05-sre-incident/02-alerting.md)
