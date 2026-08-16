# 交接说明

> **这是一份临时工作文档。** 下面「待办」全部完成后可以删除本文件。
> 长期文档在 [architecture.md](./architecture.md) / [deploy.md](./deploy.md) / [api.md](./api.md)。

上一轮工作对本项目做了一次全面审查并执行了九阶段改造。所有改动**均未部署**——
仓库里是改好的代码,线上跑的还是旧版本。

当前状态:`npm run check`、`npm run lint`、`npm test`(27 个测试)、
`npm run sync-version:check` 全部通过。

---

## 一、这轮改了什么

### 1. 修复了一条匿名 DNS 劫持链(最重要)

改造前,任何人发一个 HTTP 请求、不需要任何凭据,就能让 `<省>.<运营商>.<根域>` 指向自己控制的 IP:

```
POST /api/public/upload
{"nickname":"任意未占用昵称","ip_version":"v4",
 "direct_check":{"egress_country":"CN","egress_region":"Guangdong",
                 "egress_org":"China Telecom","proxy_suspected":false},
 "nodes":[{"ip":"<攻击者 IP>","speed":999999,"latency":1,"colo":"HKG"}]}
```

链条:上传接口自动注册 → `applyDirectCheckGeo` 用请求体覆盖 Cloudflare 真实归属地 →
`trusted` 的三个输入全部变成客户端可控 → `speed` 无上限所以必定胜出 →
写入真实 DNS,**且全程不校验 IP 是否属于 Cloudflare**。

现在有三层独立防御,任一层单独都能拦住:

| 层 | 位置 | 作用 |
|---|---|---|
| Cloudflare 地址段白名单 | `src/cf-ranges.ts` | 非 CF 地址的节点直接丢弃;写 DNS 前二次校验 |
| 服务端硬判定 | `src/trust.ts` `serverHardVerdict()` | 只读 `request.cf`,非 CN / 云厂商 / IDC 一票否决 |
| 节点合理性上限 | `src/trust.ts` `judgeNode()` | 速度、延迟、丢包、端口、colo 越界则丢弃或降级 |

验收测试:`sh scripts/poc-upload.sh`(对本地 `wrangler dev` 运行,应输出 `PoC is inert.`)。

**⚠️ 白名单必须取并集。** 客户端 `ip.txt` 里的 `104.16.0.0/12` 比 Cloudflare 官方列表更宽,
只用官方列表会**静默拒绝**所有在 `104.28.0.0/14`–`104.31.0.0/16` 测出最优 IP 的真实路由器。
测试里有「零误杀证明」守着这一点,不要改成只用官方列表。

### 2. 修复了持续三周的线上 DNS 故障

生产 DNS 同步 **2026-07-08 起零成功**:`dns_updates` 有 178,197 条 `list_failed`,全是
Cloudflare 10429 限流。成因是每次上传触发全量对账、每个 hostname 单独 LIST(约 90 次/轮),
而 30 分钟节流以 `status='success'` 为准——**一旦全失败节流永不生效**,形成自持风暴。

修复:整 zone 单次 LIST、10429 熔断退避(状态存 `system_state`)、节流改以「尝试」为准、
DNS 对账仅由 cron 执行。单次上传从约 180 次出站请求降到 4 次操作。

### 3. 其余八个阶段

| 阶段 | 内容 |
|---|---|
| 0 | 日志采样率 0.1→1、cron 改 `await`、`parseLimit` 修 500、KV 加 TTL、删死代码 |
| 2 | `migrations/0005`、限流绑定 + 按网段日配额、保留真实客户端 IP、管理端信任报告与 DNS 审计 |
| 3 | vitest + Miniflare D1 脚手架、聚合 SQL 重写(修 5 个缺陷)、原子重建、重建租约 |
| 4 | 数据保留任务、`/api/health` 覆盖 D1 并在降级时 503、缓存清除范围修正 |
| 5 | `decideTrust` 影子模式、多设备互证 R1/R2/R3、DNS churn 抑制、省份识别分词修正 |
| 6 | 面板迁 Workers 静态资源、消除双份副本与转义陷阱、修监听器泄漏、CSP 与无障碍 |
| 7 | 遗留接口埋点、消除 10 处重复定义、oxlint + shellcheck 接入 CI |
| 8 | 版本单一来源、安装器 TLS/校验和/`mipsel_24kc`、客户端 retry 与 token 清理、LuCI 状态谎报 |
| 9 | deploy / api / architecture / CONTRIBUTING / SECURITY / CHANGELOG |

完整清单见 [CHANGELOG.md](../CHANGELOG.md) 的 `[Unreleased]`。

---

