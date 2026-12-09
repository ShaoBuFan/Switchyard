# API 契约

对外 API 以 **OpenAI Chat Completions** 为基线：现有 OpenAI SDK 只需要改 `base_url` 和 `api_key`。Switchyard 的原生能力通过响应头和少量可选字段暴露，不破坏标准客户端。

## 基线与兼容性

- Base URL：`https://api.switchyard.dev/v1`
- 认证：`Authorization: Bearer sk-swy-...`
- 内容类型：`application/json`；流式为 `text/event-stream`
- 字符集：UTF-8
- 时间：Unix 秒（与 OpenAI 一致）
- 版本：路径 `/v1`；向后兼容的新增字段不升版本

## 端点

| 方法 | 路径 | 阶段 | 说明 |
|---|---|---|---|
| POST | `/v1/chat/completions` | P1 | 对话补全，支持流式与工具调用 |
| GET | `/v1/models` | P1 | 可用模型别名与能力 |
| POST | `/v1/embeddings` | P3 | 文本向量 |
| GET | `/healthz` | P1 | 进程存活 |
| GET | `/readyz` | P1 | 配置快照与依赖就绪 |
| GET | `/metrics` | P1 | Prometheus 指标，仅内网 |

## Chat Completions

### 请求

```json
{
  "model": "swy-fast",
  "messages": [
    {"role": "system", "content": "You are a concise assistant."},
    {"role": "user", "content": "Explain KV cache in two sentences."}
  ],
  "stream": true,
  "stream_options": {"include_usage": true},
  "temperature": 0.7,
  "top_p": 1,
  "max_tokens": 512,
  "tools": [
    {
      "type": "function",
      "function": {
        "name": "get_weather",
        "description": "Get current weather for a city",
        "parameters": {
          "type": "object",
          "properties": {"city": {"type": "string"}},
          "required": ["city"]
        }
      }
    }
  ],
  "tool_choice": "auto"
}
```

字段说明：

| 字段 | 必填 | 说明 |
|---|---|---|
| `model` | 是 | Switchyard 模型别名，不是上游模型名 |
| `messages` | 是 | OpenAI 消息数组；`tool_call_id` 必须成对 |
| `stream` | 否 | 默认 `false`；`true` 返回 SSE |
| `stream_options.include_usage` | 否 | 网关在 Provider 支持时会自动补上 |
| `tools` / `tool_choice` | 否 | 原样透传给上游；网关不改写 schema |
| `max_tokens` | 否 | 用于配额预占；缺省时用模型默认上限 |
| 其他 OpenAI 字段 | 否 | 原样透传；未知字段保留 |

**请求侧透明性**：网关会解析 JSON 以替换 `model`、可选注入 `stream_options`，但用 `map[string]json.RawMessage` 保留所有未知字段，再序列化。语义不变，字段顺序可能变化。

### 非流式响应

```json
{
  "id": "chatcmpl-9f2c...",
  "object": "chat.completion",
  "created": 1765400000,
  "model": "swy-fast",
  "choices": [
    {
      "index": 0,
      "message": {
        "role": "assistant",
        "content": "KV cache stores past key/value tensors so decoding does not recompute them. It trades memory for lower latency."
      },
      "finish_reason": "stop"
    }
  ],
  "usage": {
    "prompt_tokens": 28,
    "completion_tokens": 31,
    "total_tokens": 59
  }
}
```

- `model` 返回请求的别名，保持稳定；实际使用的上游模型在 `x-switchyard-model` 响应头。
- `usage` 可能来自上游或估算；响应头 `x-switchyard-usage` 标注来源。

### 流式响应（SSE）

