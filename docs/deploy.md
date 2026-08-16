# 自部署指南

部署一套属于你自己的 Cloudflare IP 优选面板。

## 前置条件

- Node.js 22+
- 一个 Cloudflare 账号
- **一个你控制的域名(zone),且已托管在 Cloudflare** —— 这是硬性要求,
  面板的核心功能就是往这个 zone 写 DNS 记录

## 1. 安装依赖

```bash
npm ci
```

## 2. 创建 D1 数据库

```bash
npx wrangler d1 create cf-ip-speed-panel
```

把输出里的 `database_id` 填进 `wrangler.jsonc` 的 `d1_databases[0].database_id`。

## 3. 创建 KV 命名空间

```bash
npx wrangler kv namespace create SPEED_TEST_KV
```

把输出里的 `id` 填进 `wrangler.jsonc` 的 `kv_namespaces[0].id`。

## 4. 应用数据库迁移

**这一步不能跳过。** 不执行迁移,Worker 的每个请求都会 500。

```bash
npm run d1:migrate:remote
```

本地开发用 `npm run d1:migrate:local`。

## 5. 修改 wrangler.jsonc

| 字段 | 说明 |
|---|---|
| `name` | Worker 名称 |
| `routes[0].pattern` | 面板的自定义域名,如 `cf.example.com` |
| `vars.DNS_ROOT_DOMAIN` | DNS 记录的根域,如 `example.com` |
| `vars.REPO_URL` | 你的仓库地址,面板据此渲染安装命令与下载链接 |

## 6. 写入 Secrets

```bash
npx wrangler secret put ADMIN_TOKEN
```

```bash
npx wrangler secret put DNS_API_TOKEN
```

```bash
npx wrangler secret put DNS_ZONE_ID
```

**Cloudflare API Token 的权限必须精确到最小:目标 zone 的 `Zone → DNS → Edit`,别的都不要给。**
这个 token 能改你的 DNS,泄漏它比代码里任何漏洞都危险。

`DNS_ZONE_ID` 在 Cloudflare 控制台的 zone 概览页右下角。

遗留的 `UPLOAD_TOKEN` 仅供 `scripts/upload-*.{sh,ps1}` 使用,不用可以不设。

## 7. 部署

```bash
npm run deploy
```

## 8. 验证

```bash
curl -s https://<你的域名>/api/health | head -c 400
```

健康时返回 `200` 且 `status: "ok"`。返回 **503** 时看 `problems` 数组:

| problems 值 | 含义 |
|---|---|
| `d1_unavailable` | 迁移没跑,或 `database_id` 填错 |
| `kv_unavailable` | KV 命名空间 id 填错 |
| `admin_token_missing` | 没设 `ADMIN_TOKEN`,所有管理接口会静默 401 |
| `aggregates_stale` | 聚合超过 95 分钟没更新,说明 cron 在失败 |

刚部署时聚合为空是正常的,`built_at` 为 `null` 时不会报陈旧。

确认页面由资源服务器提供(应含 CSP 头):

```bash
curl -sI https://<你的域名>/ | grep -i "content-security-policy"
```

触发首次聚合:

```bash
curl -X POST -H "authorization: Bearer <ADMIN_TOKEN>" https://<你的域名>/api/admin/rebuild
```

## 9. 让路由器指向你的实例

在 LuCI 界面或 UCI 里设置:

```bash
uci set cf_ip_speed_client.main.worker_url='https://你的域名'
uci commit cf_ip_speed_client
```

## 运维

### 观察信任模型再切换严格模式

新部署默认 `TRUST_ENFORCE=shadow`:更严格的信任判定会运行并记录结论,但不生效。
积累 1–2 周真实数据后查看差异:

```bash
curl -H "authorization: Bearer <ADMIN_TOKEN>" "https://<你的域名>/api/admin/trust-report?hours=336"
```

重点看 `geo_from_client` 占比。确认损失可接受后,在 `wrangler.jsonc` 里设
`vars.TRUST_ENFORCE = "enforce"` 并重新部署。

### 确认没有记录指向 Cloudflare 之外

```bash
curl -H "authorization: Bearer <ADMIN_TOKEN>" https://<你的域名>/api/admin/dns-audit
```

`non_cloudflare` 应为 `0`。

### 清理遗留 KV 垃圾

早期版本会为每次上传写一个 `nodes:history:<时间戳>` 键且从不删除。一次性清理:

```bash
npx wrangler kv key list --namespace-id=<你的 KV id> --prefix=nodes:history: --remote
```

确认列表后逐个 `npx wrangler kv key delete --namespace-id=<id> --remote <key>`。
新写入的历史键已带 7 天 TTL,不会再堆积。

### 部署后清除页面缓存

静态资源按部署版本化,通常不需要手动清。确有需要时:

```bash
curl -X POST -H "authorization: Bearer <ADMIN_TOKEN>" https://<你的域名>/api/admin/purge-cache
```

## 成本

在 Cloudflare 免费额度内即可运行:Workers 每天 10 万次请求、D1 每天 500 万次读,
KV 每天 10 万次读。主要变量是 `/__speedtest` 的出网流量——每个路由器每轮测速约 100 MB,
这部分不计入 Workers 请求数但会消耗带宽。
