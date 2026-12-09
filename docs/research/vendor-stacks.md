# 厂商架构调研

- 日期：2026-12-10
- 目的：为 Switchyard 的技术选型与架构提供可追溯的外部证据
- 结论摘要：**控制台 React 主导；控制面语言因组织而异；数据面 Go/Rust/Node/Envoy 并存；共同点是控制面/数据面分离。**

## 方法与置信度

证据来源按优先级：

1. **官方工程博客/官方文档**：厂商自己披露的架构、迁移、性能数字。
2. **公开仓库 manifest**：`go.mod`、`package.json`、`pyproject.toml`、目录结构。
3. **可观察产物**：HTTP 响应头、前端构建产物、公开控制台页面。
4. **招聘 JD/技术分享**：反映技术栈意图，不等于已部署现实。
5. **第三方检测**：BuiltWith/Wappazzer/urlscan 等，仅作辅助。

置信度标注：

| 标记 | 含义 |
|---|---|
| `CONFIRMED` | 官方明确说明，或仓库 manifest 可直接证明 |
| `OBSERVABLE` | 响应头/构建产物/公开文档可观察，但可能被 CDN/WAF 掩盖 |
| `INFERRED` | 招聘 JD、技术分享、第三方检测推断 |
| `UNKNOWN` | 没有公开证据，不猜 |

**重要局限**：

- 绝大多数厂商不公开完整后端拓扑；本文只写有证据的部分。
- 国内部分结论通过 `api.hackertarget.com/httpheaders` 抓取响应头；CDN/WAF 会改写/掩盖源站，`acw_tc` 等头也可能出现在非阿里云域名。
- 招聘 JD 说明「团队用什么」，不说明「生产怎么部署」。
- 厂商架构会变化；本文是 2026-12 的快照。

## 国际厂商

| 厂商 | 前端 | 控制面 | 数据面 | 存储/基础设施 | 置信度 | 来源 |
|---|---|---|---|---|---|---|
| **OpenAI Platform** | React/TS；openai.com 用 Next.js | 未公开；存储服务 Python→Rust | Azure K8s；Istio/Envoy 用于内部负载均衡（非公开 API 边缘的证明） | Cosmos DB、Blob、Prometheus/Grafana；Azure | O / C-I | [1][2] |
| **Anthropic Console** | Next.js/React（`_next/static`） | 未公开；API server 与推理 server 分离 | **Messages API 已从 Python 迁到 Rust**（2026-11）；Trainium/GPU/TPU | 多云端硬件；具体存储未公开 | O / C | [3][4] |
| **Google AI Studio / Vertex** | AI Studio 被第三方检测为 Angular；Vertex 在 Angular 系 Cloud Console 内 | Google 内部 Cloud API；未公开 | Google Front End + TPU/GPU；内部未公开 | Cloud Storage/BigQuery/Spanner | I / U | [10] |
| **AWS Bedrock** | React + Cloudscape Design System | `bedrock` 控制面（模型/资源管理） | `bedrock-runtime` 数据面（InvokeModel/Converse/流式） | S3、OpenSearch/Aurora、CloudWatch；AWS 区域 | C / C | [8][9] |
| **Azure AI Foundry** | React/Fluent UI（推断） | Azure Resource Manager（ARM） | Azure OpenAI 推理前端；APIM AI Gateway 是客户可选配置 | Azure Storage/Cosmos；Azure 区域 | I / C / I | [11] |
| **xAI** | Next.js/Turbopack，Vercel + Cloudflare | 未公开 | 后端大量 Rust（JD 推断）；K8s、多区域推理 | PostgreSQL、ClickHouse、MongoDB（JD 推断）；自有 GPU | O / I | x.ai/careers |
| **Mistral** | Next.js | 未公开；Node/Python 服务（JD） | 多云端 K8s：AKS + GKE；优化版 vLLM | Terraform/Helm/Flux；GPU 自动扩缩 | O/I / C | [6] |
| **Cohere** | Next.js/React（JD 推断） | Python/Go 服务（JD 推断） | 自有推理；Model Vault 专用 GPU | PostgreSQL、Redis | I / I / C | docs.cohere.com |
| **Groq** | Next.js + Cloudflare | 未公开 | GroqCloud 自有 LPU 硬件 | 自有数据中心 | O / U / C | urlscan |
| **Together AI** | 未直接观察 | Kubernetes 控制面（官方文档） | 裸金属 GPU、InfiniBand；队列/自动扩缩 | 持久卷 + 本地 NVMe | U / C / C | [7] |
| **Fireworks** | Next.js/Vercel（`app.fireworks.ai` CNAME） | 明确区分控制面/数据面 API | FireAttention CUDA、连续批处理、PD 分离、多 LoRA | GPU 集群 | O / C | fireworks.ai/blog |
| **OpenRouter** | Next.js（推断） | 未公开 | **Cloudflare Workers 边缘路由/缓存** | 未公开 | I / U / C | [5] |
| **Vercel AI Gateway** | Next.js | Node.js/Next.js 应用，跑在 Vercel | **Fluid compute**；每区域 Redis 配额；provider/model 回退 | 多 AWS 区域；Vercel PoP | C / C | [12] |
| **Cloudflare AI Gateway** | 仪表盘未评估 | Workers-based 控制面 | **Hono 代理 Worker → AI Gateway → Provider** | D1 + KV 身份映射、Durable Objects、Workers AI | C / C | [13][14] |

