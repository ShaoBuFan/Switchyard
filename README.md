# Switchyard

> 模型到 Agent 之间的调度场。

Switchyard 是一个面向真实上云的多租户 AI 平台：提供类似 DeepSeek 平台的网页 API 控制台、OpenAI 兼容网关、模型能力注册与评测驱动路由、按 token 的计量计费，以及后续的托管 Agent 运行时。

它不是一个只做转发的中转站。中转站关心「请求怎么到上游」，Switchyard 还关心「哪个模型适合这次请求」「这个租户用了多少、该付多少」「Agent 怎样稳定地消费这些能力」。

**当前状态：v0.1 顶层设计。** 仓库目前只有设计文档，没有可运行代码。实现从 [`docs/roadmap.md`](docs/roadmap.md) 的 P1 开始。

## 为什么需要它

| 仓库 | 覆盖 | 建立的心智模型 |
|---|---|---|
| [`machine_learning`](https://github.com/ShaoBuFan/machine_learning) | 手写反向传播、MNIST、PyTorch 对照 | 模型内部如何学习：梯度、形状、batch、优化器 |
| **Switchyard** | 网关、路由、计量、控制台、Agent 运行时 | 模型如何被服务、治理、消费 |
| [`Herald`](https://github.com/ShaoBuFan/Herald) | agent loop、会话日志、工具调用 | Agent 如何组织上下文、调用工具、流式输出 |

三者是一条线：**训练侧 → 服务与治理 → Agent 侧**。Switchyard 是中间缺的那一段。

## 三件事

| 轨道 | 内容 | 产出 |
|---|---|---|
| **模型学习** | 与服务化相关的模型知识：tokenization、上下文窗口、采样参数、结构化输出、工具调用、价格/延迟基准 | 能力注册表、评测集、路由依据 |
| **平台构建** | 控制面 / 数据面、控制台、多租户、计量计费、部署 | 可上云的多租户 SaaS |
| **Agent 构建** | 托管 Agent 运行时、工具/MCP、会话与追踪 | P4 的 Agent 平台能力 |

## 产品面

| 面 | 内容 |
|---|---|
| 公共站 | 首页、定价、文档、状态页 |
| 控制台 | 概览、Playground、API Keys、模型与价格、用量、账单、日志追踪、设置 |
| API | OpenAI 兼容的 `/v1/chat/completions`、`/v1/models`、`/v1/embeddings` |
| 运营后台 | 租户、Provider 通道、模型/价格、路由策略、对账、审计 |

控制台的完整信息架构见 [`docs/product/console.md`](docs/product/console.md)。

## 架构总览

```mermaid
flowchart TB
  subgraph Clients["入口"]
    Console["React 控制台<br/>Vite + Ant Design"]
    Dev["开发者 / Agent<br/>OpenAI SDK"]
  end

  subgraph Control["控制面"]
    API["control-api (Go)<br/>租户 · 密钥 · 模型 · 路由 · 账单"]
  end

  subgraph Data["数据面"]
    GW["gateway (Go)<br/>鉴权 · 限流 · 配额 · 路由 · SSE"]
  end

  subgraph Async["异步"]
    RS["Redis Stream"]
    W["worker (Go)"]
  end

  PG[("Postgres")]
  Redis[("Redis")]
  P["Provider APIs"]

  Console --> API
  API --> PG
  API -. "配置快照 + pub/sub" .-> GW
  Dev --> GW
  GW --> Redis
  GW --> PG
  GW --> P
  GW --> RS
  RS --> W
  W --> PG
```

三条边界：

1. **控制面不碰 SSE。** `control-api` 只写配置、读聚合；模型请求全部走 `gateway`。
2. **热路径不调用控制面。** 网关依赖本地版本化快照 + Redis/Postgres，控制面挂了 API 仍可服务。
3. **worker 不在热路径。** 它消费 usage 事件，失败可重放，不阻塞用户响应。

## 技术基线

| 层 | 选型 |
|---|---|
| Web | React 19 + Vite + TypeScript + Ant Design 5 + TanStack Query |
| Server | Go（1.24+）+ `net/http` + chi + pgx + go-redis + goose |
| 存储 | Postgres 16+、Redis 7+；对象存储可选 S3 兼容 |
| 部署 | Docker Compose + Caddy，任意云主机；不绑定云厂商 |

选型依据与备选方案见 [`docs/decisions/0001-stack.md`](docs/decisions/0001-stack.md)，厂商调研见 [`docs/research/vendor-stacks.md`](docs/research/vendor-stacks.md)。

## 为什么不是又一个 one-api

| 维度 | one-api 类中转 | Switchyard |
|---|---|---|
| 定位 | 把请求转发到上游 | 模型注册 + 路由 + 计量 + 控制台 |
| 路由 | 渠道轮询/权重 | alias → target，能力/成本/延迟/健康度参与 |
| 租户 | 分组/额度 | 真正的 tenant + RLS + 密钥作用域 |
| 计量 | 配额/倍率 | append-only usage + ledger + 价格版本 |
| Agent | 无 | 托管运行时与追踪（P4） |
| 评测 | 无 | 评测反哺路由（P5） |

## 仓库结构

设计期只有文档；P1 起按下面的目标结构落地。

```text
Switchyard/
├─ web/                  # React 控制台（P2 起）
├─ server/               # Go module（P1 起）
│  ├─ cmd/
│  │  ├─ control-api/
│  │  ├─ gateway/
│  │  └─ worker/
│  ├─ internal/
│  └─ migrations/
├─ deploy/               # docker-compose、Caddyfile（P1 起）
├─ docs/                 # 顶层设计（当前）
└─ README.md
```

## 路线图

| 阶段 | 内容 | 完成标准 |
|---|---|---|
| P0 | 顶层设计 | 本文档集与 ADR 可评审，仓库公开 |
| P1 | 网关 MVP | 一个 OpenAI 兼容 Provider，Key 鉴权、流式转发、usage 记录 |
| P2 | 控制面 + 控制台 | 注册 → 建 Key → 调用 → 看用量 |
| P3 | 多租户计费/路由 | 两个租户隔离，账单可对账，故障转移可演练 |
| P4 | Agent 运行时 | 托管 Agent 能调用工具并留下完整追踪 |
| P5 | 评测与智能路由 | 路由决策由评测数据支撑 |

完整验收标准见 [`docs/roadmap.md`](docs/roadmap.md)。

## 与既有仓库的关系

- **`machine_learning`**：训练基础留在那里。Switchyard 不训练模型，只做服务化、评测与路由。
- **`Herald`**：保持学习型 agent harness。Switchyard 的 Agent 轨道是生产运行时，共享 OpenAI tool-call 协议语义，不合并代码。

## 范围之外

- 从零训练基础模型、GPU 推理集群
- 消费级聊天应用
- P0 阶段的可运行代码、部署与支付接入
- 与商业产品做功能对齐

## 文档

- [文档地图](docs/README.md)
- [术语表](docs/glossary.md)
- [产品定位](docs/product/README.md) · [控制台](docs/product/console.md) · [API 契约](docs/product/api.md)
- [架构总览](docs/architecture/overview.md) · [控制面](docs/architecture/control-plane.md) · [数据面](docs/architecture/data-plane.md) · [数据模型](docs/architecture/data-model.md) · [部署](docs/architecture/deployment.md) · [安全](docs/architecture/security.md)
- [模型轨道](docs/tracks/models.md) · [平台轨道](docs/tracks/platform.md) · [Agent 轨道](docs/tracks/agents.md)
- [决策记录](docs/decisions/README.md)

## License

[MIT](LICENSE)
