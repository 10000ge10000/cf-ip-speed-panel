# 给 Codex 的提示词

复制下面整段发给 Codex。任务完成后本文件可与 `handoff.md` 一起删除。

---

```
你接手 cf-ip-speed-panel 的收尾工作。这是一个跑在 Cloudflare Workers 上的
Cloudflare 优选 IP 众测平台:OpenWrt 路由器上报测速结果,服务端按省份和运营商聚合,
并自动写入真实 DNS 记录(gd.ct.6610000.xyz 这类),终端用户把流量指向这些域名。

**先读 docs/handoff.md,再动手。** 那份文档写了上一轮改了什么、有哪些必须遵守的约束、
以及待办清单。不要跳过「必须遵守的约束」那一节——违反它们会静默破坏东西。

## 背景要点

上一轮做了一次全面审查并执行了九阶段改造,**代码全部改好但一行都还没部署**。
其中两件事最重要:

1. 修复了一条匿名 DNS 劫持链——此前任何人无需凭据就能让任意
   <省>.<运营商>.<根域> 指向自己的 IP。现在有三层独立防御。
2. 修复了自 2026-07-08 起持续三周的线上 DNS 限流风暴(178,197 条失败调用)。

现状:npm run check / npm run lint / npm test(27 个测试)/ npm run sync-version:check
全部通过。

## 你的任务,按顺序

### 1. 部署并验证(最紧要)

按 docs/handoff.md「三、待办 → A. 部署」的六步做。**第 3 步是唯一有实际风险的地方**:
这轮把面板从 Worker 内嵌 HTML 迁到了 Workers 静态资源,如果 run_worker_first 没生效,
/api/* 会全部 404。验证不过就立刻回滚,不要继续往下走。

部署前必须先跑 npm run d1:migrate:remote(0005 迁移),否则每个请求都 500。

### 2. 重新发一个 Release

sync-version 把 PKG_VERSION 对齐到了 0.1.5,但已发布的 v0.1.5 资源文件名还是 0.1.0-2,
所以安装脚本现在会 404。跑 openwrt-packages.yml 重新构建发布,并把 SHA256SUMS
一起作为 release asset 发出去(安装器已支持校验)。

### 3. 两周后的两件事(到时间再做,现在只记着)

- 删除遗留 KV 接口(handoff.md 的 C 节)。先查 legacy_endpoint_used 日志确认无人调用。
- 把信任模型从 shadow 切到 enforce(handoff.md 的 D 节)。
  **切换前必须先读 /api/admin/trust-report,重点看 v6 的 geo_from_client 占比**,
  这是全计划里兼容性风险最高的一处。

### 4. 零散收尾

handoff.md 的 E 节:shellcheck 转阻塞、清理 KV 存量垃圾、删空目录、轮换 AGENTS.md 里的 token。
LuCI 的 CSS/DOM 手术那条**明确不要动**,除非用户主动要求。

## 工作方式

- 每次改动后跑 npm run check && npm run lint && npm test
- 改 src/trust.ts、src/cf-ranges.ts、src/dns.ts 或聚合查询时,说明:
  攻击者能做什么(具体到一次 HTTP 请求)、哪一层拦住了它、对应测试在哪
- 写行为测试,不要写 assert.match(源码文本, /.../) 这类断言。
  本项目原有 24 条那种断言,在无害重构时失败却抓不到 bug,已全部移除
- 本地验证 cron **不要**打 /cdn-cgi/handler/scheduled。启用 assets 绑定后
  wrangler dev 会让它返回 500 且不产生任何日志,这是 wrangler 的限制不是代码问题
  (已验证)。跑 test/integration/support.test.ts 里的
  「runs the whole scheduled sequence」代替

## 需要问用户的

- 部署是你执行还是用户自己执行(涉及生产环境和 secrets)
- Release 重新发布用 v0.1.5 覆盖还是切 v0.1.6
- 遗留接口两周观察期从哪天算起

不确定的时候问,不要替用户决定生产环境的事。
```
