# OpenTelemetry 与 Distributed Tracing

## 一句话定位

OpenTelemetry（OTel）是厂商中立的 telemetry 标准：应用用 SDK 产生 span，经 OTLP 送到 Collector/Alloy，再落入 Tempo 或 Jaeger。当你需要定位"一个请求在多个 service 间慢在哪、错在哪"时使用它。

## 学习目标

- 区分 metrics、logs、traces 各自回答的问题，知道何时不该用 tracing。
- 解释 trace/span/context 模型，以及 W3C `traceparent` 如何跨 service 传播。
- 配置 SDK、Collector/Alloy 与 OTLP endpoint，选择 auto 或 manual instrumentation。
- 在 head sampling 与 tail sampling 之间做出有依据的取舍。
- 排查"span 不出现"，并把 traces 与 logs、metrics 关联起来。

## 核心概念 / 心智模型

### 三种 signal 的分工

| Signal | 回答的问题 | 数据形态 | 成本驱动 | 查询语言 |
| --- | --- | --- | --- | --- |
| Metrics | 整体趋势、是否越界、是否该 alerting | time series，low cardinality | 序列数 × retention | PromQL（[01](01-prometheus-promql.md)） |
| Logs | 单次 event 的具体细节 | 文本行 + label | logs 量 × retention | LogQL（[03](03-loki.md)） |
| Traces | 单请求跨 service 的路径与耗时分布 | 结构化 span 树 | span 数 × sampling rate | TraceQL / Jaeger Query |

Metrics 说明"error rate 升高"，traces 说明"是 checkout 调 payment 的哪一跳变慢"，logs 说明"那一跳返回了什么错误"。三者通过 `trace_id`、exemplar 和时间窗关联，不能互相替代。

### Trace、Span 与 Context

```text
trace_id=4bf92f...（一次请求）
frontend 120ms → api 90ms → payment 80ms → db 40ms
                            └→ auth 10ms
```

- **Trace / Span**：同一 `trace_id`（16 字节）串联端到端请求；每个 span 含 `span_id`、`parent_span_id`、起止时间、`kind`（server/client/producer/consumer/internal）、name 与 attributes。
- **Resource / Attribute**：`service.name` 等 resource attributes 决定 backend aggregation；business attributes 必须 low cardinality，如 `http.response.status_code`；**不要把 user_id、原始 URL、SQL 全文塞进 attribute**。
- **Event / Status**：span 内带时间戳的 event（异常用 `exception` event）；status 只有 `Unset/Ok/Error`，只有真正失败才设 `Error`。
- **Link**：关联另一条 trace，典型用于 batch、消息消费把生产与消费串起来。

### Context 传播

跨进程靠 HTTP header 或 message attributes 传递 W3C Trace Context：

```text
traceparent: 00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01
             ^version ^trace_id(32 hex)              ^span_id(16)   ^flags(sampling)
```

同进程内用框架的 context 机制传递（Go `context.Context`、Python `contextvars`、Node async hooks），不要新起脱离 context 的 goroutine/线程；跨进程要确保 HTTP client、消息 producer/consumer 被 instrument，或 manual `inject`/`extract`。Baggage 会随每个请求扩散，需控制大小与敏感性。

### SDK、Collector 与 OTLP

- **SDK**：进程内创建 span、head sampling、批量导出；auto-instrumentation 本质是给框架装 SDK 插件。
- **OTLP**：gRPC 默认 `4317`，HTTP/protobuf 默认 `4318`，路径 `/v1/traces`、`/v1/metrics`、`/v1/logs`。
- **Collector / Alloy**：独立进程，负责接收、batching、resource detection、sampling、redaction、重试与导出；换 backend 不改应用。
- **Backend**：Tempo（object storage、TraceQL、Grafana 原生）或 Jaeger（自带 UI、依赖 Elasticsearch/Cassandra）。

## 标准工作流

