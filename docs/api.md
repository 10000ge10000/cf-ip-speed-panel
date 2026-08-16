# API

面板页脚把 `/api/public/latest` 标为「公开 API」,它事实上就是本项目的公开契约。

所有响应都是 `application/json; charset=utf-8`,成功时含 `"success": true`,
失败时含 `"success": false` 与中文 `error` 字段。

## 主机名格式

| IP 版本 | 记录类型 | 格式 | 示例 |
|---|---|---|---|
| IPv4 | A | `<省>.<运营商>.<根域>` | `gd.ct.example.com` |
| IPv6 | AAAA | `<省>.<运营商>.v6.<根域>` | `zj.ct.v6.example.com` |

运营商代码:`ct` 电信 / `cm` 移动 / `cu` 联通。
省份代码见 [`src/geo.ts`](../src/geo.ts) 的 `PROVINCES`。

> ⚠️ 省份代码沿用了项目早期的约定,其中 `sx` = 陕西、`sn` = 山西,
> 与 GB/T 2260 的常规缩写相反。这已固化进线上 DNS 记录,不做变更。

---

## 公开接口

### `GET /api/public/latest`

面板的数据源,也是唯一建议外部消费的接口。带边缘缓存(`s-maxage=60`)。

```json
{
  "success": true,
  "updated_at": "2026-07-27T02:00:00.000Z",
  "total": 42,
  "root_domain": "example.com",
  "repo_url": "https://github.com/you/cf-ip-speed-panel",
  "aggregates": [
    {
      "key": "gd:ct:v4",
      "ip_version": "v4",
      "province_code": "gd",
      "province_name": "广东",
      "carrier": "ct",
      "carrier_label": "中国电信",
      "hostname": "gd.ct.example.com",
      "ip": "104.16.132.229",
      "port": 443,
      "record_type": "A",
      "speed": 12.5,
      "latency": 38,
      "loss": 0,
      "colo": "HKG",
      "nickname": "贡献者昵称",
      "upload_id": "…",
      "updated_at": "2026-07-27T01:55:00.000Z",
      "trust_level": "confirmed",
      "support_devices": 3,
      "support_rule": "R1"
    }
  ]
}
```

`trust_level` 为 `candidate` 的条目会在面板显示,但**不会写入 DNS**——
它们还没获得足够的独立佐证。判定规则见 [architecture.md](./architecture.md#互证规则)。

### `POST /api/public/register`

注册一个设备,返回 `device_token`。**该 token 只在此时返回一次。**

```json
{ "nickname": "2-24 个字符", "device_name": "可选" }
```

限流:同 /24 前缀 2 次/分钟,且 24 小时内最多 5 个设备。

### `POST /api/public/upload`

上传测速结果。带 `device_id` + `device_token` 时校验凭据;不带时按 `nickname` 自动注册
(共享注册配额)。

```json
{
  "device_id": "可选",
  "device_token": "可选",
  "nickname": "首次上传必填",
  "ip_version": "v4",
  "client_version": "0.2.0",
  "direct_check": {
    "proxy_suspected": false,
    "egress_country": "CN",
    "egress_region": "Guangdong",
    "egress_city": "Guangzhou",
    "egress_org": "China Telecom",
    "route_interface": "pppoe-wan"
  },
  "nodes": [
    { "ip": "104.16.132.229", "port": 443, "speed": 12.5, "latency": 38, "loss": 0, "colo": "HKG" }
  ]
}
```

**不合格的节点会被逐个丢弃,而不是拒绝整次上传**——部署在路由器上的客户端用裸
`curl -fsS` 提交,返回 4xx 等于丢弃用户的整轮测速。响应里的 `dropped` 与 `warnings`
说明发生了什么:

```json
{ "success": true, "total": 3, "dropped": 1, "warnings": ["nodes[0] 已丢弃：not_cloudflare_ip"] }
```

节点判定:

| 情况 | 处理 |
|---|---|
| 非 Cloudflare 地址段、速度 > 1000 MB/s、延迟 > 5000 ms、端口越界 | 丢弃 |
| 速度 > 200 MB/s、丢包 > 5%、colo 非三字母码、延迟低于边缘实测 RTT 的 30% | 入库但不参与 DNS |
| 其余 | 正常参与 |

归属地以 Cloudflare 观测到的 `request.cf` 为准。`direct_check` 只能**降低**信任,
或在服务端无法判定时补充——不能推翻服务端已确定的值。

### `GET /api/health`

```json
{
  "success": true,
  "data": {
    "status": "ok",
    "problems": [],
    "checks": { "kv": { "ok": true, "latency_ms": 3 }, "d1": { "ok": true, "latency_ms": 5 } },
    "aggregates": { "total": 42, "built_at": "…", "age_seconds": 120 },
    "dns_sync": "enabled",
    "admin_api": "enabled"
  }
}
```

**降级时返回 HTTP 503**,便于普通 uptime 监控直接告警。

### `GET|HEAD /__speedtest?bytes=N`

返回 N 字节(上限 128 MB)供测速下载。限流 20 次/分钟/IP。
带 `sec-fetch-site` 的跨站请求会被拒绝——这个端点不是给网页用的。

---

## 管理接口

全部需要 `Authorization: Bearer <ADMIN_TOKEN>`。

| 方法 | 路径 | 说明 |
|---|---|---|
| GET | `/api/admin/uploads?limit=30` | 最近上传,含观测值与信任判定 |
| GET | `/api/admin/trust-report?hours=168` | 按省份/运营商的信任与归属地来源分布 |
| GET | `/api/admin/dns-audit` | 每条聚合是否指向 Cloudflare 地址段 |
| POST | `/api/admin/rebuild` | 立即重建并同步 DNS |
| POST | `/api/admin/block-device` | `{ device_id, reason }` |
| POST | `/api/admin/block-nickname` | `{ nickname, reason }` |
| POST\|DELETE | `/api/admin/block-prefix` | 按网段封禁注册 |
| GET\|POST\|DELETE | `/api/admin/bad-words` | 昵称denylist |
| POST | `/api/admin/purge-cache` | 清除页面与数据缓存 |

---

## 遗留接口(已弃用)

`/api/nodes`、`/api/raw`、`/api/history`、`/api/mappings`、`/api/upload` 属于早于众测机制的
KV 路径,响应带 `Deprecation` 与 `Sunset` 头。请改用 `/api/public/latest`。
可用 `LEGACY_API_ENABLED=0` 提前关停。
