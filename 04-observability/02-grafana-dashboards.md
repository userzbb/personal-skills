# Grafana Dashboard：把 query 变成 on-call 可用的视图

## 一句话定位

当 metrics 已经能查，但团队仍然无法在 5 秒内判断"是否故障、影响哪个服务、从什么时候开始"时，用 Grafana dashboard 把 query、threshold、annotation 和 drill-down link 组织成一屏。它负责展示与定位，不负责决定 alerting 策略。

## 学习目标

- 解释 dashboard JSON 的 root / panel / target / fieldConfig 结构，手写一个可推送的最小 dashboard。
- 用 `gridPos` 做 24 列布局，用 variable 让同一份 dashboard 适配多个 cluster/service。
- 用 transformation 把 query 结果变成 table、error % 和 Top N。
- 用 provisioning file、HTTP API 或 Terraform 交付 dashboard，并理解 `uid`/`version`/`overwrite`。
- 按 on-call 需求设计信息层级、annotation、link 和颜色语义。

## 核心概念 / 心智模型

### dashboard 是 JSON document

Grafana UI 只是编辑器，保存的是 JSON：`uid` 是稳定标识（link、API、Git 都用它），`version` 每次保存递增，`id` 是内部数字、新建时为 `null`。把 JSON 放进 Git、由 CI 校验并推送，就叫 dashboard as code；只在 UI 里改，下一次 provisioning 或覆盖就会丢失。

```text
dashboard { uid, title, schemaVersion, time, refresh, templating, panels[], annotations, links }
panel     { id, type, title, gridPos, datasource, targets[], fieldConfig, options, transformations, links }
target    { refId, expr, legendFormat, instant }
```

`targets` 是 query 列表，`refId`（A/B/C）在 panel 内唯一；`fieldConfig.defaults` 管 unit/threshold，`options` 管 legend/tooltip/reduce；`transformations` 在 query 之后按数组顺序执行。

### gridPos：24 列网格

`gridPos: {x, y, w, h}`，`x` 取 0–23，`w` 取 1–24，`h` 一格约 30px。常用宽度：整行 24、半行 12、三分之一 8、四分之一 6。`y` 是起始行，panel 不能重叠；不要依赖自动排版，显式写 `y` 才能稳定复现。

### panel 类型

Panel 选择：趋势用 timeseries，单值判断用 stat，容量用 gauge，当前状态/多列用 table，分布用 heatmap，用 logs/traces 做 drill-down。table 配 `instant: true`；logs/traces 用 `${__from}`/`${__to}` 带时间范围。

### variable 与 transformation

variable 让 dashboard 复用：`label_values(up, job)` 取下拉值，chained variable 用 `label_values(kube_pod_info{namespace="$namespace"}, pod)`。`multi: true` + `includeAll: true` 时，Grafana 把 `$job` 展开成正则 OR，query 里必须写 `job=~"$job"`，不能用 `=`。data source 也用 variable（`${datasource}`），迁移 Prometheus 时不用改每个 panel。

transformation 在 query 结果上做二次计算，顺序很重要。下面是 panel 里的 `transformations` 字段片段：

```json
"transformations": [
  {"id": "merge", "options": {}},
  {"id": "organize", "options": {"excludeByName": {"Time": true}, "renameByName": {"Value #A": "errors", "Value #B": "total"}}},
  {"id": "calculateField", "options": {"alias": "Error %", "mode": "binary", "binary": {"left": "errors", "right": "total", "operator": "/"}}}
]
```

把这段数组放进 panel 对象的 `transformations` 字段。table 常用 `merge` + `organize`；`calculateField` 的 `binary` 按字段名取左右值，所以先用 `organize` 把 `Value #A`/`Value #B` 改成 `errors`/`total`；`filterByValue` 可只保留 error % > 1% 的行，`sortBy`/`limit` 做 Top N。

### unit、threshold、annotation、link

| 元素 | 关键点 |
| --- | --- |
| `unit` | `reqps`、`percentunit`（0–1）、`percent`（0–100）、`ms`、`s`、`bytes`、`short`；选错会让坐标轴差 100 倍 |
| `thresholds` | 第一步必须是 `value: null`；`mode: absolute` 用绝对值，`percentage` 相对 min/max |
| `annotations` | deploy、feature flag、target 变化；每个 annotation 都会额外跑 query，保持轻量 |
| `links` | `${__field.labels.service}`、`${__value.raw}`、`${__from}`/`${__to}`；跳转 logs/traces 时带上时间范围 |