1. **定义 resource attributes**：统一 `service.name`、`service.namespace`、`deployment.environment`。
2. **选择 instrumentation**：auto-instrumentation 拿到 HTTP/DB/框架 span，再对关键业务路径补 manual span。
3. **指向 collector**：应用设 `OTEL_EXPORTER_OTLP_ENDPOINT`；collector 做 batching、memory limit、resource detection。
4. **决定 sampling**：开发全采；生产按流量与预算选择 head 比例或 tail 策略。
5. **导出并验证**：Collector 用 OTLP 写 Tempo/Jaeger；用 TraceQL 查 service、检查 span 完整性，logs 注入 `trace_id` 互相跳转。

## 关键命令与配置

### Alloy：OTLP 接收 + tail sampling + 导出（带注释）

```hcl
otelcol.receiver.otlp "default" {
  grpc { endpoint = "0.0.0.0:4317" } // 应用首选 gRPC
  http { endpoint = "0.0.0.0:4318" } // HTTP/protobuf 备用
  output { traces = [otelcol.processor.tail_sampling.default.input] }
}

otelcol.processor.tail_sampling "default" {
  decision_wait = "10s"    // 等齐一条 trace 的 span 再决策
  policy {                 // error trace 全留，排障价值最高
    name = "keep-errors"
    type = "status_code"
    status_code { status_codes = ["ERROR"] }
  }
  policy {
    name = "keep-slow"
    type = "latency"
    latency { threshold_ms = 500 }
  }
  policy {
    name = "sample-rest"
    type = "probabilistic"
    probabilistic { sampling_percentage = 10 }
  }
  output { traces = [otelcol.exporter.otlphttp.backend.input] }
}

otelcol.exporter.otlphttp "backend" {
  client { endpoint = sys.env("OTEL_BACKEND_ENDPOINT") } // 如 http://tempo:4318
}
```

生产环境在 receiver 后加 `otelcol.processor.memory_limiter`（`limit_mib=512`、`spike_limit_mib=128`），并用 `num_traces` 限制缓存上限，超过阈值拒绝而不是 OOM。Tail sampling 要求**同一 trace 的所有 span 到达同一 collector 实例**：多副本用按 `traceID` 哈希的 load-balancing exporter，否则 trace 会被切成残片。

### 上游 OTel Collector：等价 pipeline（带注释）

```yaml
receivers:
  otlp:
    protocols: { grpc: { endpoint: 0.0.0.0:4317 }, http: { endpoint: 0.0.0.0:4318 } }
processors:
  memory_limiter: { check_interval: 5s, limit_mib: 512, spike_limit_mib: 128 }
  tail_sampling:
    decision_wait: 10s
    num_traces: 100000
    policies:
      - { name: keep-errors, type: status_code, status_code: { status_codes: [ERROR] } }
      - { name: keep-slow, type: latency, latency: { threshold_ms: 500 } }
      - { name: sample-rest, type: probabilistic, probabilistic: { sampling_percentage: 10 } }
  batch: { send_batch_size: 1000, timeout: 10s }
exporters:
  otlphttp/backend: { endpoint: ${env:OTEL_BACKEND_ENDPOINT} }
service:
  pipelines:
    traces: { receivers: [otlp], processors: [memory_limiter, tail_sampling, batch], exporters: [otlphttp/backend] }
```

`memory_limiter` 必须在 pipeline 第一位，`batch` 放最后；顺序错了会在高流量下 OOM 或放大内存峰值。

### 应用侧：环境变量与 Kubernetes auto-injection

```bash
export OTEL_SERVICE_NAME=checkout
export OTEL_RESOURCE_ATTRIBUTES="service.namespace=shop,deployment.environment=prod"
export OTEL_EXPORTER_OTLP_ENDPOINT=http://alloy.observability:4317
export OTEL_EXPORTER_OTLP_PROTOCOL=grpc
export OTEL_TRACES_SAMPLER=parentbased_traceidratio # 保证各 service 决策一致
export OTEL_TRACES_SAMPLER_ARG=0.1
```

```yaml
apiVersion: opentelemetry.io/v1alpha1 # 按 Operator 安装的 CRD 版本核对
kind: Instrumentation
metadata: { name: default }
spec:
  exporter: { endpoint: http://otelcol:4317 }
  propagators: [tracecontext, baggage]
  java:   { image: ghcr.io/grafana/grafana-opentelemetry-java:latest } # 镜像以官方发布为准
  nodejs: {}
  python: {}
# Pod 模板加注解 instrumentation.opentelemetry.io/inject-java: "true"；kubectl describe pod 验证注入
```

