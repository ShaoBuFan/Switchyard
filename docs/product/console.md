# 控制台设计

控制台是 Switchyard 的「网页 API 控制台」：用户在这里注册、建 Key、试模型、看用量、查账单。它是普通 Web 应用，不承担模型请求转发；Playground 的模型调用也走 `gateway`。

参考对象是 DeepSeek / OpenAI / 国内云厂商的 API 控制台，但范围更聚焦：不做消费级聊天，不做工单/发票之外的复杂企业流程。

## 信息架构

```text
公共站
├─ 首页
├─ 定价
├─ 文档
└─ 状态页

认证
├─ 登录
├─ 注册 / 邮箱验证
├─ 忘记密码
└─ 接受邀请

控制台（租户内）
├─ 概览 Overview
├─ Playground
├─ API Keys
├─ 模型与价格 Models
├─ 用量 Usage
├─ 账单 Billing
├─ 日志追踪 Logs
├─ 设置 Settings
│  ├─ 组织信息
│  ├─ 成员与角色
│  └─ 安全（会话、审计）
└─ Agent Studio（P4）

运营后台（平台运营方）
├─ 租户
├─ Provider / 凭据
├─ 模型 / 价格版本
├─ 路由策略
├─ 用量与收入
├─ 审计
└─ 系统健康
```

## 公共站

- **首页**：一句话定位、兼容 OpenAI 的代码示例、三个卖点（统一入口、可解释路由、透明计量）。
- **定价**：按模型列出输入/输出/缓存价格；注明价格版本与生效日期。
- **文档**：快速开始、API 参考、错误码、限流、迁移指南。
- **状态页**：Provider 健康、网关可用性、事件历史；数据来自 worker 的健康探测。

## 认证与首次进入

1. 邮箱 + 密码注册；发送验证邮件；未验证不能建 Key。
2. 验证后创建租户（组织名 + slug）；创建者是 `owner`。
3. 进入引导：选择默认模型 → 创建第一个 Key → 展示 curl / OpenAI SDK 示例。
4. 邀请成员：邮件邀请；角色 `admin` / `member` / `viewer`。

控制台使用 **HttpOnly + Secure + SameSite=Lax** 会话 Cookie；变更操作带 CSRF token。控制台不把长期 API Key 存进 localStorage。

## 页面

### 概览

- 时间范围：24h / 7d / 30d / 自定义。
- 指标：请求数、输入/输出 token、花费、错误率、p95 延迟、TTFT p95。
- 图表：请求趋势、按模型分布、按 Key 分布、错误 Top 5。
- 快速入口：创建 Key、打开 Playground、查看文档。
- 数据新鲜度标注「更新于 …」，正常 ≤ 5 分钟。

### Playground

- 模型选择（别名 + 能力标签 + 价格）。
- 参数：temperature、top_p、max_tokens、stream、tools（JSON 编辑）。
- 流式输出；显示首 token 延迟、总延迟、token、本次花费。
- 显示路由信息：`x-switchyard-route`、实际上游模型、是否发生故障转移。
- 支持保存为「示例」并生成对应代码片段。
- **不暴露长期 API Key**：控制台向 `control-api` 申请 5 分钟 Ed25519 短期 token，浏览器用该 token 调 `gateway`。

### API Keys

- 列表：名称、前缀、作用域、模型白名单、RPM/TPM/并发、最后使用、状态、过期时间。
- 创建：名称、作用域（`chat:write` / `models:read` / `embeddings:write`）、可选模型白名单、限额、过期时间。
- **创建后只展示一次**；提供复制与「我已保存」确认；关闭后只能看到前缀。
- 撤销：立即更新 Postgres 并发布 `apikey.revoked(prefix)`，网关驱逐缓存。
- 轮换：创建新 Key → 切换流量 → 撤销旧 Key；不做「原地重置」。

### 模型与价格

- 平台模型目录：别名、显示名、能力（chat / tools / json / vision / reasoning）、上下文窗口、最大输出、价格。
- 价格版本：当前生效版本、历史版本、生效时间；历史账单按旧版本解释。
- 可用性：Provider 健康、最近 24h 错误率、p95 延迟。
- 租户可见的模型由平台策略决定；租户不能自行添加 Provider。

### 用量

- 维度：时间、模型、Key、状态码、Provider。
- 指标：请求、输入/输出/缓存 token、花费、错误、p95、TTFT。
- 明细：请求 ID、时间、Key 前缀、模型别名、实际模型、路由、状态、token、花费、延迟。
- 导出 CSV（P3）。
- 默认只展示元数据；prompt/response 正文需要租户显式开启，且有保留期。

### 账单

- 余额、可用额度、预占金额、本月预计花费。
- 充值记录、消费流水、退款/调整。
- 账单周期、状态（草稿/已出账/已支付）、下载 PDF（P3 后期）。
- 账本可下钻到 usage 事件；金额显示到 6 位小数（micro-USD 展示）。
- P3 先支持运营方手动充值/调整；在线支付后接。

### 日志追踪

