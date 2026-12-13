# Loki：logs aggregation 与 LogQL

## 一句话定位

Loki 是"只索引 label、不索引正文"的 logs aggregation 系统；当你要在可接受成本下集中查询、关联 logs 并做 alerting 时使用它。metrics 看 [Prometheus 与 PromQL](01-prometheus-promql.md)，跨请求 trace 看 [OpenTelemetry 与 Tracing](04-opentelemetry-tracing.md)。

## 学习目标

- 解释 Loki 为什么不建全文索引，以及这对查询模型和成本的影响。
- 区分 stream label、structured metadata 与查询时解析字段，控制 cardinality。
- 写出可用的 LogQL：stream selector、line filter、parser、metric query、`unwrap` aggregation。
- 用 Alloy 或 Promtail 接入日志，并定位"日志为什么查不到"。
- 为 logs 配置 retention，判断何时该用 logs、metrics 或 traces 排障。
- 说清三种 signal 的边界：metrics 看趋势与 alerting，logs 看单次 event 细节，traces 看单请求跨 service 路径。

## 核心概念 / 心智模型

### 为什么 logs 需要另一种索引模型

logs 量通常比 metrics 高一到两个数量级，查询模式却高度固定：先按 service/环境缩小范围，再在少量 logs 里做文本过滤。Elasticsearch 那类系统为每个 token 建倒排索引，写入与存储成本随正文增长；Loki 只把 **stream label 组合**建索引，正文压缩成 chunk，查询时对命中的 chunk 并行扫描。

代价是**没有 label 的查询会非常慢**；收益是写入便宜、存储便宜、运维简单。后面的 label 设计和查询写法都是这条取舍的推论。

### 写路径与读路径

```mermaid
flowchart LR
  C[Agent] --> D[Distributor] --> I[Ingester]
  I --> O[(对象存储 chunks)]
  QF[Query Frontend] --> Q[Querier] --> I
  Q --> O
```

- **Distributor**：校验租户与 label、计算 stream 哈希、按复制因子写 ingester；限流与单行大小检查也在这里拒绝。
- **Ingester**：内存中把同 stream 的 logs 压成 chunk，写 WAL，定期 flush 到 object storage；查询热数据时优先问它。
- **Query Frontend**：按时间切片、并行、重试、缓存结果，是慢查询的第一道缓冲。
- **Querier**：合并 ingester 与 object storage 的结果并执行 LogQL。
- **Compactor**：索引压缩、去重、执行 retention。**retention 不是写入时过期，而是 compactor 删 chunk 和索引**。
- **Ruler**（可选）：用 LogQL metric query 做 alerting，思路与[alerting](../05-sre-incident/02-alerting.md)中的症状 alerting 一致。

### label、structured metadata 与解析字段

| 层 | 进索引 | 决定 stream | 典型字段 | 查询方式 |
| --- | --- | --- | --- | --- |
| stream label | 是 | 是 | `app`、`env`、`cluster`、`namespace` | `{app="api"}` |
| structured metadata | 否（随行存储） | 否 | `trace_id`、`pod`、`level` | parser 后或直接 label filter（2.9+，按版本验证） |
| 正文解析字段 | 否 | 否 | `status`、`duration`、`path` | `\| json` / `\| logfmt` 后过滤 |

关键区别：**每增加一个 stream label 就多一个索引维度**。stream 数近似所有 label 取值的笛卡尔积；把 `request_id`、`pod` 做成 label 会瞬间制造百万级 stream，拖垮 ingester 内存和索引。

Cardinality = 单 label 的不同取值数，组合后决定 stream 总数。取值受控的（环境、区域、服务名）适合做 label；随请求/实例变化的（`trace_id`、`user_id`、pod 名、原始 URL）放 structured metadata 或查询时解析；中间态（`level`、`status`）取值少但会放大 stream 数，多数场景用 metadata 更稳。

## 标准工作流

1. **确定查询维度**：列出排障时一定会用来缩小范围的 3～6 个字段（服务、环境、集群、命名空间），只把它们设为 label。
2. **采集**：Kubernetes 用 Alloy DaemonSet 抓 stdout；虚拟机用 Promtail 或 Fluent Bit 读文件。
3. **处理**：解析 JSON/logfmt、统一时间戳、规范化 `level`、丢弃健康检查噪声、把 high cardinality 字段放进 metadata。
4. **写入**：`loki.write` 指向 Loki 或 Grafana Cloud，附带 `cluster` 等 external labels。
5. **查询**：stream selector + line filter + parser + metric aggregation；先窄时间窗，再逐步放宽。
6. **Alerting**：把 error rate、logs 缺失（`absent_over_time`）写成 ruler 规则。

## 关键命令与配置

### Alloy：Kubernetes 采集 + 解析 + 写入（带注释）