## 决策与取舍

### Sampling 策略

| 策略 | 决策位置/时机 | 典型配置 | 优点 | 代价 |
| --- | --- | --- | --- | --- |
| Head 固定比例 | SDK/Collector，请求开始 | `parentbased_traceidratio` + `0.1` | 便宜、无缓冲、下游一致 | 罕见 error 可能被丢 |
| Tail：error 全留 | Collector，看完整 trace | `status_code=ERROR` | 排障命中率高 | 需缓冲与同实例路由 |
| Tail：slow request 全留 | Collector | `latency > 500ms` | 直接 service 延迟 SLO | 阈值附近抖动 |
| Tail：其余比例 | Collector | `probabilistic 10%` | 看整体分布 | 配置复杂、内存开销 |

生产常见组合：**error + slow request 全留，其余 5%～10%**；开发全采（`always_on`），压测环境低比例且关闭 tail 以省资源。Head sampling 的 `parentbased` 前缀保证前端一旦决定 sampling，下游沿用同一决定。

### Auto vs Manual Instrumentation、Tempo vs Jaeger

| 选择 | 适用 | 代价 |
| --- | --- | --- |
| Auto-instrumentation（agent/Operator/Beyla eBPF） | 快速覆盖 HTTP/gRPC/DB/框架 | span name 与 attributes 不可控，业务语义弱 |
| Manual span | 关键业务路径、跨异步边界 | 开发成本，质量依赖规范 |
| Hybrid（推荐） | auto 打底 + 关键路径 manual | 需要团队约定 name 与 attributes |
| Tempo / Jaeger | object storage + TraceQL，或独立 UI + ES/Cassandra | Tempo 需运维 compactor/querier；Jaeger 无 TraceQL |

**关联三种 signal**：

- **trace ↔ logs**：logs 输出 `trace_id`/`span_id`（放 Loki structured metadata），Grafana 配 derived field 双向跳转。
- **metrics → trace**：histogram 配 exemplar 携带 `trace_id`；Tempo metrics-generator 生成 span metrics 与 service graph，可用 PromQL 查询（[01](01-prometheus-promql.md)）。
- **trace → metrics**：从 slow span 找对应 service 的 RED metrics，再到[看板](02-grafana-dashboards.md)确认是否全局现象。

## 常见坑 / 反模式

| 症状 | 原因 | 修复 |
| --- | --- | --- |
| OTLP 返回 401 / 404 | 凭据或 token scope 错；endpoint 少了 `/otlp` | 核对 Basic auth；云端用 `https://otlp-gateway-<region>.grafana.net/otlp` |
| 完全看不到 span | 协议不匹配（gRPC vs http/protobuf）、防火墙、endpoint 写错 | 统一 `OTEL_EXPORTER_OTLP_PROTOCOL`；本地先用 debug exporter |
| 只有部分 service 有 span | context 没传播，异步/消息边界 trace 断链 | 检查 client instrument、manual inject/extract |
| trace 残缺、只有前半段 | tail sampling 多副本把同一 trace 分到不同实例 | 按 traceID 负载均衡或单实例决策 |
| 退出时丢最后一批 span | 没调用 SDK `Shutdown`/`ForceFlush` | 注册优雅退出，flush 后再退出 |
| Python/Node 打包或多 worker 后无 span | fork 后 provider 失效；bundler 破坏 require hook | post-fork 重新初始化；外部化 OTel 包 |
| backend 按 service 查不到 | 缺 `service.name` 或值不统一 | 统一 `OTEL_SERVICE_NAME`/resource attributes |

验证顺序：应用 logs → collector metrics（`otelcol_receiver_accepted_spans`、`otelcol_exporter_sent_spans`，名称按版本核对）→ backend 查询。先确认"收到"，再确认"导出"，最后才怀疑 backend。

## 动手练习

