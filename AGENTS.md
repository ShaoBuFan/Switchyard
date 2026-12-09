# AGENTS.md

本文件是 Switchyard 的工作约定，供人和 AI agent 共同遵守。

**文档语言以中文为主，代码标识符用英文。** 如果 README、旧文档与本文件冲突，以本文件为准。

---

## 0. 项目定位

Switchyard 是一个**生产级、多租户、面向云部署**的 AI 平台，不是学习型 Demo。

它连接两侧：

- 训练基础：[`machine_learning`](https://github.com/ShaoBuFan/machine_learning)
- Agent harness：[`Herald`](https://github.com/ShaoBuFan/Herald)

平台本身负责：模型注册、OpenAI 兼容网关、路由、限流、配额、计量计费、控制台，以及后续的托管 Agent 运行时。

**范围之外：** 从零训练模型、GPU 推理集群、消费级聊天应用。

---

## 1. 当前阶段与 AI 协作边界

当前是 **P0：顶层设计**。仓库只允许文档、ADR、图表和调研，不允许业务代码。

| 事项 | 人可以 | AI 可以 | AI 不可以 |
|---|---|---|---|
| 产品定位、范围 | 决定 | 提建议、整理取舍 | 替用户拍板 |
| 架构决策 | 决定 | 写方案、列备选、指出代价 | 把未确认的方案写成既成事实 |
| 调研 | 定方向 | 查官方来源、标置信度、给链接 | 编造厂商栈或来源 |
| 文档 | review | 起草、校对、补链接 | 删除用户的反对意见 |
| 代码（P1 起） | 定边界、review | 脚手架、测试替身、工具链 | 未经确认改核心设计 |

P1 起，涉及协议、路由、计量、认证的核心逻辑必须先有 ADR 或设计段落，再写代码。

---

## 2. 文档规范

1. **正文中文，标识符英文。** 文件名用小写英文 + 连字符，例如 `data-plane.md`。
2. **决策记录**放在 `docs/decisions/`，编号 `NNNN-kebab.md`，沿用 `0000-template.md` 的结构：问题、备选、结论、代价、重新考虑的条件。
3. **事实与推断分开。** 厂商架构、性能数字、协议行为必须给出来源；推断标 `INFERRED`，未知标 `UNKNOWN`。
4. **相对链接**优先；跨仓库用完整 GitHub URL。
5. **图**用 Mermaid 或 ASCII；Mermaid 代码块必须闭合，节点文本避免未转义的括号。
6. **不写空话。** 每份文档至少回答一个可执行的问题：边界在哪、数据谁写、失败怎么办、怎么验收。
7. **数字要可复现。** 性能、价格、限额都写单位和测量条件，不写「应该差不多」。

---

## 3. 未来代码规范（P1 起生效）

### 3.1 Go

- Go 1.24+；一个 module，三个 `cmd/`。
- **标准库优先**；只引入必要依赖：`chi`（路由）、`pgx`（Postgres）、`go-redis`（Redis）、`goose`（迁移）。
- 不用 ORM，不引重型框架；SQL 显式写，查询放在领域包内。
- `cmd/` 只做组装和启动；业务逻辑在 `internal/`。
- 函数第一个参数是 `ctx context.Context`（有 I/O 时）；错误用 `%w` 包装；不要用 panic 处理可预期错误。
- 并发出错要能取消：所有上游请求、数据库查询、Redis 操作都接 `context`。
- 测试用标准库 `testing` + `httptest`；表驱动；不依赖真实网络。
- 网关与用量解析必须有：分片 SSE、截断流、客户端断开、上游 429/5xx 的测试。

### 3.2 React

- React 19 + Vite + TypeScript（`strict`）+ Ant Design 5 + TanStack Query + React Router。
- 控制台是 SPA；不做 SSR；公开站点以后单独处理。
- 按领域组织 `features/`，不按「components/hooks/utils」堆文件。
- API 调用集中在 `api/`；错误、加载、空状态必须显式处理。
- 不在前端保存长期 API Key；Playground 用短期 token。

### 3.3 SQL 与数据

- Postgres 16+；迁移用 goose，只前进，不修改已发布迁移。
- 金额用整数最小单位（micro-USD），不用浮点。
- 时间统一 UTC；数据库存 `timestamptz`。
- 每张租户表都有 `tenant_id`；一张表只有一个 writer（见 `docs/architecture/data-model.md`）。
- 破坏性迁移用 expand → migrate → contract，至少跨一个版本。

---

## 4. 目录与命名

```text
server/
  cmd/{control-api,gateway,worker}/main.go
  internal/{auth,tenant,catalog,routing,gateway,provider,billing,usage,audit,platform}/
  migrations/
web/
  src/{pages,features,api,components}/
deploy/
docs/
```

- Go 包名短、小写、单数；避免 `utils`、`common`、`helpers` 这类无边界包。
- React 组件 PascalCase；hooks `useXxx`；文件名与导出组件一致。
- 数据库表用复数蛇形：`api_keys`、`usage_events`、`ledger_entries`。

---

## 5. 验证清单

文档改动：

- [ ] 相对链接全部可解析
- [ ] Mermaid 代码块成对闭合
- [ ] 厂商结论有来源或置信度标注
- [ ] 不含 `.env`、真实密钥、个人令牌

代码改动（P1 起）：

- [ ] `go test ./...`
- [ ] `go vet ./...`
- [ ] `pnpm typecheck && pnpm test`
- [ ] 网关依赖检查：`go list -deps ./cmd/gateway | grep internal/control` 为空
- [ ] 控制面依赖检查：`go list -deps ./cmd/control-api | grep internal/gateway` 为空
- [ ] 新增环境变量同步到 `.env.example`
- [ ] 迁移可回滚或有明确的向前修复方案

---

## 6. 安全与密钥

- 只提交 `.env.example`；`.env`、`*.pem`、`*.key` 一律忽略。
- API Key 只存哈希 + 前缀；日志不打印完整 Key、Authorization 头、Provider 凭据。
- Provider Base URL 只能由平台管理员配置；不接受租户传入，避免 SSRF。
- 请求体默认不落库；开启日志必须是租户显式选择，并做脱敏与保留期。
- 生产密钥放 secret manager 或部署平台的环境变量，不进镜像、不进仓库。
- 发现密钥泄漏：先吊销、再轮换、再审计，不要只删提交。

---

## 7. Git 与 PR

- 提交信息用 Conventional Commits：`docs:`、`feat:`、`fix:`、`refactor:`、`test:`、`chore:`；正文写「为什么」，不写文件清单。
- 主分支 `main` 受保护；功能分支 `feat/*`、`fix/*`、`docs/*`。
- 合并用 merge commit，不 squash；PR 说明写清「改了什么、为什么、怎么验证」。
- 不擅自 force push、不擅自改历史、不擅自删除分支。
- P0 的初始提交由用户授权；后续提交前先确认。

---

## 8. 环境

P0 只需要能读写 Markdown 和运行校验脚本。

P1 起：

| 项 | 值 |
|---|---|
| Go | 1.24+ |
| Node | 22+ |
| 包管理 | pnpm |
| 容器 | Docker + Docker Compose |
| 数据库 | Postgres 16+ |
| 缓存 | Redis 7+ |

模型评测/实验如果用到 `machine_learning` 的 `ml` conda 环境，按那个仓库的 `AGENTS.md` 执行；不要把平台依赖装进 `ml`。

---

## 9. 给 AI agent 的工作流

1. 先读本文件、`README.md`、`docs/README.md`，再读与任务相关的文档。
2. 改文档前先搜索是否已有同一决策，避免写出第二套说法。
3. 引用厂商架构时，优先官方工程博客、官方文档、仓库 manifest；二手检测站只作辅助。
4. 不确定的事实标 `UNKNOWN`，不要补一个「看起来合理」的答案。
5. 改完跑第 5 节的验证清单；报告实际结果，不编造测试通过。
6. P0 阶段不写代码；如果用户要求提前实现，先确认范围与验收标准。