```text
data: {"id":"chatcmpl-9f2c...","object":"chat.completion.chunk","created":1765400000,"model":"swy-fast","choices":[{"index":0,"delta":{"role":"assistant","content":""},"finish_reason":null}]}

data: {"id":"chatcmpl-9f2c...","object":"chat.completion.chunk","created":1765400000,"model":"swy-fast","choices":[{"index":0,"delta":{"content":"KV"},"finish_reason":null}]}

data: {"id":"chatcmpl-9f2c...","object":"chat.completion.chunk","created":1765400000,"model":"swy-fast","choices":[{"index":0,"delta":{"content":" cache"},"finish_reason":null}]}

data: {"id":"chatcmpl-9f2c...","object":"chat.completion.chunk","created":1765400000,"model":"swy-fast","choices":[{"index":0,"delta":{},"finish_reason":"stop"}],"usage":{"prompt_tokens":28,"completion_tokens":31,"total_tokens":59}}

data: [DONE]
```

规则：

1. 每个事件一行 `data:`；网关不合并、不重排。
2. 以 `data: [DONE]` 或非空 `finish_reason` 结束。
3. `finish_reason: "length"` 表示截断；其余值按 `stop` 处理。
4. 上游的 `reasoning_content`、未知字段原样透传。
5. 网关可能在上游不支持 usage 时省略最终 usage；客户端应容忍。

### 工具调用流式分片

工具调用参数会分片到达，`index` 在同一流内稳定：

```text
data: {"choices":[{"index":0,"delta":{"tool_calls":[{"index":0,"id":"call_abc","type":"function","function":{"name":"get_weather","arguments":""}}]},"finish_reason":null}]}

data: {"choices":[{"index":0,"delta":{"tool_calls":[{"index":0,"function":{"arguments":"{\"city\":"}}]},"finish_reason":null}]}

data: {"choices":[{"index":0,"delta":{"tool_calls":[{"index":0,"function":{"arguments":"\"Beijing\"}"}}]},"finish_reason":null}]}

data: {"choices":[{"index":0,"delta":{},"finish_reason":"tool_calls"}]}

data: [DONE]
```

网关不重新编号、不合并、不丢弃空参数；客户端负责拼接与解析。

## Models

```http
GET /v1/models
Authorization: Bearer sk-swy-...
```

```json
{
  "object": "list",
  "data": [
    {
      "id": "swy-fast",
      "object": "model",
      "created": 1765400000,
      "owned_by": "switchyard",
      "x_switchyard": {
        "display_name": "Switchyard Fast",
        "context_window": 128000,
        "max_output_tokens": 8192,
        "capabilities": ["chat", "tools", "json"],
        "pricing": {
          "currency": "USD",
          "input_per_mtok": 0.27,
          "output_per_mtok": 1.10,
          "cached_input_per_mtok": 0.07,
          "version": "2026-12-01"
        }
      }
    }
  ]
}
```

- 只返回当前租户可用的别名。
- `x_switchyard` 是扩展字段；标准 OpenAI 客户端会忽略。
- 价格是展示值；账单以请求时的 `price_version` 为准。

## Embeddings（P3）

```http
POST /v1/embeddings
```

请求与响应遵循 OpenAI 格式；`model` 为向量模型别名。P3 再实现，P1/P2 返回 `404 model_not_found` 或 `501`。

## 错误

统一格式：

```json
{
  "error": {
    "message": "Model 'swy-unknown' does not exist or is not available to this key.",
    "type": "invalid_request_error",
    "param": "model",
    "code": "model_not_found"
  },
  "request_id": "req_01J..."
}
```

| HTTP | `type` | 典型 `code` | 场景 |
|---|---|---|---|
| 400 | `invalid_request_error` | `invalid_json` / `invalid_param` | 请求体不合法 |
| 401 | `authentication_error` | `invalid_api_key` | Key 缺失/错误/已撤销 |
| 403 | `permission_error` | `model_not_allowed` / `scope_denied` | Key 无权用该模型/端点 |
| 404 | `invalid_request_error` | `model_not_found` | 别名不存在 |
| 409 | `conflict_error` | `idempotency_conflict` | 同一幂等键不同请求体 |
| 413 | `invalid_request_error` | `payload_too_large` | 超过请求体上限 |
| 429 | `rate_limit_error` | `rate_limit_exceeded` / `quota_exceeded` | 限流或余额不足 |
| 500 | `server_error` | `internal_error` | 网关内部错误 |
| 502 | `upstream_error` | `upstream_bad_response` | 上游返回不可解析内容 |
| 503 | `server_error` | `no_available_target` | 所有 target 不可用 |
| 504 | `upstream_error` | `upstream_timeout` | 上游超时 |

