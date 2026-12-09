# 部署

目标：**云厂商无关**。首版在任意 Linux 云主机上用 Docker Compose 跑起来；规模化时再替换托管数据库、加负载均衡或迁 K8s，不重写应用。

## 拓扑

```mermaid
flowchart TB
  Internet[Internet] --> Caddy[Caddy<br/>TLS / 路由]

  subgraph App["应用容器"]
    Web["web 静态文件<br/>web/dist"]
    CA["control-api<br/>:8080"]
    GW["gateway<br/>:8081"]
    WK["worker<br/>:9090"]
  end

  subgraph Data["数据"]
    PG[("Postgres 16+")]
    RD[("Redis 7+")]
    OS[("S3 / MinIO<br/>可选")]
  end

  Caddy -->|console.example.com| Web
  Caddy -->|/api/*| CA
  Caddy -->|api.example.com/v1/*| GW
  CA --> PG
  CA --> RD
  GW --> PG
  GW --> RD
  GW --> Providers[Provider APIs]
  WK --> PG
  WK --> RD
  CA --> OS
```

## Compose 服务

| 服务 | 镜像/构建 | 端口 | 说明 |
|---|---|---|---|
| `caddy` | `caddy:2` | 80/443 | TLS、静态文件、反向代理 |
| `web` | 构建产物挂载/镜像 | — | React 构建后的静态文件，由 Caddy 提供 |
| `control-api` | `server` 构建 | 8080（内网） | 控制面 |
| `gateway` | `server` 构建 | 8081（内网） | 数据面 |
| `worker` | `server` 构建 | 9090（内网） | 异步任务 |
| `postgres` | `postgres:16` | 5432（内网） | 主库；生产建议托管 |
| `redis` | `redis:7` | 6379（内网） | 缓存/限流/Stream；生产建议托管 |
| `minio` | `minio/minio`（可选） | 9000 | 本地对象存储；生产用 S3 兼容 |

三个 Go 进程用同一个镜像、不同 `command`，减少构建与版本漂移。

## 域名与路由

| 域名 | 路径 | 目标 |
|---|---|---|
| `console.example.com` | `/` | `web` 静态文件 |
| `console.example.com` | `/api/*` | `control-api` |
| `api.example.com` | `/v1/*` | `gateway` |
| `api.example.com` | `/healthz`、`/readyz` | `gateway` |

Caddy 自动申请/续期 TLS（Let's Encrypt）。本地开发可用 `localhost` + 自签或 HTTP。

## 环境

| 环境 | 用途 | 数据 |
|---|---|---|
| local | 开发 | Docker Compose；seed 数据 |
| staging | 预发/演练 | 独立 Postgres/Redis；假 Provider 或测试 Key |
| prod | 生产 | 托管 PG/Redis；真实 Provider；备份与告警 |

三个环境使用独立的密钥、数据库、对象存储前缀；禁止 staging 调生产 Provider。

## 配置与环境变量

只提交 `.env.example`；真实值放 secret manager 或部署平台环境变量。

| 变量 | 说明 |
|---|---|
| `SWY_ENV` | `local` / `staging` / `prod` |
| `SWY_CONSOLE_URL` | 控制台公开地址，用于邮件链接与 CORS |
| `SWY_API_URL` | API 公开地址 |
| `SWY_POSTGRES_DSN` | Postgres 连接串 |
| `SWY_REDIS_ADDR` / `SWY_REDIS_PASSWORD` | Redis |
| `SWY_KEY_PEPPER` | API Key 哈希 pepper；轮换需版本化 |
| `SWY_MASTER_KEY` | Provider 凭据加密主密钥（32 字节 base64） |
| `SWY_ED25519_SEED` | Playground token 签名种子；网关只配公钥 |
| `SWY_GATEWAY_ADDR` / `SWY_CONTROL_ADDR` | 监听地址 |
| `SWY_OTEL_ENDPOINT` | OTLP 导出地址（可选） |
| `SWY_LOG_LEVEL` | `debug` / `info` / `warn` / `error` |

约束：

- `SWY_MASTER_KEY` 与 `SWY_KEY_PEPPER` 分开管理；轮换需要双版本读取。
- Provider 凭据不进环境变量，存 `provider_credentials` 密文。
- 网关与控制面使用不同的 secret 作用域；网关不需要控制台会话密钥，控制面不需要 Provider 凭据明文。

## 迁移

- 使用 `goose`；迁移文件 `server/migrations/NNNN_name.sql`。
- 部署流程：构建镜像 → 跑迁移 Job → 滚动更新应用。
- 只前进；已发布迁移不修改。
- 破坏性变更用 expand → migrate → contract：
  1. 加新列/表，双写或回填；
  2. 应用切读；
  3. 下个版本删旧列。
- 迁移必须可在旧版本应用仍在运行时执行（向后兼容）。

## 备份与恢复