```hcl
discovery.kubernetes "pods" {
  role = "pod" // 发现 Pod 及其 __meta_* 元数据
}

loki.source.kubernetes "pods" {
  targets    = discovery.kubernetes.pods.targets
  forward_to = [loki.process.app.receiver]
}

loki.process "app" {
  forward_to = [loki.write.backend.receiver]

  stage.json { // 只解析需要的字段，避免无谓开销
    expressions = { level = "level", msg = "message", trace_id = "trace_id" }
  }

  stage.structured_metadata { // high cardinality 字段不建索引
    values = { trace_id = "" }
  }

  stage.labels { // 仅取值受控的字段升为 label
    values = { level = "" }
  }

  stage.drop { // 用足够具体的正则丢弃健康检查
    expression = ".*(/healthz|/readyz|healthcheck).*"
  }
}

loki.write "backend" {
  endpoint { url = "http://loki.monitoring.svc:3100/loki/api/v1/push" }
  external_labels = { cluster = "prod" } // 跨集群区分，不随日志正文变化
}
```

`level` 直接做 label 只有在取值固定（debug/info/warn/error）时成立；若日志里混有 `WARN`、`warning`，先在 pipeline 里规范化，否则查询会漏。Alloy 自带 UI（默认 `:12345`），组件健康状态和最近错误是排查"采集到了但没写进去"的第一站。

### Promtail：虚拟机文件采集（带注释）

```yaml
server: { http_listen_port: 9080 }
positions: { filename: /var/lib/promtail/positions.yaml } # 记录偏移，重启不重复
clients: [{ url: http://loki:3100/loki/api/v1/push }]
scrape_configs:
  - job_name: app
    static_configs:
      - targets: [localhost]
        labels: { job: app, __path__: /var/log/app/*.log }
    pipeline_stages:
      - json:
          expressions: { ts: ts, level: level, msg: message, trace_id: trace_id }
      - timestamp: { source: ts, format: RFC3339Nano } # 用日志内时间，避免延迟错位
      - structured_metadata: # 直接写 key；key 值省略时取同名 extracted 字段
          trace_id:
      - labels: { level: } # 仅当 level 取值有限
      - drop: { expression: ".*healthcheck.*" }
```

Promtail 已于 2026-03 EOL，新部署必须用 Alloy。structured metadata 需要 schema v13+ 且租户开启 `allow_structured_metadata`（按版本验证）。Fluent Bit 适合已有 Fluent 生态或边缘采集，其 `loki` output 用 `Labels` 放 low cardinality label、`Label_keys` 从 Kubernetes 元数据挑字段；字段名和开关随版本变化，**需按环境验证**。

### LogQL 速查（选择器 → 过滤 → 解析 → 格式化）

```logql
{app="nginx", env="prod"}                    # stream selector：至少一个非空匹配
{app="nginx"} |= "error" != "healthcheck"    # 行过滤放在 parser 前
{app="api"} | json | status >= 500 and method != "OPTIONS"
{app="api"} | logfmt | duration > 1s
{app="api"} | json | line_format "{{.method}} {{.path}} -> {{.status}}"

# metric query：error rate 按 service
sum by (service) (rate({env="prod"} | json | level="error" [5m]))
/
sum by (service) (rate({env="prod"}[5m]))

# unwrap：数值字段算分位数
quantile_over_time(0.95, {app="api"} | logfmt | unwrap duration_seconds(duration) [5m]) by (route)

absent_over_time({app="checkout"}[10m])      # logs 缺失 alerting
```

`unwrap` 前确认字段是数字；duration 字符串用 `unwrap duration_seconds(duration)` 转换（函数可用性按版本验证）。`unwrap` 会扫描并解析所有命中行，成本高于计数。

## 决策与取舍

### label 设计

| 字段 | 做 stream label？ | 理由与替代 |
| --- | --- | --- |
| `app` / `service` | 是 | 排障第一维度，取值受控 |
| `env` / `cluster` / `namespace` | 是 | 边界清晰，组合数有限 |
| `level` | 谨慎 | 会放大 stream 数；优先 structured metadata |
| `pod` / `instance` | 否 | 滚动更新导致高 churn；用 metadata 或 k8sattributes |
| `trace_id` / `request_id` | 否 | 每行唯一，必然爆炸；放 structured metadata |
| `path` / URL、`status` | 否 | high cardinality；用 `pattern`/`regexp` 或 `\| json` 查询时提取 |
| `version` | 视情况 | 灰度期取值少可做 label，长期膨胀则改 metadata |

### Collector 与 retention

| 方案 | 适用场景 | 代价 / 注意 |
| --- | --- | --- |
| Alloy | 新部署、K8s、统一 metrics/logs/traces 管线 | 配置语言需学习；组件化调试直观 |
| Promtail | 已有部署、纯文件采集 | 已 EOL，不要上新项目 |
| Fluent Bit | 边缘、已有 Fluent 生态、资源受限 | Loki 插件字段随版本变化 |
| 全局 retention | 大多数集群的默认 | 所有租户同一周期，冷数据也占空间 |
| 按租户/流 retention | 合规差异、核心服务留更久 | 依赖 runtime overrides 与 compactor，复杂度高 |

retention 由 compactor 执行：`limits_config.retention_period` 设默认值，per-tenant 用 runtime config 覆盖，compactor 需开启 `retention_enabled` 并配置 `delete_request_store`。对象存储生命周期规则只能兜底，不能替代 Loki 的索引清理；字段名按版本核对官方文档。