## 二、必须遵守的约束

违反这些会静默破坏东西,请务必先读:

1. **`ctx.waitUntil` 只能出现在 `src/observability.ts`。** 其他地方用 `backgroundTask()`。
   裸 `waitUntil` 在响应返回后才 settle,顶层 try/catch 抓不到,失败完全静默。
   测试里有断言守着。

2. **`src/trust.ts` 与 `src/cf-ranges.ts` 保持纯函数。** 它们决定什么能操纵真实 DNS,
   必须能零基础设施穷举测试。

3. **迁移只增不改。** 已应用的迁移文件不能重写。测试禁止 `DROP TABLE` / `DROP COLUMN`。

4. **保留清理必须先删 `node_results` 再删 `uploads`。** D1 会强制外键。

5. **LuCI 资源必须纯 ASCII**,中文用 `\uXXXX`。CI 会检查。

6. **不要写「源码文本匹配」型测试。** 本项目原有 24 条 `assert.match(sourceText, /.../)`,
   它们在每次无害重构时失败却抓不到 bug,已全部移除。写行为测试。

7. **面板页面只有 `public/` 一份。** 不要再在 Worker 里内嵌 HTML——
   原先 `src/html.ts` 与 `preview-ui/index.html` 是两份转义规则相反的 900 行副本。

8. **图标是生成的。** 用了新 `ri-*` 类之后跑 `npm run build:icons`,CI 会检查是否最新。

### 已知的本地开发限制

启用 `assets` 绑定后,`curl http://127.0.0.1:8787/cdn-cgi/handler/scheduled` 返回 **500**
且 worker 一行日志都不产生。这是 wrangler dev 中间件在 worker 路由前拦截 `/cdn-cgi/` 导致的,
把 `/cdn-cgi/*` 加进 `run_worker_first` **无效**(已试过)。

**只影响本地。** 已验证:临时移除 `assets` 块后同一端点返回 200 且全流程跑通。
真实 cron 由运行时直接调用 `scheduled()`,不走 HTTP。

本地验证 cron 请跑
`npx vitest run --project integration test/integration/support.test.ts`
里的「runs the whole scheduled sequence」,**不要**去打那个端点然后以为 cron 坏了。

---

## 三、待办

### A. 部署(按风险排序,这是最紧要的)

所有代码改动都还没上线。建议一次性部署,但按下面顺序验证:

1. **先跑迁移**:`npm run d1:migrate:remote`。0005 不应用的话 Worker 每个请求都 500。
2. **部署**:`npm run deploy`。
3. **验证静态资源路由**——这是本次唯一有实际风险的改动:
   ```bash
   curl -sI https://cf.6610000.xyz/ | grep -i content-security-policy
   ```
   ```bash
   curl -s -o /dev/null -w '%{http_code}\n' https://cf.6610000.xyz/api/public/latest
   ```
   页面应由资源服务器提供(带 CSP 头),API 应仍是 200。
   **若 `run_worker_first` 未生效,API 会 404** —— 那就立刻回滚。
4. **确认没有被投毒的记录**:
   ```bash
   curl -H "authorization: Bearer $ADMIN_TOKEN" https://cf.6610000.xyz/api/admin/dns-audit
   ```
   `non_cloudflare` 应为 `0`。聚合窗口是 24 小时,攻击者此前插入的行可能还活着。
5. **确认 DNS 风暴停止**:观察 `dns_updates` 是否不再暴涨,`dns_sync_complete` 是否出现。
6. **健康检查**:`curl https://cf.6610000.xyz/api/health`,降级时返回 503 并在 `problems` 里说明原因。

### B. 重新发一个 Release(部署后尽快)

`sync-version` 把 `PKG_VERSION` 对齐到了 `0.1.5`,而**已发布的 v0.1.5 资源文件名仍是
`0.1.0-2` / `0.1.0-r2`**。在重新构建发布匹配的资源之前,安装脚本会 404。

- 临时绕过:`PKG_VERSION=0.1.0 sh install-openwrt.sh`
- 正解:跑 `openwrt-packages.yml` 工作流重新构建并发布 v0.1.5(或用 `npm version patch` 切到 v0.1.6)
- 顺便把 `SHA256SUMS` 作为 release asset 一起发布——安装器已支持校验(缺失时降级为跳过)

### C. 两周后:删除遗留接口(阶段 7B)

五个遗留端点(`/api/nodes`、`/api/raw`、`/api/history`、`/api/mappings`、`/api/upload`)
现在带 `Deprecation`/`Sunset` 头并记 `legacy_endpoint_used` 日志。

两周后查日志,确认除自己的脚本外无人调用,然后:

