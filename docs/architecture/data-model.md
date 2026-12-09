# 数据模型

本文描述核心实体、关系、不变量与存储策略。它是设计级模型，不是最终 DDL；P1 起用 goose 迁移落地。

## 原则

1. **一表一 writer**：只有明确的服务写某张表，其他服务只读或发事件。
2. **租户数据带 `tenant_id`**：所有租户拥有的行都必须有；平台级表用 `tenant_id IS NULL` 表示全局。
3. **金额用整数**：micro-USD（1 USD = 1,000,000），不用浮点。
4. **时间用 UTC**：`timestamptz`，展示层再转本地时区。
5. **身份用 UUIDv7**：时间有序，便于分页与分区；对外 `request_id` 加前缀。
6. **不可变优先**：usage、ledger、audit、config snapshot 只追加；修正用新条目。
7. **正文默认不落库**：请求/响应正文是可选、脱敏、有保留期的数据。

## 关系图

```mermaid
erDiagram
  tenants ||--o{ memberships : has
  users ||--o{ memberships : joins
  tenants ||--o{ api_keys : owns
  tenants ||--o{ usage_events : incurs
  tenants ||--o{ ledger_entries : owns
  tenants ||--o{ invoices : receives

  providers ||--o{ provider_credentials : holds
  providers ||--o{ provider_models : offers
  models ||--o{ provider_models : maps
  models ||--o{ price_versions : prices
  models ||--o{ route_policies : aliases
  route_policies ||--o{ route_targets : contains
  provider_models ||--o{ route_targets : candidate

  usage_events ||--o{ ledger_entries : billed_as
  tenants ||--o{ agents : owns
  agents ||--o{ agent_sessions : runs
  agent_sessions ||--o{ agent_runs : contains
```

## 核心表

### 租户与身份

| 表 | 关键列 | 说明 |
|---|---|---|
| `tenants` | `id`, `name`, `slug`, `status`, `plan`, `created_at`, `deleted_at` | 计费与隔离单位 |
| `users` | `id`, `email`, `password_hash`, `name`, `status`, `email_verified_at` | 登录主体 |
| `memberships` | `tenant_id`, `user_id`, `role`, `created_at` | 角色：owner/admin/member/viewer |
| `invitations` | `id`, `tenant_id`, `email`, `role`, `token_hash`, `expires_at`, `accepted_at` | 邮件邀请 |
| `sessions` | Redis `sess:<sha256(token)>` | 不建 Postgres 表；TTL 7 天 |

约束：

- `users.email` 唯一（大小写不敏感）。
- 每个租户至少一个 `owner`；不能移除最后一个 owner。
- 邀请 token 只存哈希；接受后删除/标记。

### API Key

| 列 | 类型 | 说明 |
|---|---|---|
| `id` | uuid | 主键 |
| `tenant_id` | uuid | 所属租户 |
| `name` | text | 用户可读名称 |
| `key_prefix` | text | 前 8 位，用于查找与展示 |
| `key_hash` | bytea | `SHA-256(pepper + key)` |
| `scopes` | text[] | `chat:write` / `models:read` / `embeddings:write` |
| `model_allowlist` | text[] | 空表示全部 |
| `rpm_limit` / `tpm_limit` / `concurrency_limit` | int | 覆盖租户默认 |
| `status` | text | active / revoked / expired |
| `last_used_at` | timestamptz | 由 worker 异步更新 |
| `expires_at` | timestamptz | 可空 |
| `created_by` | uuid | 创建者 |
| `created_at` | timestamptz | |

索引：`unique(key_prefix)`；`(tenant_id, created_at desc)`。

RLS 特例：网关需要按 prefix 跨租户查找。用 `SECURITY DEFINER` 函数 `lookup_api_key(prefix text)` 返回最小字段；直接 `SELECT` 仍受 RLS 限制。函数逻辑固定、参数化、只返回一行。

### Provider 与模型

