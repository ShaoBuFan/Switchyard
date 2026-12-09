# 控制面

`control-api` 负责「平台长什么样」：租户、用户、密钥、模型目录、价格、路由策略、账单、审计，以及控制台 BFF。

它**不处理模型请求**，也不代理 SSE。控制台的 Playground 走网关，只是先向控制面申请一个短期 token。

## 模块

| 模块 | 职责 | 主要表 |
|---|---|---|
| 认证与会话 | 登录、注册、邮箱验证、会话、CSRF | `users`、`sessions`（Redis） |
| 租户与成员 | 租户、邀请、角色、租户设置 | `tenants`、`memberships`、`invitations` |
| API Key | 创建、撤销、轮换、限额、作用域 | `api_keys` |
| 模型目录 | 别名、能力、上下文、Provider 映射 | `models`、`provider_models`、`providers` |
| 价格 | 价格版本、生效时间、币种 | `price_versions` |
| 路由 | 别名 → target、优先级/权重/条件 | `route_policies`、`route_targets` |
| 计费 | 余额、账本、账单、充值/调整 | `ledger_entries`、`invoices` |
| 配置发布 | 版本化快照、pub/sub 通知 | `config_snapshots` |
| 审计 | 管理操作、登录、密钥、价格变更 | `audit_logs` |
| 控制台 BFF | 概览、用量、账单的聚合读接口 | 只读聚合 |

## API 面

控制台 API 前缀 `/api/v1`；运营后台 `/api/v1/admin`。全部 JSON，会话 Cookie 认证，写操作要求 CSRF token。

| 方法 | 路径 | 说明 |
|---|---|---|
| POST | `/api/v1/auth/login` | 登录，设置 HttpOnly Cookie |
| POST | `/api/v1/auth/register` | 注册，发送验证邮件 |
| POST | `/api/v1/auth/logout` | 退出当前会话 |
| GET | `/api/v1/me` | 当前用户、租户、角色 |
| GET/POST | `/api/v1/tenants` | 创建/查看租户 |
| GET/POST/DELETE | `/api/v1/members` | 成员与邀请 |
| GET/POST | `/api/v1/api-keys` | 列表/创建（创建返回一次明文） |
| DELETE | `/api/v1/api-keys/:id` | 撤销 |
| GET | `/api/v1/models` | 租户可见模型与价格 |
| GET | `/api/v1/usage` | 聚合用量 |
| GET | `/api/v1/usage/events` | 请求明细 |
| GET | `/api/v1/billing/balance` | 余额与预占 |
| GET | `/api/v1/billing/ledger` | 账本流水 |
| GET | `/api/v1/billing/invoices` | 账单 |
| POST | `/api/v1/playground/token` | 签发 5 分钟 Ed25519 token |
| GET | `/api/v1/audit-logs` | 审计（租户管理员可见本租户） |

运营后台额外端点：租户冻结/调额、Provider/凭据、模型/价格版本、路由策略、全平台用量与收入、系统健康。

## 认证、会话与权限

### 会话

- 登录成功后生成 32 字节随机 token；Cookie 存 token，Redis 存 `sess:<sha256(token)>` → `{user_id, tenant_id, expires_at}`。
- Cookie：`HttpOnly; Secure; SameSite=Lax; Path=/`；TTL 7 天，滑动续期上限 30 天。
- 写操作要求 `X-CSRF-Token`，与 session 绑定。
- 密码用 Argon2id（`golang.org/x/crypto/argon2`）；不存明文，不存可逆哈希。

### RBAC

| 角色 | 权限 |
|---|---|
| `owner` | 租户全部权限，含删除租户、转移所有权 |
| `admin` | 成员、Key、路由偏好、账单；不能删除租户 |
| `member` | 创建/撤销自己的 Key、看用量、用 Playground |
| `viewer` | 只读 |

平台运营方使用独立角色 `platform_admin`，只能走 `/admin`，不能通过租户接口读正文。审计记录必须区分「租户管理员操作」与「平台运营方操作」。

## API Key 生命周期

```text
创建：
  生成 sk-swy-<32 bytes base64url>
  prefix = 前 8 位可识别字符
  hash   = SHA-256(pepper + key)
  存库：prefix, hash, tenant_id, scopes, limits, expires_at
  响应：明文只返回一次

校验（网关）：
  按 prefix 查 Redis → 未命中回源 Postgres
  常量时间比较 hash
  检查 status / expires_at / scopes / model allowlist

撤销：
  Postgres status=revoked
  PUBLISH apikey.revoked(prefix)
  网关驱逐 L1/L2 缓存
```

约束：

- 不允许在列表/详情里回显明文或完整哈希。
- 轮换 = 新建 + 切换 + 撤销旧 Key；不做原地重置。
- 每个 Key 可设置 RPM、TPM、并发、模型白名单、过期时间。
- Key 的 `last_used_at` 由 worker 异步更新，不阻塞网关。

## 模型目录与价格

### 模型