threshold 的颜色只用于**可行动**的状态：绿=正常，黄=接近 SLO，红=已违反或需要立即处理。series 本身不要用彩虹色，否则同一 metric 在不同 dashboard 上含义不一致。

### on-call dashboard 的信息层级

- 第一行回答"现在是否故障"：SLO/availability、error budget 剩余、burn rate、active alert。
- 第二行按 RED（Rate、Errors、Duration）展示服务入口；资源用 USE（Utilization、Saturation、Errors）。
- 默认时间范围：故障排查 `now-1h`，趋势 `now-6h`；refresh 30s–1m，不要 5s。用 row 折叠细节，首屏不超过约 12 个 panel。
- 每个异常 panel 都要有 drill-down link：runbook、Loki log query、Tempo trace search，并带上 service 和时间范围；deploy/feature flag 用 annotation 叠加，才能回答"是不是这次 deploy 引起的"。

## 标准工作流

1. **定义观众与问题**：on-call 看"是否故障/下一步点哪"，容量评审看趋势；两者不要塞进同一屏。
2. **选 metric**：优先用已有 recording rule，确认 cardinality 和 query 成本；没有合适 metric 先回到 [Prometheus](01-prometheus-promql.md)。
3. **画布局**：先写 row 和 panel 清单，再决定 `gridPos`；首屏只放判断性信息。
4. **搭 JSON 骨架**：定 `uid`、`time`、`refresh`、data source variable、job/service variable。
5. **填 panel 并交付**：query、legend、unit、threshold、description、transformation、link；`jq empty` 校验 JSON，provisioning 或 API 推送，`GET /api/dashboards/uid/<uid>` 回读，最后和 on-call 走一遍"看到异常后点哪里"。

**决策点**：provisioning 适合"文件是唯一 source of truth"；API 适合多环境/多租户动态推送；Terraform 适合已有 IaC 的团队。三者不要混用同一份 dashboard，否则会出现"UI 改了、文件又覆盖"的漂移。

## 关键命令与配置

### dashboard JSON fragment（可推送）

```json
{
  "uid": "lab-api", "id": null,
  "title": "Lab Overview",
  "schemaVersion": 40,
  "time": {"from": "now-1h", "to": "now"}, "refresh": "30s",
  "templating": {"list": [
    {"name": "job", "label": "Job", "type": "query",
     "datasource": {"type": "prometheus", "uid": "prometheus"}, "query": {"query": "label_values(up, job)", "refId": "A"},
     "refresh": 1, "includeAll": true, "multi": true, "allValue": ".*", "current": {"selected": true, "text": ["All"], "value": ["$__all"]}}
  ]},
  "panels": [
    {"id": 1, "type": "stat", "title": "All targets up",
     "gridPos": {"x": 0, "y": 0, "w": 6, "h": 4}, "datasource": {"type": "prometheus", "uid": "prometheus"},
     "targets": [{"refId": "A", "expr": "min(up{job=~\"$job\"})", "instant": true}],
     "options": {"reduceOptions": {"calcs": ["lastNotNull"]}, "colorMode": "background"}, "fieldConfig": {"defaults": {"unit": "short", "thresholds": {"mode": "absolute", "steps": [
       {"value": null, "color": "red"}, {"value": 1, "color": "green"}]}}}},
    {"id": 2, "type": "timeseries", "title": "Prometheus request rate",
     "gridPos": {"x": 6, "y": 0, "w": 18, "h": 8}, "datasource": {"type": "prometheus", "uid": "prometheus"},
     "targets": [{"refId": "A", "expr": "sum by (job) (rate(prometheus_http_requests_total{job=~\"$job\"}[$__rate_interval]))", "legendFormat": "{{job}}"}],
     "fieldConfig": {"defaults": {"unit": "reqps"}}, "options": {"legend": {"displayMode": "table", "placement": "bottom", "calcs": ["lastNotNull"]}}}
  ],
  "annotations": {"list": [
    {"name": "Target changes", "enable": true, "datasource": {"type": "prometheus", "uid": "prometheus"}, "expr": "changes(up{job=~\"$job\"}[5m]) > 0", "step": "60s", "iconColor": "blue", "titleFormat": "{{job}} changed"}
  ]},
  "links": [{"title": "Prometheus targets", "url": "http://localhost:9090/targets", "targetBlank": true, "type": "link"}]
}
```