| 表 | 关键列 | 说明 |
|---|---|---|
| `providers` | `id`, `name`, `kind`, `base_url`, `status`, `created_at` | kind: `openai_compatible` / `anthropic` |
| `provider_credentials` | `id`, `provider_id`, `name`, `encrypted_secret`, `key_version`, `status`, `rotated_at` | AES-256-GCM 密文 |
| `models` | `id`, `public_name`, `display_name`, `context_window`, `max_output_tokens`, `capabilities`, `status` | 对外别名 |
| `provider_models` | `id`, `model_id`, `provider_id`, `upstream_model`, `priority`, `weight`, `status` | 上游映射 |
| `price_versions` | `id`, `model_id`, `currency`, `input_per_mtok`, `output_per_mtok`, `cached_input_per_mtok`, `effective_at`, `created_at` | 价格不可变 |

约束：

- `models.public_name` 唯一；`provider_models(model_id, provider_id, upstream_model)` 唯一。
- `capabilities` 用 `text[]` 或 `jsonb`；参与路由过滤。
- 同一模型可有多个 Provider；切换上游不改别名。
- 价格金额为 micro-USD per 1M tokens（整数）。

### 路由

| 表 | 关键列 | 说明 |
|---|---|---|
| `route_policies` | `id`, `tenant_id`（可空）, `alias`, `strategy`, `status`, `created_at` | 平台默认 + 租户覆盖 |
| `route_targets` | `id`, `policy_id`, `provider_model_id`, `priority`, `weight`, `conditions`, `status` | 有序候选 |

约束：

- `(tenant_id, alias)` 唯一；`tenant_id IS NULL` 表示平台默认。Postgres 15+ 用 `NULLS NOT DISTINCT`。
- `strategy`：`priority` / `weighted`。
- `conditions`：能力、最大上下文、区域、计划等；空表示无条件。
- 同一策略内 `priority` 相同则按 `weight`。

### 用量、账本、账单

| 表 | 关键列 | 说明 |
|---|---|---|
| `usage_events` | `request_id`, `tenant_id`, `api_key_id`, `model_id`, `provider_model_id`, `route_policy_id`, `input_tokens`, `output_tokens`, `cached_tokens`, `usage_source`, `price_version_id`, `cost_micros`, `status`, `http_status`, `latency_ms`, `ttft_ms`, `fallback_count`, `created_at` | 只追加；按月分区 |
| `ledger_entries` | `id`, `tenant_id`, `kind`, `amount_micros`, `currency`, `reference_type`, `reference_id`, `created_at` | 只追加；余额由求和推导 |
| `invoices` | `id`, `tenant_id`, `period_start`, `period_end`, `amount_micros`, `currency`, `status`, `issued_at` | 月结快照 |
| `request_logs` | `request_id`, `tenant_id`, `api_key_id`, `model_alias`, `resolved_model`, `provider_id`, `route_id`, `status_code`, `error_code`, `latency_ms`, `ttft_ms`, `tokens`, `created_at` | 元数据；正文可选 |

`usage_events` 与 `request_logs` 的区别：前者是计费事实，字段稳定、保留 13 个月；后者是排障明细，可采样、保留 90 天。两者用 `request_id` 关联。

`ledger_entries.kind`：`grant` / `topup` / `usage` / `refund` / `adjustment`。`amount_micros` 正负表示方向。

### 审计与配置

| 表 | 关键列 | 说明 |
|---|---|---|
| `audit_logs` | `id`, `tenant_id`, `actor_type`, `actor_id`, `action`, `target_type`, `target_id`, `metadata`, `ip`, `user_agent`, `created_at` | 只追加，保留 1 年 |
| `config_snapshots` | `version`, `payload`, `created_at`, `created_by` | 网关只读；保留最近 N 版 |
| `provider_health` | `provider_id`, `checked_at`, `status`, `latency_ms`, `error_code` | worker 写入 |

`config_snapshots.payload` 包含：models、provider_models、route_policies、route_targets、price_versions 当前生效版本、providers、加密的 credentials。**不包含 API Key**（Key 走独立缓存）。

### Agent 与评测（P4/P5）

| 表 | 说明 |
|---|---|
| `agents` | 托管 Agent 定义：名称、模型别名、系统提示、工具列表、配置 |
| `agent_sessions` | 会话：租户、Agent、状态、创建时间 |
| `agent_runs` | 一次运行：输入、输出、usage、trace_id、状态、起止时间 |
| `agent_tool_calls` | 运行内的工具调用：名称、参数、结果、耗时、审批状态 |
| `eval_suites` / `eval_cases` | 评测集与用例 |
| `eval_runs` / `eval_results` | 评测执行与逐条结果；用于路由评分 |