| 数据 | 策略 |
|---|---|
| Postgres | 每日全量 + WAL/PITR；托管库开启自动备份；自建用 pgBackRest |
| Redis | AOF `everysec`；不作为账务唯一来源，可重建 |
| 对象存储 | 版本化 + 生命周期 |
| 配置快照 | 随 Postgres 备份；保留最近 N 版 |
| 密钥 | secret manager 自身备份；离线恢复演练 |

- 恢复目标：RPO ≤ 15 分钟，RTO ≤ 2 小时（P3 目标）。
- 每季度做一次恢复演练，记录实际耗时。
- 账单/账本恢复后必须与 usage 对账；差异用调整条目，不改历史。

## 伸缩

| 组件 | 方式 |
|---|---|
| `gateway` | 无状态，水平扩容；LB 轮询；不需要 sticky |
| `control-api` | 无状态，水平扩容；会话在 Redis |
| `worker` | Redis Stream consumer group；多副本分摊 |
| Postgres | 连接池（pgxpool）；P4 加 pgbouncer/读副本 |
| Redis | 单实例起步；P4 评估 Sentinel/Cluster |
| 日志 | 分区表；P4 评估 ClickHouse |

网关的水平扩展以「每实例并发流数」和「上游连接数」为约束；不按 QPS 单一指标扩容。

## 可观测性

### 指标

- 网关：请求、错误、延迟、TTFT、token、回退、活跃流、配置版本、usage 投递状态。
- 控制面：请求、错误、登录失败、Key 操作。
- worker：Stream 积压、落账延迟、对账差异、Provider 健康。
- 基础设施：CPU、内存、连接数、磁盘、Redis 命中率。

### 日志

- JSON 结构化；字段：`ts`、`level`、`service`、`request_id`、`tenant_id`、`route`、`latency_ms`、`error_code`。
- 不打印 Authorization、完整 Key、Provider 凭据、请求正文（除非租户开启且脱敏）。
- 日志保留 30 天；审计日志 1 年。

### 追踪

- OpenTelemetry：`gateway` 为 server span，上游请求为 client span；`control-api` 独立 trace。
- 传播 `traceparent`；把 `request_id` 作为 span attribute。
- 采样：生产 10% 基础采样；错误全采。

### SLO

| 指标 | 目标 |
|---|---|
| API 可用性 | 99.9% / 月 |
| 网关自身开销 p95 | < 50ms（不含上游） |
| TTFT 开销 p95 | < 30ms（不含上游） |
| usage 事件 5 分钟内落账 | 99.99% |
| 控制台 p95 | < 500ms |
| 账单对账差异 | < 0.1% |

告警：错误率 > 2% 持续 5 分钟、p95 超阈值、Redis/Postgres 不可用、Stream 积压 > 10 万、余额为负的租户数异常、Provider 连续失败。

## CI/CD

```text
PR:
  go test ./... && go vet ./...
  pnpm typecheck && pnpm test
  依赖边界检查（go list -deps）
  Markdown 链接检查（P0）
  govulncheck / npm audit（P1 起）

main:
  构建镜像 → 推 GHCR
  部署 staging → 冒烟测试
  手动批准 → 部署 prod
  迁移 Job → 滚动更新 → 健康检查
```

- 镜像打 git SHA 标签；部署记录版本。
- 回滚：上一版镜像 + 向前修复迁移；不自动回滚数据库。
- 生产部署需要人工批准；staging 可自动。

## 安全基线

- 容器以非 root 运行；只读根文件系统（除临时目录）。
- 只暴露 Caddy；Postgres/Redis/应用端口只在内网。
- 数据库连接 TLS（托管库默认）；Redis 密码 + 内网。
- 镜像扫描（Trivy）与依赖扫描进 CI。
- `.env` 不进镜像；secret 通过环境变量/挂载注入。

## 成本估算（起步）

| 资源 | 规格 | 说明 |
|---|---|---|
| 云主机 | 4 vCPU / 8 GB | Compose 全栈起步 |
| Postgres | 2 vCPU / 4 GB 托管 | 生产必须托管/备份 |
| Redis | 1 GB 托管 | 限流/缓存/Stream |
| 对象存储 | 按量 | 导出/备份 |
| 带宽 | 按量 | SSE 长连接注意出口 |

成本随并发流与日志量增长；P3 后再评估读写分离、ClickHouse、多区域。

## P1 范围

- Compose：caddy + control-api（最小）+ gateway + worker + postgres + redis。
- 单机部署；无 K8s。
- 迁移 + 健康检查 + 基础指标。
- 备份脚本可手动执行；自动备份 P2/P3 接入。

## 开放问题

- 生产是否直接上托管 K8s，还是先单机 Compose？（建议先 Compose）
- 日志/追踪用自建 Grafana 栈还是云服务？（P1 决定）
- 是否需要多区域部署？（P4 评估）