```text
Model (对外别名)
  ├─ public_name: swy-fast
  ├─ display_name: Switchyard Fast
  ├─ capabilities: chat, tools, json, vision, reasoning
  ├─ context_window: 128000
  ├─ max_output_tokens: 8192
  └─ ProviderModel[] (上游映射)
       ├─ provider_id
       ├─ upstream_model: deepseek-chat
       ├─ priority / weight
       └─ status
```

- `Model` 是稳定契约；切换上游实现不改变别名。
- 需要固定上游时使用带版本后缀的别名（P3）。
- 能力标签参与路由过滤：请求带 `tools` 时只选 `tools=true` 的 target。

### 价格版本

- 价格不可原地修改；每次调价插入新 `price_versions`，带 `effective_at`。
- `usage_event` 记录请求时的 `price_version_id`；账单按该版本计算。
- 币种最小单位 micro-USD（1 USD = 1,000,000）。
- 支持输入、输出、缓存命中三类价格；缓存价格缺失时按输入价计。

## 路由策略

```text
RoutePolicy
  ├─ alias: swy-fast
  ├─ tenant_id: null（平台默认）或具体租户（覆盖）
  ├─ strategy: priority | weighted
  └─ targets[]
       ├─ provider_model_id
       ├─ priority（越小越先）
       ├─ weight（加权时使用）
       └─ conditions: capability, max_context, region, plan
```

- 平台默认策略对所有租户生效；租户覆盖只影响自己。
- 路由选择必须记录：候选列表、过滤原因、最终 target、是否回退。
- 冷却/熔断参数在策略里可调，但默认值由平台统一。

## 计费

### 余额与账本

- 余额不存单一字段；由 `ledger_entries` 求和推导，缓存到 Redis。
- 条目类型：`grant`（赠送）、`topup`（充值）、`usage`（消费）、`refund`、`adjustment`。
- 金额为整数 micro-USD；正负号表示方向。
- `usage` 条目引用 `usage_event_id`；退款引用原条目。
- 每月生成 `invoices` 快照；账单出账后不再改，差异用调整条目。

### 预占与结算

1. 网关按 `max_tokens`（缺省用模型默认上限）× 输出价 + 输入估算价，预占额度。
2. 请求结束按实际 usage 结算，释放差额。
3. 上游没返回 usage 时用估算值，标 `usage_source=estimated`。
4. 余额不足：`429 quota_exceeded`；预占失败不调用上游。

### 充值

- P3 先支持运营方手动充值/调整，记录审计。
- 在线支付（Stripe / 支付宝 / 微信）后接；webhook 必须幂等，写 `ledger_entries` 前查重。

## 配置发布

```text
control-api 修改配置
  → 写业务表
  → 生成 config_snapshot(version, payload)
  → 更新当前版本指针
  → PUBLISH config.changed(version)
  → gateway 收到后重载；失败则保留旧快照并告警
```

- `config_snapshots.payload` 是网关需要的完整只读视图：模型、别名、target、价格、Provider 凭据（加密）、路由策略。
- 网关启动时加载最新版本；每 30 秒对比版本号，防止 pub/sub 丢消息。
- 快照保留最近 N 个版本，便于回滚与排查。

## 审计

必须记录：

- 登录成功/失败、会话撤销、密码修改。
- Key 创建/撤销/权限变更。
- Provider 创建/停用、凭据轮换。
- 模型/价格/路由变更（含前后 diff）。
- 租户冻结、额度调整、手动充值/退款。
- 平台运营方查看敏感数据（若开启正文日志）。

审计字段：`tenant_id`、`actor_type`、`actor_id`、`action`、`target_type`、`target_id`、`metadata`、`ip`、`user_agent`、`created_at`。审计只追加，不更新/删除。

## 数据所有权

| 表 | writer |
|---|---|
| `tenants` / `memberships` / `invitations` | `control-api` |
| `api_keys` | `control-api`（`last_used_at` 由 worker 更新） |
| `providers` / `provider_credentials` / `models` / `provider_models` / `price_versions` | `control-api` |
| `route_policies` / `route_targets` | `control-api` |
| `config_snapshots` | `control-api` |
| `usage_events` | `worker`（网关只发事件） |
| `ledger_entries` / `invoices` | `worker` |
| `audit_logs` | `control-api` |

## 失败模式

- **Redis 挂**：会话校验失败 → 控制台返回 503；已登录用户可降级为 Postgres session 表？P2 不做，直接提示稍后重试。
- **Postgres 挂**：控制面不可用；网关继续用快照；worker 重试。
- **配置发布失败**：旧快照继续服务；控制台显示「配置版本落后」告警。
- **邮件服务挂**：注册/邀请排队重试；不阻塞已有用户登录。

## 阶段范围

| 阶段 | 控制面能力 |
|---|---|
| P2 | 登录/注册、租户、成员、Key、模型目录、基础用量、Playground token |
| P3 | 账单、账本、充值/调整、路由策略、审计、运营后台 |
| P4 | Agent 配置、工具注册、运行记录 |
| P5 | 评测集、评测结果、路由评分 |

## 开放问题

- 租户级路由覆盖做到什么粒度？（P3 决定）
- 是否支持租户自带上游 Key（BYOK）？（P4 评估）
- 发票/税务在哪些地区需要本地化？（P3 调研）
