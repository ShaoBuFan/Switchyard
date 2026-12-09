# 0001. 技术栈：React + Go

- 日期：2026-12-10
- 状态：已接受
- 相关模块：`web/`、`server/`、`deploy/`
- 相关调研：[厂商架构调研](../research/vendor-stacks.md)

## 问题

Switchyard 是面向云部署的多租户 AI 平台，需要一个能长期维护的技术栈，满足：

- 类似 DeepSeek 的网页 API 控制台；
- OpenAI 兼容网关，处理 SSE 长连接、工具调用分片；
- 多租户控制面、计量、账单；
- 单人/小团队维护，云厂商无关；
- 作者熟悉 React，没有 Go 经验，但愿意学。

约束：不引入需要重型运维的组件；首版能在一台云主机上用 Docker Compose 跑起来。

## 考虑过的方案

### A. React + Go（选中）

**做法**：

- Web：React 19 + Vite + TypeScript + Ant Design 5 + TanStack Query。
- Server：Go 1.24+，`net/http` + chi + pgx + go-redis + goose。
- 三个进程：`control-api`、`gateway`、`worker`；一个 Go module。
- Postgres + Redis；Docker Compose + Caddy。

**优点**：

- React 是控制台的主流选择；调研中国际/国内/开源三组都成立。
- Go 是开源 AI 网关数据面的主流（one-api、new-api、Higress、Envoy AI Gateway）；SSE/并发/单二进制部署合适。
- 控制面与数据面同一后端语言，单人维护成本低。
- 标准库足够撑起网关，不需要重型框架；学习曲线可控。
- 单二进制部署，云厂商无关。

**代价**：

- 作者需要学 Go；错误处理、`context`、包边界需要时间。
- 不用 ORM，SQL 与迁移要手写；对 CRUD 速度有影响。
- SSE 旁路解析、故障转移要自己实现，没有现成框架。
- 控制台是 SPA，没有 SSR；公开站点以后要另做。

### B. React + Spring Boot 控制面 + Go 网关

**做法**：控制台/控制面用 Spring Boot 3 + Java 21；数据面用 Go。

**优点**：

- 控制面生态成熟（Spring Security、JPA、Batch）；作者若熟悉 Java 会更快。
- 数据面仍享受 Go 的并发/部署优势。
- 更接近国内云厂商/企业控制台的实际形态。

**代价**：

- 两门后端语言、两套构建/部署/测试；单人维护成本高。
- 控制面与网关的共享类型/契约需要额外同步。
- P1 的网关仍然要学 Go，Spring 的熟悉度只在 P2 之后才发挥作用。

### C. 全 TypeScript（Next.js + Fastify）

**做法**：Next.js 控制台 + Fastify 网关；Postgres/Redis。

**优点**：

- 单语言、单人全栈效率最高；与 Herald 同栈。
- Node 的 SSE 生态成熟；Vercel/OpenRouter/Portkey 都是类似路线。
- 前端与 BFF 共享类型。

**代价**：

- 放弃作者的 Java/React 既有优势（如果 Java 是优势）。
- 高并发流式代理需要更多调优；CPU 侧不如 Go。
- 与 `machine_learning` 的 Python 生态割裂；模型实验仍需 Python。

### D. Python / FastAPI

**做法**：FastAPI 同时做控制面与网关；React 控制台。

**优点**：

- 与 `machine_learning` 同栈；AI 生态、tokenizer、评测最丰富。
- LiteLLM 验证了 Python 网关的生产可行性。
- 开发速度快。

**代价**：

- 高并发 SSE 代理与内存占用弱于 Go；需要更多进程/调优。
- 类型与并发安全不如 Go；大型控制面维护成本上升。
- 部署体积/冷启动不如单二进制。

## 结论

选 **A：React + Go**。

决定性理由：

1. 控制台用 React 是共识，不需要讨论。
2. 数据面用 Go 是开源 AI 网关的主流，且与「单二进制、云无关、SSE 并发」匹配。
3. 一个后端语言比「Spring Boot 控制面 + Go 网关」更适合单人维护。
4. Go 的学习成本可以通过「stdlib + 少量库 + 小闭环」控制，不需要一上来学框架。

## 代价

- P1 会比用 Spring Boot/Python 慢；这是学习成本，不是架构成本。
- 需要手写 SQL、迁移、SSE 解析；换来的是可读、可控、可拆。
- 没有 SSR；控制台是 SPA，公开站点以后单独处理。
- 如果未来团队以 Java 为主，控制面可能需要重写或拆分；ADR 重新评估。

## 重新考虑的条件

- Go 的实现速度连续两个阶段显著低于预期，且成为交付瓶颈。
- 团队扩充为以 Java/Spring 为主的团队，控制面维护成本超过收益。
- 控制台需要强 SEO/SSR，且公开站与控制台合并。
- 网关吞吐/延迟遇到 Go 难以解决的瓶颈（再评估 Rust/Envoy）。
- 需要深度集成 Java 生态（如企业 SSO、规则引擎）且成本低于重写。