P4/P5 再细化；P0 只保证命名与租户边界。

## 不变量

1. **一表一 writer**：见 [`control-plane.md`](control-plane.md#数据所有权) 与 [`data-plane.md`](data-plane.md)。
2. **usage 不可变**：不允许 UPDATE/DELETE；纠错用调整条目。
3. **价格按请求时版本**：`usage_events.price_version_id` 必须指向请求时生效的版本；后续调价不影响历史。
4. **Key 不可逆**：数据库没有明文 Key；只有 `key_hash` 与 `key_prefix`。
5. **余额由账本推导**：不维护可直接改的 `balance` 字段；Redis 缓存可重建。
6. **配置快照不可变**：每次发布新版本；不修改旧 payload。
7. **审计不可变**：只追加；不更新/删除。
8. **租户由认证推导**：任何写操作不得信任客户端传入的 `tenant_id`。
9. **金额非负约束**：`usage.cost_micros >= 0`；`ledger` 允许负值但必须有 kind。
10. **时间单调**：应用生成 `created_at` 用 UTC 时钟；数据库默认值兜底。

## RLS

租户表启用 Row Level Security：

```sql
ALTER TABLE api_keys ENABLE ROW LEVEL SECURITY;

CREATE POLICY tenant_isolation ON api_keys
  USING (tenant_id = current_setting('app.tenant_id')::uuid);
```

规则：

- 每个请求/事务开始执行 `SET LOCAL app.tenant_id = $1`；连接池归还前重置。
- 平台级表（`providers`、`models`、`price_versions` 等）不启用租户 RLS；由角色权限控制。
- 平台运营方使用独立 DB role；只有 `/admin` 端点使用该连接池，并在审计中记录。
- 网关的 Key 查找走 `SECURITY DEFINER` 函数，避免为认证关闭 RLS。
- 所有租户表同时保留应用层 `WHERE tenant_id = $1`，RLS 作为第二道防线。

## 分区与保留

| 表 | 分区 | 保留 | 说明 |
|---|---|---|---|
| `usage_events` | 按月 range(`created_at`) | 13 个月 | 覆盖年度对账；之后归档 |
| `request_logs` | 按月 range | 90 天 | 可采样；正文单独保留 7 天 |
| `audit_logs` | 按月 range | 1 年 | 合规/追查 |
| `ledger_entries` | 不分区（初期） | 7 年 | 财务记录 |
| `invoices` | 不分区 | 7 年 | 财务记录 |

分区表用 `pg_partman` 或 worker 定时创建下月分区；P3 引入。早期数据量小可先不分区，但迁移脚本要预留。

## 索引

- `api_keys(key_prefix)` unique；`api_keys(tenant_id, created_at desc)`。
- `usage_events(request_id)` unique；`(tenant_id, created_at desc)`；`(tenant_id, api_key_id, created_at desc)`；`(tenant_id, model_id, created_at desc)`。
- `request_logs(request_id)` unique；`(tenant_id, created_at desc)`。
- `ledger_entries(tenant_id, created_at desc)`；`(reference_type, reference_id)`。
- `models(public_name)` unique。
- `route_policies(tenant_id, alias)` unique nulls not distinct。
- `price_versions(model_id, effective_at desc)`。

## 数据保留与删除

- 删除租户：软删除 `tenants.deleted_at`；冻结 Key；保留账本/审计 7 年；正文按保留期清理。
- 删除用户：软删除；成员关系失效；审计保留。
- 删除 Key：`status=revoked`，不物理删除。
- 正文日志：租户可关闭；关闭后 7 天内清理已有正文。
- 导出：租户可导出自己的 usage/ledger（P3）。

## 开放问题

- `request_logs` 超过千万行后是否迁 ClickHouse？（P4 评估）
- 企业租户是否需要 schema-per-tenant 或独立库？（P5 评估）
- 多币种与税务如何处理？（P3 调研）
- Agent 运行记录是否复用 `usage_events`，还是单独计费？（P4 决定）