### 查询性能要点

- Stream selector 必须具体：`{app="api"}` 优于 `{namespace="prod"}`，绝不用 `{app=~".*"}`。
- 行过滤在 parser 前；parser 只解析需要的字段（`| json status="status"` 比全量 `| json` 便宜）。
- 缩小时间范围；大范围查询仍受 `max_query_series`、`max_entries_limit_per_query` 限制。
- High cardinality label 是慢查询和 OOM 的根源，查询写法补救不了，只能改 label 设计。

## 常见坑 / 反模式

| 症状 | 原因 | 修复 |
| --- | --- | --- |
| 查询为空，但 agent 显示已发送 | label 名/值与写入时不符，或租户头不一致 | 查 `/loki/api/v1/labels`、`/series`；核对 `X-Scope-OrgID` |
| 时间线错位、查不到刚写入的行 | 用了采集时间而非日志内时间；时钟漂移；未来时间戳被拒 | 配 `timestamp` stage；NTP；查 distributor 拒绝日志 |
| 写入 429 | 超过 ingestion rate limit 或 burst | 提高 limit、减少噪声 logs、加丢弃/sampling |
| 写入 400 | 单行超长、label 非法、乱序时间戳 | 截断长行；规范 label；检查乱序策略 |
| stream 数暴涨、ingester OOM | 把 `pod`/`request_id` 做了 label | 迁移到 structured metadata，重建 stream |
| 查询超时 | 时间窗过大、正则前缀 `.*`、无有效 selector | 缩窗、加行过滤、改成 metric query |
| 老日志突然消失 | retention 到期或 compactor 删除 | 查 compactor 日志与租户 override |

## 动手练习

本地用 Docker 起单机 Loki，推送结构化日志并完成查询闭环。

```bash
# 1. 启动单机 Loki（镜像版本按环境选择）
docker run -d --name loki -p 3100:3100 grafana/loki:3.5.0 \
  -config.file=/etc/loki/local-config.yaml

# 2. 推送 20 行 JSON：i 为 6 的倍数是 error，i=5/12 是 slow request
for i in $(seq 1 20); do
  lvl=info; dur=0.12
  [ $((i % 6)) -eq 0 ] && lvl=error
  case $i in 5|12) dur=1.8;; esac
  line=$(printf '{"level":"%s","msg":"req %s","duration":%s,"trace_id":"abc%03d"}' "$lvl" "$i" "$dur" "$i")
  curl -s -X POST localhost:3100/loki/api/v1/push -H 'Content-Type: application/json' \
    -d "{\"streams\":[{\"stream\":{\"app\":\"demo\",\"env\":\"dev\"},\"values\":[[\"$(date +%s%N)\",$(printf '%s' "$line" | jq -Rs .)]]}]}"
done
```

在 Grafana Explore（数据源 `http://localhost:3100`）或 `logcli` 中执行：

```logql
{app="demo"} | json | level="error"
{app="demo"} | json | duration > 1
sum by (level) (count_over_time({app="demo"} | json [1h]))
```

**验收标准**

1. `curl -s localhost:3100/ready` 返回 `ready`。
2. `{app="demo"}` 返回 20 行，时间戳与推送时间一致。
3. `| json | level="error"` 恰好返回 3 行；`| json | duration > 1` 恰好返回 2 行。
4. `count_over_time` aggregation 得到 `info=17`、`error=3`。
5. `GET /loki/api/v1/labels` 只出现 `app`、`env`，没有 `level`/`trace_id`（验证 high cardinality 字段没做成 label）。

## 自检清单

- [ ] 能画出 Loki 的写路径和读路径，并说明 compactor 在 retention 中的角色。
- [ ] 能解释"只索引 label"对查询写法与成本的影响。
- [ ] 每个新增 label 都能说出取值上限和查询用途。
- [ ] High cardinality 字段（trace_id、pod、user_id）已放入 structured metadata 或查询时解析。
- [ ] 至少有一条 logs alerting 使用 `rate`/`count_over_time`，一条使用 `absent_over_time`。
- [ ] 采集端配置了 log 内时间戳解析和噪声 logs 丢弃。
- [ ] 明确 retention 周期、执行组件和按租户差异。
- [ ] 能列出"查不到 logs"的至少 5 个排查方向。

## 对应 skill 与延伸阅读

- 源 skill：`~/.agents/skills/loki/SKILL.md`
- [Grafana Loki 文档](https://grafana.com/docs/loki/latest/)
- [LogQL 参考](https://grafana.com/docs/loki/latest/query/)
- [Labels 与 structured metadata](https://grafana.com/docs/loki/latest/get-started/labels/)
- [Retention 配置](https://grafana.com/docs/loki/latest/operations/storage/retention/)
- [Alloy `loki.source.kubernetes`](https://grafana.com/docs/alloy/latest/reference/components/loki/loki.source.kubernetes/)
- 相关文档：[Prometheus 与 PromQL](01-prometheus-promql.md)、[Grafana 看板](02-grafana-dashboards.md)、[OpenTelemetry 与 Tracing](04-opentelemetry-tracing.md)、[alerting](../05-sre-incident/02-alerting.md)