- 删除这五个端点、`src/storage.ts`、`DOMAIN_CT/CM/CU` 变量
- 把 `scripts/upload-linux.sh` / `upload-windows.ps1` 改写到 `/api/public/upload`
  (注册一次、本地缓存 `device_token`),或直接删除
- 删除 `UPLOAD_TOKEN` secret,顺带修掉 `scripts/example-crontab.txt` 通过 `ps` 泄漏 token 的问题
- 连带删除:`buildDataset`/`buildStats`/`isCarrier`/`isIpAddress`、
  `HistorySummary`/`NodesDataset`/`NodesStats`/`DomainMapping` 类型
- `DNS_ZONE_ID` 从 `secrets` 移到 `vars`(它不是密钥)

预计净减约 350 行代码和一个密钥。

> `buildStats` 里有个哨兵值 bug(`utils.ts`,真实的 0 ms 延迟与「未设置」无法区分),
> 它是被删掉而不是被修复的——不用单独处理。

### D. 观察 1–2 周后:切换信任模型到 enforce

`TRUST_ENFORCE` 默认 `shadow`,更严格的 `decideTrust` 会运行并记录结论但不生效。
差异记在 `trust_shadow_divergence` 日志和 `uploads.trust_level` / `geo_source` 列里。

```bash
curl -H "authorization: Bearer $ADMIN_TOKEN" "https://cf.6610000.xyz/api/admin/trust-report?hours=336"
```

**重点看 `geo_from_client` 的占比,特别是 `ip_version='v6'` 的行。** 这是全计划中兼容性风险
最高的一处:移除客户端 `egress_org` → 运营商的覆盖后,`cf.asOrganization` 数据稀疏的 v6 上传
可能失去归属。确认损失可接受后,在 `wrangler.jsonc` 设 `vars.TRUST_ENFORCE = "enforce"` 并部署。

### E. 零散收尾

| 事项 | 说明 |
|---|---|
| shellcheck 转阻塞 | CI 里现为 `continue-on-error: true`。跑一轮,把有意为之的告警记进 `.shellcheckrc`,修掉真问题,再去掉该标记 |
| 清理 KV 存量垃圾 | 早期版本写的 `nodes:history:*` 键从不删除。用 wrangler CLI 一次性清理,步骤见 [deploy.md](./deploy.md#清理遗留-kv-垃圾) |
| 删除空目录与残留 | `.agents/`、`.codex/` 是空目录;`output/`、`.playwright-cli/` 是约 62 MB 的构建调试残留(已 gitignore) |
| 轮换 AGENTS.md 里的 token | 该文件含明文 Cloudflare API Token。已确认**未进入 git 历史**,且已加进 `.gitignore`。实测该 token 无 DNS 权限,但有 `worker:edit`,能替换线上 Worker 并读出全部 secrets,仍需吊销 |
| LuCI 的 CSS/DOM 手术 | 140 条 CSS-in-JS 规则叠了三代 `!important`,还对 LuCI 生成的 DOM 做外科手术(7 个硬编码选择器任一失配就整体放弃)。确实糟糕但能用,改动需真机验证,本轮只修了两个说谎的 bug。**除非决定放弃 Figma 像素对齐,否则不要动** |

### F. 可选增强(计划里列为「阶段 8+」)

新增 `GET /api/public/attest`:客户端在**将要测速的同一接口/协议族**上调用,
服务端返回自己观测到的 `(prefix, colo, asn, province, carrier)` 的 HMAC 签名(有效期 2 小时)。
上传时附带,验签后该归属地即为 `geo_source:'attested'`、上限 `confirmed`。

这消除了信任 `direct_check` 任何字段的最后一个正当理由,也让 `colo` 变得不可伪造。
老客户端不受影响——大部分现网设备的 `cf.region` 本就有值,走 `geo_source:'cf'` 保持 `confirmed`。

需要新增 `ATTEST_SECRET` secret,以及客户端 v0.2.0(约 10 行 sh)。

---

## 四、怎么验证你的改动

```bash
npm run check && npm run lint && npm test
```

```bash
npm run d1:migrate:local && npx wrangler dev
```

```bash
sh scripts/poc-upload.sh
```

测试分两个 project:`test/unit/`(Node,纯函数与结构不变式)与
`test/integration/`(workerd + Miniflare 真实 D1/KV)。集成测试会自动应用全部迁移,
所以迁移里的语法错误会直接让测试失败。

改动 `src/trust.ts`、`src/cf-ranges.ts`、`src/dns.ts` 或聚合查询时,请说明:
攻击者能做什么(具体到一次 HTTP 请求)、哪一层拦住了它、对应测试在哪。
