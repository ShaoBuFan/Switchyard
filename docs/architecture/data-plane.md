# 数据面

`gateway` 是唯一处理模型请求的进程。它做六件事：鉴权、限流、配额、路由、转发、计量。它不做租户管理、模型编辑、账单生成，也不向 `control-api` 发 RPC。

## 热路径

```text
POST /v1/chat/completions
  │
  ├─ 1. 解析请求：method / path / model alias / stream / max_tokens
  ├─ 2. 鉴权：API Key 或 Playground Token
  ├─ 3. 限流：RPM / TPM / 并发（Redis；失败 fail-open）
  ├─ 4. 配额：预占额度（Redis 原子扣减；失败回源 Postgres）
  ├─ 5. 路由：从内存快照选有序 target
  ├─ 6. 上游：连接 Provider，首字节前可换 target
  ├─ 7. 转发：响应字节原样回传，逐块 flush
  └─ 8. 计量：旁路解析 usage，发事件到 Redis Stream
```

任何一步失败都要返回 OpenAI 兼容错误，并带 `x-switchyard-request-id`。

## 鉴权

### API Key

```text
Authorization: Bearer sk-swy-...
  │
  ├─ prefix 查 Redis apikey:<prefix>
  │    命中 → tenant_id / scopes / limits / status
  │    未命中 → 回源 Postgres → 回填 Redis（TTL 60s）
  ├─ SHA-256(pepper + key) 与库中 hash 常量时间比较
  ├─ 检查 status=active、未过期、scope 覆盖端点
  └─ 得到 AuthContext{tenant_id, key_id, scopes, limits}
```

- 不接受请求体/请求头里的 `tenant_id`。
- Key 的缓存 TTL 60 秒；撤销通过 pub/sub 主动驱逐。
- Redis 与 Postgres 都不可用：已缓存 Key 继续服务；未缓存 Key 返回 `503 auth_unavailable`。

### Playground Token

- 格式 `swy_pg_<payload>.<sig>`；Ed25519 签名。
- Claims：`tenant_id`、`user_id`、`scopes=["playground"]`、`exp`（5 分钟）、`jti`。
- 网关只验签，不查会话；控制面持私钥，网关持公钥。
- Playground 不暴露长期 API Key；用量记在租户与用户名下，`api_key_id` 为空。

## 限流与配额

### 限流

- 维度：RPM、TPM、并发。
- Redis 令牌桶/滑动窗口；Lua 脚本保证原子。
- Redis 故障：**fail-open**，记录 `ratelimit_degraded` 指标并告警；不因限流组件故障拒绝全部请求。
- 响应头：`x-ratelimit-*`；429 带 `retry-after`。

### 配额

```text
预估成本 = 输入 token 估算 × 输入价 + max_tokens × 输出价
预占：Redis HINCRBY tenant:<id>:quota reserved <cost>
请求结束：按实际 usage 结算，释放差额
```

- `max_tokens` 缺省时用模型的 `max_output_tokens` 上限，避免无界预占。
- Redis 故障：回源 Postgres 查询余额；仍不足则 `429 quota_exceeded`。
- 预占失败不调用上游；结算失败进入重试队列，不阻塞响应。
- 余额为负：拒绝新请求，允许已预占请求完成。

## 路由选择

### 输入

- 请求的 `model` 别名。
- 请求能力：是否带 `tools`、`response_format`、图片、超长上下文。
- Key 的模型白名单、租户计划、区域。
- 快照中的 `RoutePolicy` 与 target 健康状态。

### 规则

1. 按 `tenant_id` 找租户覆盖策略；没有则用平台默认。
2. 过滤不满足能力/上下文/白名单的 target。
3. 按 `priority` 升序；同优先级按 `weight` 加权随机。
4. 跳过冷却中的 target；全部冷却则返回 `503 no_available_target`。
5. 选中后记录 `route_decision`：候选、过滤原因、最终目标。

### 故障转移

```text
for target in orderedTargets:
    resp = callUpstream(target)
    if resp is success:
        commit(target)
        break
    if bytesWrittenToClient > 0:
        abort()               # 不能重放
    if retryable(resp.error):
        markFailure(target)
        continue
    return mappedError(resp)
```

