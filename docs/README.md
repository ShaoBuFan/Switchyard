# 文档地图

Switchyard 目前处于 **P0：顶层设计**。这里的文档描述目标系统，而不是已经实现的系统。

## 阅读顺序

1. [`../README.md`](../README.md)：愿景、三件事、产品面、架构总览
2. [`product/README.md`](product/README.md)：定位与角色
3. [`architecture/overview.md`](architecture/overview.md)：三个进程、信任边界、请求生命周期
4. [`architecture/data-plane.md`](architecture/data-plane.md) / [`architecture/control-plane.md`](architecture/control-plane.md)：两条主链路
5. [`architecture/data-model.md`](architecture/data-model.md)：实体、不变量、RLS
6. [`architecture/deployment.md`](architecture/deployment.md) / [`architecture/security.md`](architecture/security.md)：上云与威胁模型
7. [`tracks/`](tracks/)：模型学习、平台构建、Agent 构建三条轨道
8. [`roadmap.md`](roadmap.md)：P0–P5 的验收标准
9. [`decisions/`](decisions/)：每个关键选择的备选、代价与重考虑条件
10. [`research/vendor-stacks.md`](research/vendor-stacks.md)：厂商架构调研与证据

## 目录

| 文档 | 内容 | 状态 |
|---|---|---|
| [`glossary.md`](glossary.md) | 术语统一 | v0.1 |
| [`product/README.md`](product/README.md) | 定位、角色、核心价值 | v0.1 |
| [`product/console.md`](product/console.md) | DeepSeek 式控制台信息架构与关键流程 | v0.1 |
| [`product/api.md`](product/api.md) | OpenAI 兼容 API 契约 | v0.1 |
| [`architecture/overview.md`](architecture/overview.md) | 分层、三进程、请求生命周期 | v0.1 |
| [`architecture/control-plane.md`](architecture/control-plane.md) | 租户、密钥、模型、路由、账单、审计 | v0.1 |
| [`architecture/data-plane.md`](architecture/data-plane.md) | 鉴权、限流、配额、路由、透明转发、usage | v0.1 |
| [`architecture/data-model.md`](architecture/data-model.md) | 核心实体、不变量、RLS、分区与保留 | v0.1 |
| [`architecture/deployment.md`](architecture/deployment.md) | Compose 拓扑、云无关部署、备份、伸缩、SLO | v0.1 |
| [`architecture/security.md`](architecture/security.md) | 威胁模型与控制 | v0.1 |
| [`tracks/models.md`](tracks/models.md) | 模型学习轨道：能力注册、token、评测 | v0.1 |
| [`tracks/platform.md`](tracks/platform.md) | 平台构建轨道：模块与阶段 | v0.1 |
| [`tracks/agents.md`](tracks/agents.md) | Agent 构建轨道：托管运行时、工具、追踪 | v0.1 |
| [`roadmap.md`](roadmap.md) | P0–P5 路线图与验收 | v0.1 |
| [`decisions/`](decisions/) | ADR：技术栈、平面拆分、配置传播、转发、租户、计费 | v0.1 |
| [`research/vendor-stacks.md`](research/vendor-stacks.md) | 国际/国内/开源三组调研，含置信度与来源 | v0.1 |

## 状态约定

- **v0.1**：设计草案，已通过作者评审，可据此进入 P1。
- **已接受**：ADR 的结论已被采纳；改动需要新的 ADR。
- **待定**：文档中明确标出的开放问题，不在 P0 阻塞范围内。

## 写作约定

- 正文中文，标识符英文。
- 事实必须可追溯；推断标 `INFERRED`，未知标 `UNKNOWN`。
- 每份架构文档都要回答：边界在哪、谁写哪张表、失败怎么办、怎么验收。
- 跨文档引用用相对链接；跨仓库用完整 URL。