### 国际观察

1. **控制台几乎都是 React/Next.js**；Angular 只出现在 Google/AWS/Azure 的历史控制台体系，Vue 没有强证据。
2. **控制面没有统一语言**：Python、Go、TypeScript、Rust 都有；组织历史比「最佳实践」影响更大。
3. **数据面没有单一赢家**：超大规模自研（OpenAI/Anthropic/Google/AWS），GPU 云用 vLLM/SGLang/TensorRT + 自研 kernel，网关用 Workers/Node/Go/Envoy。
4. **Rust 在上升**：Anthropic Messages API、OpenAI Habitat、Kong ATC 路由；但主要是底层/性能敏感路径，不是控制台。
5. **控制面/数据面分离是共同点**：AWS 的 `bedrock` vs `bedrock-runtime`、Fireworks 的 lifecycle vs inference、Anthropic 的 API server vs inference server、Azure 的 ARM vs Foundry。

## 国内厂商

| 厂商 | 前端 | 控制面 | 数据面 | 存储/部署 | 置信度 | 来源 |
|---|---|---|---|---|---|---|
| **DeepSeek** | 未公开（SPA；API 文档静态站托管腾讯 COS） | 未公开（JD 见 Rust/Go/Python/C++） | 自研推理栈：PD 分离、FlashMLA/DeepEP/DeepGEMM | 3FS（C++/Rust，KVCache）；AWS 边缘 + 腾讯 COS | U / U / C | [23] |
| **Moonshot/Kimi** | React SPA（nginx，无 RSC 头；推断） | 未公开 | Mooncake：KVCache 池 + PD 分离，接 SGLang/vLLM | 阿里云（`aliyungf_tc`）；K8s ingress-nginx | I / U / C | [24][26] |
| **智谱 BigModel** | React + TS + Next.js（JD 推断） | Go/Python（JD 推断） | 未公开（推断 vLLM 系） | 阿里云 WAF/SLB 迹象（`acw_tc`，单头不足以定论） | I / I / U | JD |
| **MiniMax** | Next.js（RSC 头、`x-nextjs-cache`） | 未公开 | 未公开 | 阿里云 ALB/CDN（`X-From: ali`、EagleId） | O / U / U | [18] |
| **阿里百炼/DashScope** | 阿里云 one-console（React/Fusion，推断） | Java 微服务（推断） | **`server: istio-envoy`**；官方分享提到 AI Gateway/DashMesh 等 | ACK/K8s；阿里云 | O/I / O / C | [15] |
| **腾讯混元** | React（tea 组件，推断）；登录层 `X-Powered-By: Express` | 未公开；tRPC 生态 Go/C++ | **`Server: Trpc httpd`** | EdgeOne + CLB；训练侧 Angel（Java/Scala） | I/O / O | [21][22] |
| **火山方舟 Ark** | **Modern.js（React）SSR + `X-Powered-By: Goofy Node` + ByteFaaS**；Arco 覆盖 60%+ 控制台 | Node BFF（`goofy_ssr` PSM）+ 内部微服务 | 未公开（自研推理） | Tengine + 自建 CDN；火山引擎 | C/O | [16][17] |
| **百度千帆** | 控制台壳页（未评估） | BCE Gateway（`X-Bce-Gateway-Region`） | FastDeploy/Paddle 部署 ERNIE（工具链） | 百度智能云 | U / O / C | [25] |
| **阶跃 StepFun** | **`X-Powered-By: Next.js`** | 未公开 | `Server: volcalb`、`X-Router-Id`、`X-Upstream-Latency`（火山 ALB） | 火山引擎；AFD 分离（论文推断） | C / U / O | [19][20] |
| **零一万物 01.AI** | 未公开（官网静态在阿里 OSS/CDN） | 未公开 | `eagleeye-traceid` + envoy；`/v1/models` 已 410 | 阿里云 | U / U / O | [27] |

### 国内观察

