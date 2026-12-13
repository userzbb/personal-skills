# Spec Kit 与 Agent 开发流程

## 一句话定位

Spec Kit 是 GitHub 官方的 spec-driven development 工具包，用 `constitution → spec → plan → tasks → implement → converge` 把 agent 开发变成可评审、可收敛的软件工程流程。它是**开发流程工具**，不是 agent runtime。

## 学习目标

- 理解 Spec Kit 在 agent 开发中的位置：它负责“把 agent 开发好”，不负责“让 agent 跑起来”。
- 能用 `specify` CLI 初始化 agent-neutral 项目，并切换 omp、Claude Code、Codex 等 integration。
- 能为一个 QuantOps agent 写出 constitution、spec、plan、tasks。
- 能组织混合 agent 团队：共享 artifact，各自本地运行，提交前切回基线。
- 能识别 Spec Kit 不提供的能力：runtime、工具权限、审批、调度、可观测性、评测。

## 核心概念 / 心智模型

### 三层模型

| 层 | 作用 | 典型工具 |
| --- | --- | --- |
| 开发流程层 | 需求、设计、任务、实现、收敛 | Spec Kit |
| Agent runtime | 执行循环、工具调用、状态、上下文 | Claude Agent SDK、LangGraph、OpenAI Agents SDK、PydanticAI |
| 运维平台 | 被操作的系统 | K8s、ArgoCD、Prometheus、Grafana、交易/行情/OMS/对账 API |

Spec Kit 只覆盖第一层。把三层混在一起，是 agent 项目失控的常见起点。

### Artifact 模型

| Artifact | 回答的问题 | 谁维护 |
| --- | --- | --- |
| `constitution` | 项目必须遵守的原则 | 团队，PR 评审 |
| `spec.md` | 做什么、为什么、验收标准 | Spec Owner |
| `plan.md` | 用什么技术、什么架构、什么接口 | Plan Owner |
| `checklists/` | 需求是否完整、清晰、一致 | Reviewer |
| `tasks.md` | 按依赖拆成可执行任务 | Integrator |
| 代码与测试 | 实现是否满足 spec | 实现者 |

### Agent-agnostic

Spec Kit 的 spec、plan、tasks 是 Markdown 和代码，不绑定 coding agent。omp、Claude Code、Codex、Copilot 都可以读写同一套 artifact。Integration 只决定“命令怎么生成、怎么调用”。

## 标准工作流

### 1. 安装

要求 Python 3.11+、`uv`，以及一个支持的 coding agent。

```bash
uv tool install specify-cli
specify init quantops-agent --integration none   # 混合团队基线
# 或：specify init quantops-agent --integration omp
cd quantops-agent
```

### 2. 建立 constitution

每个项目只做一次。把安全边界写死，而不是留给模型临场判断。

```text
/speckit.constitution
QuantOps agent 默认只读；写操作必须人工审批；
LLM 不允许直接下单；所有工具调用必须审计；
交易时段和 rollover 窗口冻结高风险变更；
工具最小权限；先评测后上线。
```

### 3. 写 spec

只写“做什么”和“为什么”，不要先写技术栈。

```text
/speckit.specify
构建一个量化交易系统告警调查 agent：
接收 Prometheus 告警，查询行情延迟、FIX session、Kafka lag、
最近部署和对账状态，输出根因假设、证据链和处置建议。
默认只读，不直接下单。
```

### 4. 澄清、计划、检查

```text
/speckit.clarify
/speckit.plan
/speckit.checklist
/speckit.tasks
/speckit.analyze
```

`plan.md` 才写技术栈：Python + Claude Agent SDK/LangGraph；MCP 接 K8s、Prometheus、Grafana、ArgoCD；状态用 Postgres/SQLite；长流程用 Temporal；可观测性用 OpenTelemetry + Langfuse；部署用 K8s + ArgoCD + Helm。

### 5. 实现与收敛

```text
/speckit.implement
/speckit.converge
```

`converge` 发现 gap 会追加 task，再 `implement`，直到报告 `Converged`。

### 6. Bug 与想法评估

```bash
specify extension add bug
specify extension add assess
```

然后按 integration 的调用形式运行 `/speckit.bug.*` 或 `/speckit.assess.*`。`bug` 适合事故/缺陷，`assess` 适合判断自动化想法是否值得做。

## 关键命令与配置

### 常用 CLI

```bash
# 查看/切换 integration
specify integration install omp
specify integration use omp
specify integration switch none
specify integration status
```

### 支持的 agent key

常见 key：`omp`、`claude`、`codex`、`copilot`、`gemini`、`cursor-agent`、`opencode`、`cline`、`amp`、`goose`、`droid`、`zed`。完整列表以当前 `specify init` 提示和官方 Integrations 页面为准。

### omp 的特殊点

- 命令安装在 `.omp/commands/`，聊天里用点号调用：`/speckit.specify`、`/speckit.bug.assess`。
- workflow step 用 `omp --print <prompt>` 执行。
- 支持 `profile`、`thinking`、`tools` 等 `integration_options`。
- **`tools` 不是排他 allowlist，也不是安全边界**。写 `tools: read` 不代表只读；omp 仍可能启用自定义/扩展工具。

QuantOps 的只读、禁下单、审批必须由 omp 权限配置、沙箱、policy engine 和工具层鉴权强制执行，不能依赖 Spec Kit 参数。

### 目录布局

| 路径 | 是否提交 | 说明 |
| --- | --- | --- |
| `.specify/` | 是 | constitution、模板、扩展、preset、workflow |
| `specs/<feature>/` | 是 | spec.md、plan.md、tasks.md、checklists/ |
| `.omp/commands/`、`.claude/`、`.codex/` 等 | 否 | 各 agent 本地生成 |