| 字段 | 说明 |
| --- | --- |
| `uid` | 稳定标识；link 和 API 都用它，不要复用 |
| `schemaVersion` | Grafana 11.3 用 40；11.6+/12 用 41；旧版本会被自动迁移 |
| `templating.list` | variable 定义；`refresh: 1` 加载时取一次，`2` 时间变化时再取 |
| `targets` | `refId` 唯一，`expr` 是 PromQL，`legendFormat` 用 `{{label}}` |
| `fieldConfig.defaults` | unit 与 threshold；`percentunit` 是 0–1，不是 0–100 |

`min(up{...})` 在任一 target down 时变成 0，适合做"全部 target 是否健康"的 stat；如果想看每个 target，用 `sum by (job, instance) (up)` 并改用 table。

### data source 与 dashboard provisioning

```yaml
# grafana/provisioning/datasources/prometheus.yml
apiVersion: 1
datasources:
  - name: Prometheus
    uid: prometheus
    type: prometheus
    url: http://prometheus:9090
    isDefault: true
    jsonData:
      timeInterval: 15s   # 与 scrape_interval 对齐，决定 $__rate_interval 的下限
      httpMethod: POST
```

```yaml
# grafana/provisioning/dashboards/dashboards.yml
apiVersion: 1
providers:
  - name: lab
    folder: Lab
    type: file
    disableDeletion: false
    updateIntervalSeconds: 10
    allowUiUpdates: false   # Git 是唯一 source of truth
    options:
      path: /var/lib/grafana/dashboards
```

provisioning 的 dashboard 由 provider 管理：`allowUiUpdates: false` 时 UI 不能保存，文件变更会在 `updateIntervalSeconds` 内重新加载；`disableDeletion: false` 允许在 UI 删除，但文件还在，重启后会重新出现。`uid` 必须和 JSON 里一致，否则 API/link 找不到。

### 通过 HTTP API 推送

```bash
jq empty lab-api.json
jq -n --slurpfile d lab-api.json '{dashboard: $d[0], folderUid: "", overwrite: true, message: "ci: lab-api"}' > payload.json
curl -s -u admin:admin -X POST -H 'Content-Type: application/json' http://localhost:3000/api/dashboards/db -d @payload.json | jq '{status, uid, url, version}'
curl -s -u admin:admin http://localhost:3000/api/dashboards/uid/lab-api | jq '{title: .dashboard.title, panels: (.dashboard.panels | length)}'
```

生产环境用 service account token（`Authorization: Bearer $TOKEN`，scope `dashboards:write`），不要用 admin 密码。`overwrite: true` 会忽略 `version` 冲突；需要乐观锁时把 GET 到的 `version` 放进 payload，并设 `overwrite: false`。新建时 `id` 为 `null`，更新时保留 `uid` 即可。

## 决策与取舍

| 交付方式 | 适用场景 | 代价 |
| --- | --- | --- |
| provisioning file + Git | 自建 Grafana、文件即真相 | UI 不可编辑；生效依赖扫描周期 |
| HTTP API + CI | 多环境、Grafana Cloud、按服务动态推送 | 需要 token 和权限；要处理 `version`/`overwrite` |
| Terraform | 已有 IaC、多团队统一管理 | state 管理；JSON 变更仍要 review |
| 只在 UI 编辑 | 临时探索、个人草稿 | 不可审计、不可回滚、容易漂移 |

## 常见坑 / 反模式

| 症状 | 原因 | 修复 |
| --- | --- | --- |
| 改完 UI 后第二天恢复原样 | dashboard 由 provisioning 管理，文件覆盖了 UI 修改 | 改 JSON 并提交，UI 只做预览 |
| 迁移 Prometheus 后所有 panel 空 | data source 名称/uid 硬编码 | 用 `${datasource}` variable 或固定 uid |
| 选中多个 service 后无数据 | query 用了 `job="$job"`，多值应展开为正则 | 改成 `job=~"$job"`，并设 `allValue` |
| 短窗口下 rate 出现锯齿/空值 | 固定 `[5m]` 与 scrape interval 不匹配 | 用 `$__rate_interval`，并设 data source `timeInterval` |
| 坐标轴差 100 倍 | `percentunit` 与 `percent` 混用 | 0–1 用 `percentunit`，0–100 用 `percent` |
| 打开 dashboard 后 Prometheus 变慢 | 首屏几十个 panel、全部 30s 刷新 | 减少 panel、用 recording rule、延长 refresh |
| dashboard 上的 alert 不生效 | 面板级 legacy alert 在 Grafana 11 已移除 | 用 Prometheus alerting rule 或 Grafana unified alerting，见 [alerting](../05-sre-incident/02-alerting.md) |