1. **前端 React 绝对主导**：Arco、Fusion、tea、Modern.js 都是 React 系；Next.js 在 AI 创业公司渗透（MiniMax、阶跃）。
2. **云厂商控制面偏 Java/Node BFF**：火山是 Modern.js SSR + Goofy Node + ByteFaaS；腾讯登录层 Express；阿里 one-console。AI 创业公司 JD 里 Go/Python 更多，Java 少。
3. **数据面两类**：云厂商用 Envoy/Istio 或自研 RPC 网关（百炼 `istio-envoy`、混元 tRPC）；AI 公司用自研推理栈 + vLLM/SGLang + KV 池（DeepSeek 3FS、Moonshot Mooncake）。
4. **开放平台常常是「壳 + 计量」**：模型服务是云上另一个产品（PAI/EAS、TI、Ark），控制台负责账号、密钥、计费、配额。
5. **部署多云混合**：DeepSeek 边缘 AWS + 静态腾讯 COS + 自建推理；Moonshot/MiniMax/01.AI 有明显阿里云痕迹；阶跃在火山。

## 开源实现

| 项目 | 前端 | 控制面 | 数据面 | 存储 | 值得注意 | 来源 |
|---|---|---|---|---|---|---|
| **one-api** | React 18 + Semantic UI + CRA | Go + Gin | Go relay 适配器 | SQLite/MySQL/PG；Redis 可选 | 配额/倍率计费；渠道类型 | [28] |
| **new-api** | React 19 + TanStack Router/Query + Base UI + Rsbuild | Go + Gin | Go channel adapters | SQLite/MySQL/PG；ClickHouse 日志；Redis | 计费、WebSocket responses | [29] |
| **LiteLLM** | Next.js dashboard | Python FastAPI | Python proxy + Rust workspace（边界 UNKNOWN） | Postgres/Prisma；Redis | spend tracking、budgets | [30] |
| **Portkey Gateway** | OSS 无前端 | TypeScript + Hono | 同进程 | 无 DB；ioredis 可选 | Node + Cloudflare Workers 双部署 | [31] |
| **Higress** | 独立控制台（源码未核） | Go，基于 Istio | Envoy + Go Wasm 插件 | K8s CRD；Redis | `ai-proxy`、`failover`、`sse_framing`、token 限流、quota | [32] |
| **Envoy AI Gateway** | 无 | Go operator + CRD | Envoy + Go ext_proc | K8s CRD/Secret | 成本 CEL、后端认证、OpenAI 翻译 | [33] |
| **Kong** | Kong Manager（未核） | Lua/OpenResty Admin API | Lua 插件跑在 Nginx/OpenResty | Postgres/Cassandra/DB-less | `ai-proxy`、SSE 解析；高级限流企业版 | [34] |
| **Dify** | Next.js | Python Flask + Celery | 进程内 model runtime | Postgres/Redis/Weaviate；sandbox/plugin daemon | 全栈 compose；workspace | [35] |
| **FastGPT** | Next.js | Node/TS（Next API routes） | `aiproxy` sidecar | MongoDB + 向量库 | 无 Redis 声明 | [36] |
| **Open WebUI** | SvelteKit | Python FastAPI | 透传代理 | SQLite/PG；Chroma；Redis 可选 | 单容器；非多租户 | [37] |

### 开源观察

1. **控制台 React/Next.js 占多数**；SvelteKit 只有 Open WebUI。
2. **控制面 Go（one-api/new-api/Higress/Envoy AI Gateway）与 Python（LiteLLM/Dify）/TS（Portkey/FastGPT）并存**。
3. **数据面 Go/Lua/Rust 为主**；Kong 用 Lua/OpenResty，LiteLLM 引入 Rust workspace。
4. **真正有持久化账务的很少**：one-api/new-api 有配额/倍率计费，LiteLLM 有 spend tracking；Portkey OSS 无账本，Higress/Kong/Envoy 主要是限流/成本指标。
5. **真正多租户的很少**：new-api 是分组，Open WebUI 单工作区，Dify 的 SSO/RBAC 属企业版。**「多租户 + 计量 + 账单」是 Switchyard 的差异点。**

## 对 Switchyard 的含义

1. **React + Go 是主流组合，不是妥协**：React 控制台 + Go 数据面在开源网关里反复出现；国内云厂商控制面用 Java/Node，但数据面仍是 Envoy/Go/自研。
2. **控制面/数据面分离比语言更重要**：AWS、Fireworks、Anthropic、Azure 都公开体现这种拆分；Switchyard 用三个进程落地。
3. **控制台是普通 Web 应用**：注册、Key、用量、账单、Playground；不需要把模型调用塞进控制面。
4. **数据面保真优先**：OpenAI 兼容是最大公约数；透明转发 + 旁路解析能保住 Provider 扩展字段。
5. **多租户计费是空白**：开源项目大多停留在「Key + 倍率」；做真 tenant + RLS + ledger + invoice 有产品价值。
6. **Go 依赖要克制**：stdlib + chi + pgx + go-redis + goose 足够；不要为了「像大厂」引入 K8s/Envoy。
7. **Rust 不是 P1 的答案**：Anthropic/OpenAI 的 Rust 迁移发生在极高流量/底层路径；Switchyard 的瓶颈先是产品闭环，不是 CPU。

