# Agent 构建轨道

Switchyard 的 Agent 轨道是 **P4 的托管 Agent 运行时**：让租户在平台上定义、运行、观察 Agent，而不是只调用一次 chat completion。

它与 [`Herald`](https://github.com/ShaoBuFan/Herald) 的分工：

| | Herald | Switchyard Agent 轨道 |
|---|---|---|
| 目的 | 学习 agent harness 的内部机制 | 生产级托管运行时 |
| 范围 | 单机 CLI、会话日志、工具、循环 | 多租户、会话/运行、工具网关、沙箱、追踪 |
| 代码 | 作者手写核心逻辑 | 平台工程实现，复用协议语义不合并代码 |
| 成功标准 | 能解释设计取舍 | 租户能稳定运行 Agent 并审计 |

## 目标

让一个租户可以：

1. 定义一个 Agent：模型别名、系统提示、工具列表、审批策略、限额。
2. 通过 API 创建会话、发起运行，流式接收事件。
3. 让 Agent 调用工具（HTTP、内置工具、MCP），并在沙箱/审批下执行。
4. 查看每次运行的完整轨迹：模型调用、工具调用、token、成本、错误。
5. 用评测集回归 Agent 行为。

## 架构

```text
Client
  │ POST /v1/agents/{id}/runs  (SSE)
  ▼
agent-runtime (Go)
  ├─ Session/Run manager
  ├─ Loop: model → tool calls → results → model
  ├─ Tool registry / MCP client
  ├─ Sandbox / approval gate
  ├─ Trace recorder
  └─ Usage emitter ──▶ gateway 计量 / usage_events
        │
        ├─ gateway /v1/chat/completions（模型调用）
        └─ Tool endpoints（HTTP / MCP / built-in）
```

- Agent 运行时**不直接调 Provider**；模型调用走 `gateway`，复用路由、限流、配额、计量。
- 工具执行与模型调用分离；工具结果作为 `role: tool` 消息回填。
- 运行状态落 Postgres；事件流走 SSE；轨迹可按 `run_id` 回放。

## 协议

### 对外 API（P4）

| 方法 | 路径 | 说明 |
|---|---|---|
| POST | `/v1/agents` | 创建 Agent 定义 |
| GET | `/v1/agents` | 列表 |
| POST | `/v1/agents/{id}/sessions` | 创建会话 |
| POST | `/v1/agents/{id}/runs` | 发起运行，SSE 返回事件 |
| GET | `/v1/runs/{id}` | 运行详情与轨迹 |
| POST | `/v1/runs/{id}/cancel` | 取消 |
| GET | `/v1/runs/{id}/events` | 回放事件（分页） |

### 事件

```text
run.started
message.delta            # 模型文本增量
reasoning.delta          # 推理内容（若上游提供）
tool_call.started        # 名称、参数
tool_call.delta          # 参数分片（可选）
tool_call.completed      # 结果/错误
approval.required        # 需要人工批准
run.completed            # stop_reason、usage
run.failed               # 错误码、消息
```

- 事件有单调 `seq`；SSE 断线可用 `Last-Event-ID` 续传。
- 模型调用的 tool-call 分片保留原始 `index`；运行时负责组装，不依赖客户端。
- 工具结果必须与调用 `id` 成对；未知工具/参数错误也要产生结果。

### 工具

| 类型 | 说明 | 阶段 |
|---|---|---|
| 内置 | `http_request`、`file_read`（沙箱内）、`json_query` | P4.0 |
| HTTP | OpenAPI/自定义 schema，出站 allowlist | P4.0 |
| MCP | 连接 MCP server，发现 tools/resources | P4.1 |
| 代码执行 | 沙箱容器，限 CPU/内存/时间/网络 | P4.2 |

约束：

- 工具 schema 由平台校验；不允许任意代码注入。
- 出站请求走 allowlist；禁止访问元数据/私网。
- 工具结果有大小上限；超出截断并标记。
- 审批：高风险工具（写文件、发请求、执行代码）可要求人工批准；超时自动拒绝。

## 数据模型

| 表 | 说明 |
|---|---|
| `agents` | 名称、模型别名、系统提示、工具列表、审批策略、限额 |
| `agent_sessions` | 会话：租户、Agent、状态 |
| `agent_runs` | 一次运行：输入、输出、usage、trace_id、状态、起止 |
| `agent_tool_calls` | 运行内工具调用：名称、参数、结果、耗时、审批状态 |
| `agent_events` | 可选：事件日志，用于回放/审计；按 run 分区 |

所有表带 `tenant_id`；`run_id` 对外不可猜测（UUIDv7）。正文默认保留 30 天，可配置。

## 与模型轨道的关系

- Agent 的模型选择走 `gateway` 的路由策略；可按任务类型/成本/工具能力选模型。
- 工具调用准确率、JSON 合法率、TTFT 是 Agent 评测的核心指标，来自模型轨道的评测。
- P5 可以把「Agent 任务成功率」作为路由评分的一部分。

## 评测

| 层级 | 指标 |
|---|---|
| 单步 | 工具选择准确率、参数合法率、是否多调用/漏调用 |
| 任务 | 端到端成功率、平均步数、平均成本、超时率 |
| 体验 | 首事件延迟、总时长、可中断性 |
| 安全 | 越权工具调用、SSRF、提示注入、数据外泄 |

评测集：文件操作、信息检索、HTTP API 调用、多步规划、需要审批的危险操作。每个用例有期望结果与评分器。

## 阶段

| 阶段 | 内容 | 完成标准 |
|---|---|---|
| P4.0 | Agent 定义、会话、运行、内置/HTTP 工具、SSE、轨迹 | 一个 Agent 能完成 3 步工具任务并留下轨迹 |
| P4.1 | MCP、审批、取消/续传、运行回放 | MCP 工具可用；审批超时可控 |
| P4.2 | 沙箱代码执行、资源限额、出站 allowlist | 代码工具不逃逸、不访问内网 |
| P4.3 | Agent 评测、控制台 Agent Studio、成本看板 | 评测可回归；租户可看每次运行成本 |

## 非目标

- 通用工作流编排器（DAG/低代码）
- 多 Agent 自治协作/市场
- 桌面/浏览器自动化（P5 后再评估）
- 与 Herald 合并代码

## 开放问题

- Agent 运行是否单独计费（平台服务费）还是只收模型 token？（P4 决定）
- 工具执行放在网关侧还是独立 sandbox 服务？（建议独立）
- 会话记忆如何存储与检索？复用 embeddings 还是单独向量库？（P4 评估）
- 多 Agent 协作是否进入 P5？（暂不）