## 动手练习

复用 [Prometheus 练习](01-prometheus-promql.md) 的 Compose，增加 Grafana。目录：

```text
lab/
├── docker-compose.yml
├── prometheus.yml
├── rules/lab.yml
└── grafana/
    ├── provisioning/datasources/prometheus.yml
    ├── provisioning/dashboards/dashboards.yml
    └── dashboards/lab-api.json
```

在 Compose 中追加：

```yaml
  grafana:
    image: grafana/grafana:11.3.0
    environment: {GF_SECURITY_ADMIN_PASSWORD: admin}
    ports: ["3000:3000"]
    volumes:
      - ./grafana/provisioning:/etc/grafana/provisioning:ro
      - ./grafana/dashboards:/var/lib/grafana/dashboards:ro
```

把上文的 JSON 保存为 `grafana/dashboards/lab-api.json`，两个 provisioning YAML 按上文保存。步骤：

1. `docker compose up -d`，等 10–20 秒，打开 `http://localhost:3000`（admin/admin），确认 folder `Lab` 下出现 `Lab Overview`，数据源 Prometheus 是 default。
2. 展开 `Job` variable，确认能看到 `prometheus`/`node`；切换后 panel 跟随变化。
3. 修改 JSON 的 `title`，等 10 秒，刷新页面确认 provisioning 自动重载；尝试在 UI 保存，确认被禁用或不会持久化。
4. 用 API 推一个 copy（避免覆盖 provisioned dashboard）：
   ```bash
   jq '.uid="lab-api-copy" | .title="Lab Overview (API)"' grafana/dashboards/lab-api.json > /tmp/api.json
   jq -n --slurpfile d /tmp/api.json '{dashboard:$d[0],folderUid:"",overwrite:true,message:"lab"}' > /tmp/payload.json
   curl -s -u admin:admin -X POST -H 'Content-Type: application/json' http://localhost:3000/api/dashboards/db -d @/tmp/payload.json | jq '{status,uid,version}'
   curl -s -u admin:admin http://localhost:3000/api/dashboards/uid/lab-api-copy | jq '{title:.dashboard.title,panels:(.dashboard.panels|length)}'
   ```
5. `docker compose stop node-exporter`，等 1–2 分钟，确认 `All targets up` 变红、`Target changes` annotation 出现；再启动 node-exporter，确认恢复。

验收标准：

- [ ] `GET /api/dashboards/uid/lab-api` 返回 `title=Lab Overview`、至少 2 个 panel；`lab-api-copy` 返回 `version=1` 且标题已更新。
- [ ] `Job` variable 至少有两个值，切换后 panel query 随之变化。
- [ ] 修改 provisioning 文件后 10 秒内生效；UI 保存不会覆盖文件。
- [ ] 停掉 node-exporter 后 stat 变红并出现 annotation；能解释 `min(up)` 与 threshold 的对应关系。

## 自检清单

- [ ] 能解释 `uid`、`version`、`overwrite` 在 API 推送中的关系。
- [ ] 能写出 `label_values` 的 chained variable，并正确使用 `=~"$var"`。
- [ ] 能用 transformation 生成 error %，并说明 `merge`/`organize`/`calculateField` 的顺序。
- [ ] 知道 Grafana 11 已移除 legacy dashboard alert，alert 应放在 Prometheus 或 unified alerting。

## 对应 skill 与延伸阅读

- 源 skills：`~/.agents/skills/grafana-dashboards/`、`~/.agents/skills/dashboarding/`
- [Dashboard JSON model](https://grafana.com/docs/grafana/latest/dashboards/build-dashboards/view-dashboard-json-model/)
- [HTTP API — dashboards](https://grafana.com/docs/grafana/latest/developers/http_api/dashboard/)
- [Variables](https://grafana.com/docs/grafana/latest/dashboards/variables/) / [Transformations](https://grafana.com/docs/grafana/latest/panels-visualizations/query-transform-data/transform-data/) / [Provisioning](https://grafana.com/docs/grafana/latest/administration/provisioning/)
- 下一步：[Prometheus 与 PromQL](01-prometheus-promql.md)、[Loki](03-loki.md)、[Tracing](04-opentelemetry-tracing.md)、[alerting](../05-sre-incident/02-alerting.md)