用 Docker 起 Tempo + Collector（把上文 YAML 存为 `otelcol.yaml`），验证 sampling 策略对 error trace 的保留效果。

```bash
# 1. Tempo（本地存储，仅练习）
docker run -d --name tempo -p 3200:3200 -p 4317:4317 -p 4318:4318 \
  -v $PWD/tempo.yaml:/etc/tempo.yaml grafana/tempo:2.7.2 -config.file=/etc/tempo.yaml

# 2. Collector：用 --link 访问 tempo，error 全留、其余 10%
docker run -d --name otelcol -p 14317:4317 --link tempo \
  -e OTEL_BACKEND_ENDPOINT=http://tempo:4318 -v $PWD/otelcol.yaml:/etc/otelcol.yaml \
  otel/opentelemetry-collector-contrib:latest --config=/etc/otelcol.yaml

# 3. 生成正常与 error 流量（参数按 telemetrygen 版本验证）
TG=ghcr.io/open-telemetry/opentelemetry-collector-contrib/telemetrygen:latest
docker run --rm --network host $TG traces --otlp-endpoint localhost:14317 --otlp-insecure --traces 10
docker run --rm --network host $TG traces --otlp-endpoint localhost:14317 --otlp-insecure --traces 3 --status-code Error
```

`tempo.yaml` 最小配置：

```yaml
server: { http_listen_port: 3200 }
distributor:
  receivers:
    otlp:
      protocols: { grpc: { endpoint: 0.0.0.0:4317 }, http: { endpoint: 0.0.0.0:4318 } }
storage:
  trace: { backend: local, local: { path: /tmp/tempo/blocks }, wal: { path: /tmp/tempo/wal } }
```

**验收标准**

1. `curl -s localhost:3200/ready` 返回 `ready`。
2. Collector metrics 显示 `otelcol_receiver_accepted_spans > 0`，导出无持续失败。
3. Tempo `/api/search`（或 Grafana Explore → Tempo）能查到 trace，span 层级完整。
4. 把 tail 策略改成"只保留 error"后重放：正常 trace 不再入库，error trace 仍可查；用 TraceQL `{ status = error }` 能筛出它，并按 `trace_id` 在 Loki 找到对应 logs（需 logs 注入 trace_id）。

## 自检清单

- [ ] 能说清三种 signal 的分工，并举出一个"不该用 tracing"的场景。
- [ ] 所有 service 都设置了统一 `service.name`、`service.namespace`、`deployment.environment`。
- [ ] 明确 OTLP 协议、端口和 endpoint 路径，应用与 collector 一致；auto-instrumentation 覆盖框架，关键路径有 manual span 与 error 记录。
- [ ] 能解释 `traceparent` 字段，异步/消息边界有传播方案。
- [ ] Sampling 策略写得出理由：保留什么、丢弃什么、内存与路由代价。
- [ ] 优雅退出包含 SDK flush，避免丢尾批。
- [ ] logs 注入 `trace_id`，Grafana 中可从 trace 跳 logs、从 metrics 跳 exemplar。

## 对应 skill 与延伸阅读

- 源 skill：`~/.agents/skills/opentelemetry/SKILL.md`、`~/.agents/skills/opentelemetry/references/collector-config.md`、`~/.agents/skills/opentelemetry/references/instrumentation.md`、`~/.agents/skills/distributed-tracing/SKILL.md`
- [OpenTelemetry 文档](https://opentelemetry.io/docs/)、[OTLP 规范](https://opentelemetry.io/docs/specs/otlp/)、[W3C Trace Context](https://www.w3.org/TR/trace-context/)
- [Grafana Alloy OTel 组件](https://grafana.com/docs/alloy/latest/reference/components/otelcol/)、[Tempo](https://grafana.com/docs/tempo/latest/)、[TraceQL](https://grafana.com/docs/tempo/latest/traceql/)、[OTel Operator](https://opentelemetry.io/docs/kubernetes/operator/)
- 相关文档：[Prometheus 与 PromQL](01-prometheus-promql.md)、[Grafana 看板](02-grafana-dashboards.md)、[Loki](03-loki.md)、[alerting](../05-sre-incident/02-alerting.md)
