# 架构总览

Switchyard 由三个可独立部署的进程组成：`control-api`、`gateway`、`worker`。它们共享一个 Go module、一个 Postgres、一个 Redis，但**不共享进程内存**。

## 设计目标

1. **控制面故障不拖垮 API**：`gateway` 只依赖本地快照与 Redis/Postgres，不向 `control-api` 发 RPC。
2. **数据面不承担管理逻辑**：`gateway` 不做租户 CRUD、模型编辑、账单生成。
3. **异步计量不阻塞请求**：`worker` 消费 usage 事件，失败可重放。
4. **边界可检查**：包依赖用 CI 规则约束，未来拆服务不需要重写。

## 三个进程

| 进程 | 角色 | 对外 | 写入 |
|---|---|---|---|
| `control-api` | 控制面 | 控制台 `/api/*`、运营后台 `/admin/*` | 租户、用户、成员、Key、Provider、模型、价格、路由、审计 |
| `gateway` | 数据面 | `/v1/chat/completions`、`/v1/models`、健康检查 | Redis Stream（usage）、Redis 缓存；不写业务表 |
| `worker` | 异步 | 仅内网健康/指标 | usage_event、聚合、ledger、invoice、健康历史 |

部署上三个容器；本地开发 `make dev` 一起起，端口 8080/8081/9090。

## 信任边界

```text
浏览器（不可信）
  │ Session Cookie + CSRF
  ▼
control-api（可信执行环境，持管理权限）
  │ SQL
  ▼
Postgres（可信数据）

开发者 / Agent（不可信）
  │ API Key
  ▼
gateway（可信执行环境，持 Provider 凭据）
  │ HTTPS/SSE
  ▼
Provider（半可信外部服务）

worker（可信执行环境，无公网入口）
  │ Redis Stream / SQL
  ▼
Postgres
```

- 浏览器永远不接触 Provider 凭据与长期 API Key。
- 网关不信任请求头里的 `tenant_id`；租户由 Key 解析得出。
- Provider 响应不可信：必须做上限、超时、错误映射与内容长度限制。

## 请求生命周期

### 控制台请求

```mermaid
sequenceDiagram
  participant B as Browser
  participant C as control-api
  participant P as Postgres
  participant R as Redis
  B->>C: GET /api/v1/overview (Session Cookie)
  C->>R: 校验 session
  C->>P: 查询租户聚合 / 配置
  C-->>B: JSON
  Note over C,P: 写操作带 CSRF；权限按 membership 判定
```

### 模型请求

```mermaid
sequenceDiagram
  participant D as Developer/Agent
  participant G as gateway
  participant R as Redis
  participant P as Postgres
  participant U as Upstream
  D->>G: POST /v1/chat/completions (Bearer Key)
  G->>R: Key 缓存 / 限流 / 配额预占
  alt Key 缓存未命中
    G->>P: 回源 Key 元数据
    G->>R: 回填缓存
  end
  G->>G: 从内存快照选 target
  G->>U: 上游请求（替换 model / 可选注入 usage）
  U-->>G: 200 + SSE
  G-->>D: 原样字节，逐块 flush
  G->>R: usage event（旁路）
  Note over G,U: 首字节前可故障转移；之后绝不重放
```

## 为什么是三个进程

| 方案 | 优点 | 代价 | 结论 |
|---|---|---|---|
| 一个二进制多端口 | 部署最简单 | 故障域耦合；网关内存/CPU 影响控制面；权限边界模糊 | 不采用 |
| 三个进程，一个 module | 故障隔离、独立伸缩、共享类型、开发仍简单 | 多两个容器；需要配置传播 | **采用** |
| 微服务 + 独立仓库 | 组织边界最清晰 | 对单人项目过重；跨仓库改协议成本高 | P5 后再评估 |

## 共享与隔离

**共享：**

- `internal/catalog`：模型、别名、价格的只读类型与查询。
- `internal/platform`：配置、`slog`、错误、时钟、ID 生成。
- `internal/usage`：usage 事件 schema（网关写、worker 读）。
- Postgres / Redis 实例。

**隔离：**

- `internal/gateway` 只能被 `cmd/gateway` 引入；`internal/control` 只能被 `cmd/control-api` 引入。
- 网关不 import 控制面的 handler、repository、session 逻辑。
- 控制面不 import 网关的代理、SSE、Provider 调用逻辑。

CI 检查：

```bash
go list -deps ./cmd/gateway     | grep internal/control && exit 1
go list -deps ./cmd/control-api | grep internal/gateway && exit 1
```

## 关键不变量

1. **一表一 writer**：见 [`data-model.md`](data-model.md)。
2. **热路径无控制面 RPC**：网关只读快照/缓存/数据库。
3. **首字节即提交**：向客户端写出第一个字节后不再故障转移。
4. **usage 不可变**：事件只追加；修正用新的调整条目。
5. **价格按请求时版本**：账单不会因后续调价而变化。
6. **Key 不可逆**：数据库只存哈希；明文只在创建响应中出现一次。
7. **租户由 Key 推导**：不接受客户端传入的租户标识。
8. **正文默认不落库**：日志默认只有元数据。

## 失败域

| 故障 | 模型 API | 控制台 | 计量/账单 |
|---|---|---|---|
| `control-api` 挂 | 继续（快照） | 不可用 | 不受影响 |
| `gateway` 挂 | 不可用 | 可查看状态 | 不受影响 |
| `worker` 挂 | 继续 | 账单延迟 | Stream 缓冲 |
| Redis 挂 | 降级（fail-open + 回源） | 部分不可用 | usage 降级写 PG |
| Postgres 挂 | 继续（内存快照） | 不可用 | 事件暂存 Redis，恢复后重放 |

## 部署视图

```mermaid
flowchart LR
  Internet --> Caddy
  Caddy -->|console.example.com| Web[静态文件 web/dist]
  Caddy -->|/api/*| CA[control-api]
  Caddy -->|api.example.com/v1/*| GW[gateway]
  CA --> PG[(Postgres)]
  GW --> PG
  GW --> RD[(Redis)]
  CA --> RD
  WK[worker] --> PG
  WK --> RD
  GW --> UP[Provider APIs]
```

细节见 [`deployment.md`](deployment.md)。

## 相关文档

- [控制面](control-plane.md)
- [数据面](data-plane.md)
- [数据模型](data-model.md)
- [部署](deployment.md)
- [安全](security.md)
- [ADR-0002：三进程拆分](../decisions/0002-planes.md)