## 来源

### 国际

1. https://openai.com/index/scaling-kubernetes-to-7500-nodes/ — Azure VMSS/CNI、7,500 节点 K8s、Prometheus/Grafana
2. https://openai.com/index/scaling-storage-one-billion-users-part-one/ — Habitat Python→Rust、Istio/Envoy、Cosmos DB、70M req/s
3. https://www.anthropic.com/research/migrating-api-to-rust — Messages API Python→Rust、约 70% CPU 降低、约 20% 中位 TTFT 降低
4. https://www.anthropic.com/engineering/a-postmortem-of-three-recent-issues — Claude 在 Trainium/GPU/TPU 上服务
5. https://openrouter.ai/docs/guides/best-practices/latency-and-performance — Cloudflare Workers 边缘路由/缓存
6. https://enix.io/en/clients/usecases/mistralai/ — Mistral AKS + GKE、Terraform/Helm/Flux
7. https://docs.together.ai/docs/gpu-clusters-concepts — 裸金属 GPU、InfiniBand、K8s/Slurm
8. https://cloudscape.design/ — AWS 控制台 React 组件系统
9. https://docs.aws.amazon.com/bedrock/latest/APIReference/welcome.html — `bedrock` vs `bedrock-runtime`
10. https://cloud.google.com/vertex-ai/docs — Vertex 端点与托管推理
11. https://learn.microsoft.com/en-us/azure/ai-foundry/ — Foundry 资源/项目、APIM AI Gateway
12. https://vercel.com/blog/how-ai-gateway-runs-on-fluid-compute — Node/Next.js、Fluid、每区域 Redis、provider 回退
13. https://blog.cloudflare.com/internal-ai-engineering-stack — Hono 代理 Worker、D1/KV、AI Gateway
14. https://blog.cloudflare.com/workers-ai-gateway-unification/ — Workers AI + AI Gateway 统一控制面

### 国内

15. https://api.hackertarget.com/httpheaders/?q=https://dashscope.aliyuncs.com/compatible-mode/v1/models — `istio-envoy`
16. https://api.hackertarget.com/httpheaders/?q=https://console.volcengine.com/ark — Modern.js、Goofy Node、ByteFaaS
17. https://arco.design/ — 火山控制台 60%+ 使用 Arco（官方）
18. https://api.hackertarget.com/httpheaders/?q=https://platform.minimaxi.com — Next.js RSC、`X-From: ali`
19. https://api.hackertarget.com/httpheaders/?q=https://platform.stepfun.com — `X-Powered-By: Next.js`
20. https://api.hackertarget.com/httpheaders/?q=https://api.stepfun.com/v1/models — `volcalb`、`X-Router-Id`
21. https://api.hackertarget.com/httpheaders/?q=https://hunyuan.tencentcloudapi.com — `Trpc httpd`
22. https://github.com/trpc-group/trpc-go — 腾讯 tRPC-Go
23. https://github.com/deepseek-ai/3FS — 3FS 用于推理 KVCache（C++/Rust）
24. https://github.com/kvcache-ai/Mooncake — Kimi serving、PD 分离、KV 池
25. https://github.com/PaddlePaddle/FastDeploy — 千帆/ERNIE 部署工具链
26. https://api.hackertarget.com/httpheaders/?q=https://api.moonshot.cn/v1/models — `aliyungf_tc`、`Msh-Request-Id`
27. https://api.hackertarget.com/httpheaders/?q=https://api.lingyiwanwu.com/v1/models — `eagleeye` + envoy、410

### 开源

28. https://github.com/songquanpeng/one-api — Go + Gin + React；`go.mod`
29. https://github.com/QuantumNous/new-api — Go + Gin + React 19；`go.mod`、`web/package.json`
30. https://github.com/BerriAI/litellm — Python FastAPI + Next.js；`pyproject.toml`、`litellm/rust`
31. https://github.com/Portkey-AI/gateway — TypeScript + Hono；`package.json`、`src/index.ts`
32. https://github.com/alibaba/higress — Go/Istio + Envoy/Wasm；`go.mod`、`plugins/wasm-go/extensions`
33. https://github.com/envoyproxy/ai-gateway — Go operator/CRD + Envoy ext_proc；`internal/extproc`
34. https://github.com/Kong/kong — Lua/OpenResty；`kong/plugins/ai-proxy/handler.lua`
35. https://github.com/langgenius/dify — Python Flask + Next.js；`api/pyproject.toml`、`web/package.json`
36. https://github.com/labring/FastGPT — Next.js/TS；`projects/app/package.json`
37. https://github.com/open-webui/open-webui — SvelteKit + FastAPI；`package.json`、`pyproject.toml`