- **首字节前**：连接失败、TLS 失败、非 2xx、响应头超时都可以换 target。
- **首字节后**：任何失败只能中断流，记录错误；绝不重放。
- 不可重试：401/403（凭据问题，标记 target 不可用并告警）、400（请求问题）、内容策略拒绝。
- 可重试：连接错误、408、429、500、502、503、504。
- 冷却：连续 N 次失败进入 cooldown；429 按 `retry-after`；恢复由半开探测决定。
- 每次回退写 `x-switchyard-fallback` 与日志；不把上游凭据/URL暴露给客户端。

## Provider 适配

```go
type ChatRequest struct {
    Model    string
    Stream   bool
    Body     map[string]json.RawMessage // 保留未知字段
    Messages []Message
    Tools    []Tool
}

type Adapter interface {
    Name() string
    BuildRequest(ctx context.Context, req ChatRequest, target Target) (*http.Request, error)
    MapError(status int, body []byte) error
}
```

- **P1 只做 OpenAI 兼容 Provider**：OpenAI、DeepSeek、Moonshot 等共用一套适配器，差异放在 Provider 配置（Base URL、认证头、能力标记）。
- Anthropic 适配器 P3 再做：把 Messages API 翻译成 OpenAI 语义，包括 usage 与工具调用。
- 适配器不解析响应正文；响应解析由旁路解析器负责。

## 透明转发与旁路解析

### 请求侧

网关需要替换 `model`、可能注入 `stream_options.include_usage`，所以请求体会被解析再序列化：

```go
var raw map[string]json.RawMessage
json.Unmarshal(body, &raw)
raw["model"] = json.RawMessage(`"` + target.UpstreamModel + `"`)
if target.SupportsStreamUsage && stream {
    raw["stream_options"] = json.RawMessage(`{"include_usage":true}`)
}
```

- 用 `map[string]json.RawMessage` 保留所有未知字段。
- 字段顺序可能变化；语义不变。
- 不接受租户指定 Base URL；target 由平台配置。

### 响应侧

```go
resp, err := upstream.Do(req)
// 先把状态码和响应头写给客户端
w.WriteHeader(resp.StatusCode)

tee := io.TeeReader(resp.Body, parser)
buf := make([]byte, 32*1024)
for {
    n, err := tee.Read(buf)
    if n > 0 {
        w.Write(buf[:n])
        flusher.Flush()
    }
    if err != nil { break }
}
```

- 客户端收到的字节与上游一致；网关不改写。
- `parser` 是增量 SSE 解析器：按行缓冲，处理 CRLF、注释行、多行 `data:`、`[DONE]`。
- 只提取：`usage`、`finish_reason`、可选的 tool-call `id/name/index`。
- 解析失败不影响转发；记录 `parser_error`，usage 退化为估算。
- 非流式：读取完整 JSON，转发前可解析 usage；响应体仍原样写回。

### SSE 解析要点

- 一个 `data:` JSON 可能跨多个读块；不能假设一次读完整事件。
- 行长度设上限（例如 1 MiB），超过则停止解析但继续转发。
- 忽略 `:` 开头的注释/心跳。
- `data: [DONE]` 结束；没有 `[DONE]` 但有非空 `finish_reason` 也视为结束。
- 工具调用参数分片按 `index` 累积；不重新编号。
- 解析器只读副本，不阻塞写客户端；解析耗时超过阈值时降级为「只计数、不解析」。

## Usage 与计量

### 来源优先级

1. 上游返回的 `usage`（`usage_source=provider`）。
2. 上游返回部分字段 + 网关估算（`mixed`）。
3. 完全估算（`estimated`）：按字符数/4 或模型 tokenizer；标估算。

### 事件

```json
{
  "request_id": "req_01J...",
  "tenant_id": "...",
  "api_key_id": "...",
  "model_alias": "swy-fast",
  "provider_model_id": "...",
  "route_policy_id": "...",
  "input_tokens": 28,
  "output_tokens": 31,
  "cached_tokens": 0,
  "usage_source": "provider",
  "price_version_id": "...",
  "cost_micros": 42,
  "status": "ok",
  "http_status": 200,
  "latency_ms": 1840,
  "ttft_ms": 420,
  "fallback_count": 0,
  "created_at": "2026-12-10T12:00:00Z"
}
```

### 投递

```text
正常：XADD usage:events → worker XREADGROUP → 幂等写 Postgres
Redis 挂：直接 INSERT usage_events（同步，慢但保账）
Postgres 也挂：写本地 JSONL spool（有界），恢复后重放
```