- 请求列表与详情：请求 ID、时间、租户、Key、模型、路由、Provider、状态码、延迟、TTFT、token、成本、错误码。
- 详情展示路由决策：候选 target、选择原因、失败重试、冷却状态。
- 正文默认关闭；开启后展示脱敏内容与保留期倒计时。
- 支持按请求 ID 搜索；支持从用量图表下钻。

### 设置

- 组织信息：名称、slug、默认模型、账单邮箱。
- 成员与角色：邀请、移除、改角色；`owner` 至少保留一个。
- 安全：活跃会话、退出所有设备、审计日志、IP 白名单（P4）。
- 通知：余额不足、错误率异常、Key 即将过期（P3）。

## 运营后台

| 模块 | 能力 |
|---|---|
| 租户 | 查看、冻结、调整额度、备注 |
| Provider | 新增/停用、Base URL、凭据轮换、健康状态 |
| 模型 | 别名、Provider 映射、能力、上下文、价格版本 |
| 路由 | 别名 → target、优先级/权重、条件、冷却参数 |
| 用量与收入 | 全平台请求、成本、收入、毛利、Top 租户 |
| 审计 | 管理操作、价格变更、凭据轮换、手动调账 |
| 系统健康 | 网关实例、Redis/Postgres、队列积压、Provider 探测 |

运营后台与租户控制台共用 `control-api`，但走独立的权限与路由前缀（`/admin`）；平台运营方不能通过租户接口越权读正文。

## 关键流程

```text
注册 → 验证邮箱 → 创建租户 → 创建 Key（只展示一次）
     → 复制 curl / SDK 示例 → 首次调用
     → 概览看到请求与 token → 用量下钻到请求
     → 余额不足 → 充值/联系运营方 → 账单对账
```

Playground：

```text
浏览器 → control-api: POST /api/v1/playground/token
       ← 5 分钟 Ed25519 token（tenant/user/scopes）
浏览器 → gateway: POST /v1/chat/completions
         Authorization: Bearer swy_pg_...
       ← SSE；响应头带 route / resolved model / usage
       → control-api 记一条 playground 审计（不含正文）
```

## 线框

概览：

```text
┌────────────────────────────────────────────────────────────────────┐
│ Switchyard        org: acme        ⌘K         docs   avatar        │
├──────────────┬─────────────────────────────────────────────────────┤
│ Overview     │  Overview                              Last 24h ▾  │
│ Playground   │  ┌────────────┐ ┌────────────┐ ┌────────────┐     │
│ API Keys     │  │ Requests   │ │ Tokens     │ │ Spend      │     │
│ Models       │  │ 12,480     │ │ 8.2M       │ │ $18.40     │     │
│ Usage        │  └────────────┘ └────────────┘ └────────────┘     │
│ Billing      │  ┌──────────────────────────────────────────────┐  │
│ Logs         │  │ Requests over time                          │  │
│ Settings     │  │ ▁▂▃▅▆▇█▇▆▅▃▂▁                              │  │
│              │  └──────────────────────────────────────────────┘  │
│              │  Top models        Errors        Latency p95     │
└──────────────┴─────────────────────────────────────────────────────┘
```

API Keys：

```text
API Keys                                             [ Create key ]
┌──────────────────────────────────────────────────────────────────┐
│ Name        Key           Scopes       Last used    Status       │
│ prod-app    sk-swy-7f…    chat:write   2 min ago    Active       │
│ local-dev   sk-swy-3a…    chat:write   3 days ago   Active       │
└──────────────────────────────────────────────────────────────────┘

Create key
  Name:        [ prod-app                    ]
  Scopes:      [x] chat:write  [ ] models:read
  Models:      [ all ▾ ]
  Limits:      RPM [ 600 ]  TPM [ 200000 ]  Concurrency [ 20 ]
  Expires:     [ never ▾ ]
  [ Create ]

  ┌──────────────────────────────────────────────────────────────┐
  │ sk-swy-9f2c...  （只显示这一次）                    [ Copy ]  │
  │ 关闭后无法再次查看；请存入你的 secret manager。              │
  └──────────────────────────────────────────────────────────────┘
```

## UX 规则

1. **Key 只展示一次**；关闭弹窗后不可恢复，只能重建。
2. **错误可解释**：每条错误带 `request_id`、错误码、可操作建议；不展示上游原始错误里的凭据或内部 URL。
3. **金额与单位明确**：token、USD、micro-USD 不混用；图表注明聚合口径。
4. **空状态给出下一步**：没有 Key → 创建；没有请求 → 看快速开始。
5. **危险操作二次确认**：撤销 Key、冻结租户、调账、改价格。
6. **Playground 显示真实路由**：用户能看到实际模型、是否回退、花了多少。
7. **数据延迟可见**：用量页显示「更新于」，避免用户以为实时。
8. **移动端可用但不优先**：控制台以桌面为主；P2 不做原生 App。

## 阶段范围

| 阶段 | 页面 |
|---|---|
| P2 | 登录/注册、概览、API Keys、模型与价格、Playground、基础用量 |
| P3 | 账单、日志追踪、成员与设置、运营后台、导出 |
| P4 | Agent Studio、会话/运行详情、工具调用追踪 |
| P5 | 评测结果、路由质量看板 |
