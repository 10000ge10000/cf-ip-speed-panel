# 架构

## 数据流

```
OpenWrt 路由器
  ├─ 暂停代理服务(Passwall / OpenClash 等)
  ├─ cfst 对 Cloudflare 地址段测速,下载源是 Worker 的 /__speedtest
  ├─ 探测自身出口(ipinfo.io / ipify)构造 direct_check
  ├─ POST /api/public/upload
  └─ 恢复代理服务
                    ↓
Worker
  ├─ 限流 → 校验凭据(或自动注册)
  ├─ serverHardVerdict(request.cf)   ← 请求体无法推翻
  ├─ 逐节点判定(Cloudflare 段 / 合理性上限)
  ├─ 写入 uploads + node_results
  └─ backgroundTask → maybeRefreshAggregates(60 秒租约)
                    ↓
cron(*/30)
  ├─ 刷新 Cloudflare 地址段
  ├─ 数据保留清理
  ├─ 重建聚合(原子代次戳)
  └─ 同步 DNS ← 仅此处执行
                    ↓
Cloudflare DNS: <省>.<运营商>[.v6].<根域>
```

## 模块

| 文件 | 职责 |
|---|---|
| `src/index.ts` | 入口。`/api/*` 与 `/__speedtest` 之外的路径由静态资源服务 |
| `src/public-api.ts` | 上传、注册、公开数据 |
| `src/admin-api.ts` | 管理与审计接口 |
| `src/api.ts` | 路由分发 + 已弃用的遗留 KV 接口 |
| `src/database.ts` | D1 访问层与聚合查询 |
| `src/dns.ts` | Cloudflare DNS 对账,含限流熔断 |
| `src/trust.ts` | **纯函数**信任模型:硬判定、节点合理性、互证规则 |
| `src/cf-ranges.ts` | **纯函数** CIDR 运算与 Cloudflare 地址段白名单 |
| `src/geo.ts` | 省份与运营商识别 |
| `src/retention.ts` | 数据保留清理 |
| `src/health.ts` | 健康检查 |
| `src/observability.ts` | 结构化日志与**唯一**的 `ctx.waitUntil` 边界 |
| `public/` | 面板页面(静态资源) |

`trust.ts` 与 `cf-ranges.ts` 刻意保持为纯函数:决定什么能操纵真实 DNS 记录的逻辑,
必须能在没有任何基础设施的情况下用表驱动测试穷举。

## 信任模型

**一句话不变式:客户端输入可以在服务端无法确定的取值中做选择,但永远不能推翻服务端已经确定的值。**

判定顺序(`decideTrust`),每步都有信任上限:

1. **硬判定** —— 非 CN、或 AS 组织/ASN 命中云厂商与 IDC → 不可信,终止。
   仅读 `request.cf`,请求体翻不动。
2. **客户端自述代理/境外出口** → 不可信。客户端只能降低信任。
3. **运营商** —— `carrier_asns` 表按 ASN 识别为权威;退化到组织名匹配则上限为「候选」。
4. **省份**,首个命中者胜出:管理员 pin → `cf.region` → 本设备历史(仅读服务端来源的行)
   → 客户端 `egress_region`(上限「候选」)。
5. **冲突检测** —— 服务端已解析出省份 P 而客户端声称 Q≠P → 不可信。
   合法客户端没有理由这么做,这是伪造载荷的形状。
6. **新设备**(<24 小时或无历史可信上传)→ 上限「候选」。

第 4 步只读 `geo_source ∈ (cf, pin, attested)` 的历史行,是为了封住二阶投毒:
否则一次被投毒的 v4 上传可以校准后续的 v6 上传。

`TRUST_ENFORCE=shadow`(默认)下该模型只记录结论;`enforce` 才生效。

## 互证规则

聚合出的最优 IP 还需要足够的独立佐证才能写入 DNS。满足任一:

- **R1 独立佐证** —— 24 小时内 ≥2 个设备**且 ≥2 个不同网络前缀**。
  前缀独立性是关键:注册免费无限,攻击者在一条住宅线路上刷 50 个设备仍然只有一个前缀。
- **R2 老资格独苗** —— 单一设备,但注册 ≥7 天、≥5 次可信上传、跨 ≥3 个日历日,
  且从未变更过省份/运营商。这是西藏、青海、宁夏这类省份的现实路径。
- **R3 管理员 pin** —— `device_pins` 表,即时生效。

未达标的聚合在面板显示为「候选」但不写 DNS。

**已接受的产品代价**:某省第一个也是唯一一个贡献者,要等最多 7 天或管理员 pin 才能让该省上线。
该省在他之前本就没有记录,所以这是延迟一个增益,而非造成回退。

另有两条无条件上限:每设备每次重建至多赢 2 个 key(合法设备最多就是自己省份的 v4+v6);
以及 DNS churn 抑制——替换在位记录需快 ≥20% 且在位者已存在 ≥2 小时。

## 数据表

| 表 | 用途 | 保留 |
|---|---|---|
| `users` / `devices` | 贡献者与设备,token 只存 SHA-256 | 永久 |
| `uploads` | 每次上传的观测值与信任判定 | 30 天 |
| `node_results` | 每个节点的测速结果 | 72 小时 |
| `aggregates` | 每 (省,运营商,IP版本) 的当前最优 | 每次重建替换 |
| `dns_updates` | DNS 操作审计 | 7 天(响应体 24 小时) |
| `carrier_asns` | ASN → 运营商 | 种子数据 |
| `device_pins` / `blocked_prefixes` / `bad_words` | 运营控制 | 永久 |
| `system_state` | 重建租约、DNS 熔断状态 | 永久 |

`uploads` 保留 30 天而 `node_results` 只留 72 小时,所以清理**必须先删 `node_results`**
——D1 会强制外键。

## 缓存

| 内容 | 策略 |
|---|---|
| 页面 | 静态资源,按部署版本化。部署即失效 |
| `/api/public/latest` | `s-maxage=60`,对齐重建防抖;按 tag 主动清除 |

## 为什么 DNS 只在 cron 执行

2026-07-08 到 26 日,DNS 同步零成功:每次上传触发全量对账、每个 hostname 单独 LIST
(约 90 次/轮),而 30 分钟节流以 `status='success'` 为准——一旦全失败节流永不生效,
形成自持限流风暴,累计 178,197 条 `list_failed`。Cloudflare 的 1200 req/5min 是按用户共享的。

现在:整 zone 单次 LIST、10429 熔断退避(状态存 `system_state`)、节流以「尝试」为准,
且对账仅由 cron 执行。上传路径只做数据面(重建 + KV + 缓存清除),共 4 次操作。