- 事件以 `request_id` 幂等；worker 用 `ON CONFLICT DO NOTHING`。
- 网关不为投递失败重试到阻塞客户端；投递在响应结束后异步进行。
- 客户端断开也要结算已产生的 token；标记 `status=client_aborted`。

## 错误映射

| 上游 | 网关 | 说明 |
|---|---|---|
| 400 | 400 `invalid_request_error` | 请求问题，不重试 |
| 401/403 | 502 `upstream_auth_error` | 平台凭据问题；告警并冷却 target |
| 404 | 503 `no_available_target` | 上游模型不存在；标记 target 不可用 |
| 408/504 | 504 `upstream_timeout` | 可重试（首字节前） |
| 429 | 429 `upstream_rate_limited` | 按 `retry-after` 冷却，可换 target |
| 500/502/503 | 502 `upstream_error` | 可重试（首字节前） |
| 内容策略拒绝 | 400 `content_policy_violation` | 不重试；透传安全提示 |

- 客户端错误消息不包含上游 URL、Key、堆栈。
- 保留上游 `request-id`（若有）到网关日志，不返回给客户端。
- 首字节后错误：记录 `stream_error`，客户端看到截断流；不能改 HTTP 状态码。

## 超时、取消与背压

| 参数 | 默认 | 说明 |
|---|---|---|
| `ReadHeaderTimeout` | 10s | 防慢速请求头 |
| `ResponseHeaderTimeout` | 60s | 上游首字节；推理模型可调高 |
| `IdleTimeout` | 120s | 上游两个 chunk 之间 |
| 客户端总超时 | 由客户端控制 | 网关不设整段总超时 |
| 请求体上限 | 10 MiB | 超限 413 |
| SSE 行上限 | 1 MiB | 超限停止旁路解析 |

- 客户端断开 → 入站 `context` 取消 → 上游请求取消 → 结算已产生 token。
- 客户端慢 → `Write` 阻塞 → 反压到上游；不无界缓冲。
- 网关不设置会截断长回答的 `WriteTimeout`；用空闲超时和连接管理替代。

## 故障矩阵

| 故障 | 行为 |
|---|---|
| Redis 挂 | 限流 fail-open + 告警；Key 缓存回源 PG；配额回源 PG；usage 直写 PG |
| Postgres 挂 | 内存快照继续；未缓存 Key 拒绝；usage 暂存 Redis，恢复重放 |
| 控制面挂 | 快照不变；新配置/新 Key 不可用；旧 Key 继续 |
| 单个 Provider 挂 | 冷却 + 故障转移；全挂则 503 |
| worker 挂 | Stream 积压；API 不受影响；告警 |
| 网关实例挂 | LB 摘除；其他实例继续；无本地状态丢失 |

## 指标

- `gateway_requests_total{model,status,route}`
- `gateway_request_duration_seconds` / `ttft_seconds`
- `gateway_upstream_errors_total{provider,status}`
- `gateway_fallback_total{from,to,reason}`
- `gateway_tokens_total{model,type}`
- `gateway_usage_events_total{state}`（queued/written/spooled/failed）
- `gateway_ratelimit_degraded_total`
- `gateway_active_streams`
- `gateway_config_version`

## P1 范围

- 一个 OpenAI 兼容 Provider；一个模型别名。
- API Key 鉴权；Redis 缓存（可先用 Postgres 直查）。
- 透明转发 + SSE 旁路解析；非流式也支持。
- usage 写 Postgres（P1 可先同步写，P3 换 Stream）。
- 请求日志元数据；无控制台。
- Docker Compose 一键起。

## 测试矩阵

| 场景 | 必须覆盖 |
|---|---|
| SSE 跨 chunk | 一个 JSON 被拆成多个读块；CRLF；注释行 |
| 工具调用 | 参数分片、`index` 稳定、缺 id/name |
| 截断流 | 无 `[DONE]`、`finish_reason=length` |
| 客户端断开 | 上游取消、usage 结算、日志状态 |
| 故障转移 | 首字节前 429/500；首字节后不重试 |
| 限流/配额 | Redis 正常、Redis 挂、余额不足 |
| 错误映射 | 上游 401/403/404/429/5xx |
| 透明性 | 响应字节与上游一致（除网关附加头） |

## 开放问题

- P1 是否直接引入 tokenizer，还是先用字符估算？（建议 P1 估算，P3 引入按模型的 tokenizer）
- 多模态请求的大小上限与超时怎么设？（P3）
- 是否支持请求级 `x-switchyard-route-hint`？（P4 评估，默认不暴露）
