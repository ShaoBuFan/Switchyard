# 0005. 共享 schema + RLS；Key 哈希

- 日期：2026-12-10
- 状态：已接受
- 相关模块：`internal/tenant`、`internal/auth`、`internal/gateway`
- 相关文档：[数据模型](../architecture/data-model.md)、[安全](../architecture/security.md)

## 问题

多租户 SaaS 需要决定隔离级别，以及 API Key/会话如何存储与校验：

- 共享库共享 schema，还是 schema-per-tenant / DB-per-tenant？
- Key 明文、可逆加密，还是哈希？
- 网关如何跨租户按前缀查找 Key，同时不破坏 RLS？
- 控制台会话与 Playground 如何认证？

## 考虑过的方案

### A. 共享 schema + `tenant_id` + RLS（选中）

**做法**：

- 所有租户表带 `tenant_id`；Postgres RLS 策略按 `current_setting('app.tenant_id')` 隔离。
- 应用层查询同时带 `WHERE tenant_id = $1`，RLS 作第二道防线。
- Key 只存 `SHA-256(pepper + key)` + 前缀；查找走 `SECURITY DEFINER` 函数。
- 控制台会话：Redis + HttpOnly Cookie；Playground：Ed25519 短期 token。

**优点**：

- 单库运维简单，迁移/备份/监控统一。
- RLS 提供数据库级隔离，降低应用漏写 `WHERE` 的风险。
- Key 不可逆；即使库泄漏也不能直接使用。
- 前缀查找 + 哈希比较兼顾性能与安全。
- 适合从少量租户增长到数千租户。

**代价**：

- 每个事务需设置/重置 `app.tenant_id`；连接池管理要小心。
- RLS 策略与 `SECURITY DEFINER` 函数增加复杂度；需要专门测试。
- 共享库存在 noisy neighbor；重租户可能影响其他人。
- 大租户/合规要求可能需要独立库，届时迁移成本高。
- Key 撤销依赖缓存失效；最坏有 TTL 窗口。

### B. schema-per-tenant

**做法**：每个租户一个 Postgres schema；迁移按租户执行。

**优点**：

- 隔离更强；单租户备份/恢复容易。
- 查询不用每行 `tenant_id`；索引更小。

**代价**：

- 迁移要在 N 个 schema 上执行；版本管理复杂。
- 连接/搜索路径切换成本；租户数上千后管理困难。
- 跨租户聚合（运营后台）复杂。
- 对单人项目过重。

### C. DB-per-tenant

**做法**：每个租户独立数据库/实例。

**优点**：

- 最强隔离；合规/数据驻留友好。
- 单租户故障不影响他人。

**代价**：

- 成本高；连接/迁移/监控 N 套。
- 跨租户统计困难；小租户浪费资源。
- 只适合企业专属租户，不适合自助 SaaS 起步。

## 结论

选 **A：共享 schema + `tenant_id` + RLS**，并规定：

1. **Key 哈希**：`SHA-256(pepper || key)`，32 字节熵；只存前缀 + 哈希；常量时间比较。
2. **Key 查找**：`SECURITY DEFINER` 函数 `lookup_api_key(prefix)`，只返回认证所需最小字段；直接 SELECT 仍受 RLS。
3. **会话**：Redis `sess:<sha256(token)>`；Cookie `HttpOnly; Secure; SameSite=Lax`；写操作 CSRF。
4. **Playground**：Ed25519 5 分钟 token；网关只持公钥；不复用 API Key。
5. **平台运营方**：独立 DB role，只走 `/admin`，全程审计。
6. **撤销**：Postgres 标记 + pub/sub 驱逐；缓存 TTL 60 秒兜底。

## 代价

- RLS 上下文管理容易出错；需要封装事务 helper，并在连接归还前重置。
- `SECURITY DEFINER` 函数是敏感面；必须固定 `search_path`、参数化、最小返回字段。
- 共享库的 noisy neighbor 需要限流/配额/慢查询治理。
- 未来企业专属租户可能需要独立库；需要预留迁移路径。
- Key 撤销在 pub/sub 失败时有最多 60 秒窗口；高敏感场景需要缩短 TTL 或强一致撤销。

## 重新考虑的条件

- 企业租户要求物理隔离/独立备份/数据驻留。
- 单库规模/连接数/慢查询成为瓶颈。
- 合规要求禁止共享 schema。
- RLS 性能开销超过可接受阈值（需基准测试）。
- Key 撤销需要秒级强一致，而 pub/sub 无法保证。