`.specify/feature.json` 记录当前 feature，不依赖 Git 分支。多人切不同 feature 时，用环境变量覆盖：

```bash
export SPECIFY_FEATURE_DIRECTORY=specs/001-quantops-alerting
```

## 混合 Agent 团队

### 基线

仓库用 `--integration none` 初始化，只提交 agent-neutral artifact。每个开发者本地切换自己的 agent。

```bash
# Alice
specify integration install omp
specify integration use omp

# Bob
specify integration install claude
specify integration use claude
```

提交前：

```bash
specify integration switch none
specify integration status
```

### 分工

| 角色 | 职责 |
| --- | --- |
| Spec Owner | 维护 `spec.md`，决定需求和验收标准 |
| Plan Owner | 维护 `plan.md`，固定接口和目录边界 |
| Integrator | 合并分支、跑 `analyze`/`converge`、处理冲突 |
| Reviewer | 评审 spec、plan、安全边界和代码 |
| Agent Operator | 用 omp/Claude/Codex 执行 task，但不改团队契约 |

### 一个 feature 的流程

1. Spec Owner 写 `spec.md`，先开 PR 评审，不写代码。
2. 评审通过后生成 `plan.md`、`checklists/`、`tasks.md`。
3. 按 task 的模块边界分配 owner，不按 agent 分配。
4. 各开发者本地用不同 agent 实现，commit 带 task ID。
5. Integrator 合并后跑 `analyze` 和 `converge`。
6. PR 包含 spec/plan/tasks、代码、测试、eval 结果。
7. CI 检查 `integration status`、测试、lint、安全扫描。

## 决策与取舍

| 选择 | 适合 | 代价 |
| --- | --- | --- |
| `--integration none` 基线 | 混合 agent 团队 | 每人本地多一步切换 |
| 直接绑定一个 agent | 单人项目、统一 agent 团队 | 换 agent 或多人协作时冲突 |
| spec 先评审 | 生产系统、QuantOps | 前期慢，后期返工少 |
| 直接让 agent 写代码 | 原型、一次性脚本 | 难审计、难收敛 |
| Spec Kit + 自建 runtime | 需要安全和审计的 agent | 工程量更大，但边界清晰 |

Spec Kit 不适合：

- 需要立即产出可运行 agent 的场景。
- 没有明确验收标准的探索性研究。
- 想让模型直接操作生产、且不做审批和评测的场景。

## 常见坑 / 反模式

- **把 Spec Kit 当 runtime**：它不执行 agent loop、不调度工具、不管理记忆。
- **提交 agent 命令目录**：`.omp/commands/`、`.claude/` 是本地生成物，混合团队会造成大量无意义 diff。
- **多人同时改 `spec.md` 或 `plan.md`**：一个 artifact 同时只有一个 owner。
- **依赖 `tools: read` 做只读**：omp 官方明确说它不是安全边界。
- **不跑 `analyze` / `converge`**：spec、plan、tasks 和代码会漂移。
- **把 catalog 当审计**：Spec Kit 社区 catalog 的 listing 不是安全审计，安装前要读源码。
- **跳过 eval**：agent 的“能跑”不等于“可靠”；QuantOps 必须用真实事故任务做回放评测。
- **让 LLM 直接下单**：交易系统的写操作必须走审批、限额、kill switch 和审计。

## 动手练习

在 `/tmp` 创建一个 QuantOps agent 项目，完成一次完整 SDD：

```bash
uv tool install specify-cli
specify init quantops-demo --integration none
cd quantops-demo
```

1. 写 constitution，至少包含：只读默认、写操作审批、禁止直接下单、审计、交易时段冻结。
2. 写一个 spec：开盘前检查（行情 feed、FIX logon、风控限额、对账状态）。
3. 写 plan：选择 runtime、MCP 工具、状态存储、审批方式。
4. 生成 tasks，并按模块拆成 6–8 个任务。
5. 用 omp 或 Claude Code 实现其中 2 个 task。
6. 跑 `analyze` 和 `converge`，记录发现的 gap。
7. 写 5 条 eval 用例，至少覆盖：feed stale、FIX 断线、Kafka lag、对账 break、部署后错误率升高。

**验收标准**：`converge` 报告 `Converged`；5 条 eval 有明确输入、期望输出和判定方式；写操作全部有审批路径。

## 自检清单

- [ ] 我能说清 Spec Kit 和 agent runtime 的边界。
- [ ] 仓库以 `--integration none` 为基线。
- [ ] 每个开发者知道提交前 `specify integration switch none`。
- [ ] `constitution` 写死了只读、审批、审计、禁下单。
- [ ] `spec.md` 有可测的验收标准。
- [ ] `plan.md` 固定了接口、目录和工具权限边界。
- [ ] `tasks.md` 按模块分 owner，而不是按 agent 分。
- [ ] 合并前跑过 `analyze` 和 `converge`。
- [ ] CI 检查 integration status、测试和安全扫描。
- [ ] 没有把 `.omp/commands/` 或 `.claude/` 提交进仓库。

## 对应 skill 与延伸阅读

这篇文档不对应已安装的 skill，属于 agent 开发流程补充材料。

- [Spec Kit README](https://github.com/github/spec-kit)
- [Spec Kit 文档](https://github.github.io/spec-kit/)
- [Integrations](https://github.github.io/spec-kit/integrations/index.html)
- [Oh My Pi integration](https://github.github.io/spec-kit/integrations/omp.html)