约束：

- 不向上游透传原始错误中的凭据、内部 URL、堆栈。
- 每个错误都带 `request_id`；客服与日志用它定位。
- 流式请求在首字节前失败，返回上述 JSON 错误；首字节后失败，只能中断流并在日志记录，不能再改状态码。

## 限流与配额

响应头（每个请求）：

```text
x-ratelimit-limit-requests: 600
x-ratelimit-remaining-requests: 598
x-ratelimit-reset-requests: 12s
x-ratelimit-limit-tokens: 200000
x-ratelimit-remaining-tokens: 198420
x-ratelimit-reset-tokens: 12s
retry-after: 12
```

- 维度：RPM、TPM（输入+输出）、并发。
- `429` 时优先返回 `retry-after`；`quota_exceeded` 不返回 `retry-after`，提示充值。
- 限流 Redis 故障时 fail-open 并告警；配额回源 Postgres，余额不足仍拒绝。

## 原生响应头

| 头 | 说明 |
|---|---|
| `x-switchyard-request-id` | 请求唯一 ID，可用于日志检索 |
| `x-switchyard-model` | 实际上游模型名（例：`deepseek-chat`） |
| `x-switchyard-route` | 路由决策 ID 或策略名（例：`fast-primary`） |
| `x-switchyard-usage` | `input=28;output=31;cached=0;source=provider` |
| `x-switchyard-fallback` | 发生故障转移时为目标序号，否则省略 |

这些头是**附加信息**，不改变 OpenAI 响应体；标准 SDK 会忽略。

## 幂等

- 非流式 `POST /v1/chat/completions` 支持 `Idempotency-Key`。
- 同一租户 + Key + 幂等键，24 小时内返回首次响应；请求体不同返回 `409 idempotency_conflict`。
- 流式请求不支持幂等重放（避免重复内容）；客户端应使用 `request_id` 做业务去重。

## 版本与弃用

- `/v1` 内只做向后兼容的新增；删除/改语义需要 `/v2`。
- 弃用字段至少提前 6 个月公告，并在响应头 `x-switchyard-deprecation` 标注。
- 模型别名可以切换上游实现；需要固定上游时使用带版本后缀的别名（例：`swy-fast@2026-12`，P3 起）。

## 示例

curl：

```bash
curl https://api.switchyard.dev/v1/chat/completions \
  -H "Authorization: Bearer $SWITCHYARD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "swy-fast",
    "stream": true,
    "messages": [{"role": "user", "content": "hello"}]
  }'
```

OpenAI Python SDK：

```python
from openai import OpenAI

client = OpenAI(
    base_url="https://api.switchyard.dev/v1",
    api_key="sk-swy-...",
)

stream = client.chat.completions.create(
    model="swy-fast",
    messages=[{"role": "user", "content": "hello"}],
    stream=True,
)
for chunk in stream:
    print(chunk.choices[0].delta.content or "", end="")
```

## 兼容性注意

- 标准 OpenAI 客户端会忽略 `x_switchyard` 与原生响应头。
- 不支持 `n > 1`（P1）；返回 `400 invalid_param`。
- 不支持租户自定义上游 Base URL；Provider 由平台配置。
- `reasoning_content` 是否回传取决于上游；网关不主动删除。
- 工具调用参数最终必须是合法 JSON 对象；解析失败由客户端处理，网关不改写。
