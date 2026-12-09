# 术语表

统一中英文用语，避免同一概念在不同文档里换名字。

| 中文 | English | 定义 |
|---|---|---|
| 租户 | Tenant | 计费与隔离的基本单位；一个团队/工作区。所有租户数据带 `tenant_id`。 |
| 用户 | User | 登录控制台的自然人；可属于多个租户。 |
| 成员关系 | Membership | 用户与租户的关系，带角色：owner / admin / member / viewer。 |
| API Key | API Key | 外部调用凭证，格式 `sk-swy-...`；只在创建时展示一次，库里存哈希。 |
| 平台运营方 | Platform Operator | 维护 Provider、模型目录、价格、路由与租户的 Switchyard 管理员。 |
| 租户管理员 | Tenant Admin | 管理本租户成员、Key、用量与账单的人。 |
| 开发者 | Developer | 用 API Key 调模型的用户。 |
| 上游 | Upstream | 实际提供模型推理的服务，例如 OpenAI、DeepSeek、Anthropic。 |
| Provider | Provider | 上游的接入配置，包含类型、Base URL、凭据。 |
| Provider 凭据 | Provider Credential | 平台持有的上游密钥；加密存储，只在网关内存中解密。 |
| 模型 | Model | 平台对外暴露的模型条目，含能力、上下文窗口、价格。 |
| Provider 模型 | Provider Model | `Model` 在某个 Provider 上的具体部署与上游模型名。 |
| 别名 | Alias | 对外请求里的 `model` 名称，例如 `swy-fast`；不等于上游模型名。 |
| 目标 | Target | 别名解析后的一个候选 Provider 模型，带优先级/权重/条件。 |
| 路由策略 | Route Policy | 别名到有序 target 的规则集合。 |
| 故障转移 | Fallback | 首字节前换下一个 target；一旦开始回传，不再重放。 |
| 熔断/冷却 | Circuit Breaker / Cooldown | 某个 target 连续失败后暂时移出候选集。 |
| 控制面 | Control Plane | 管配置、租户、密钥、模型、价格、账单的服务（`control-api`）。 |
| 数据面 | Data Plane | 处理模型请求、流式转发、限流、计量的服务（`gateway`）。 |
| 热路径 | Hot Path | 每请求必经的路径；不调用控制面，不做重 I/O。 |
| 配置快照 | Config Snapshot | 控制面发布的版本化配置；网关加载后保留 last-known-good。 |
| 计量事件 | Usage Event | 一次请求的 token、延迟、成本、状态；append-only。 |
| 预留 | Reservation | 请求前按最大可能成本预占额度；结束后按实际用量结算。 |
| 账本条目 | Ledger Entry | 充值、消费、退款、调整的不可变记录；余额由账本推导。 |
| 账单 | Invoice | 按周期汇总的应付金额；价格按请求时版本快照。 |
| Playground Token | Playground Token | 控制台签发的短期 Ed25519 token，用于在 Playground 调网关。 |
| 行级安全 | RLS | Postgres Row Level Security；按 `tenant_id` 隔离数据。 |
| 透明转发 | Transparent Forwarding | 响应字节原样回传；网关只旁路解析，不改写。 |
| 首字节 | First Byte | 网关向客户端写出的第一个响应字节；之后禁止故障转移。 |
| 首 token 延迟 | TTFT | Time To First Token；从请求到第一个内容 token 的时间。 |
| 每分钟请求数 | RPM | Requests Per Minute；限流维度之一。 |
| 每分钟 token 数 | TPM | Tokens Per Minute；输入+输出 token 的限流维度。 |
| 价格版本 | Price Version | 模型价格的版本化记录，带生效时间；账单引用请求时的版本。 |
| 用量来源 | Usage Source | `provider`（上游返回）/ `estimated`（估算）/ `mixed`。 |
