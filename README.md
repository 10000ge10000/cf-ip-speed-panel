# Cloudflare IP 优选助手 (已归档 / Archived)

[![Blog](https://img.shields.io/badge/Blog-910501.xyz-orange)](https://blog.910501.xyz/)
[![Bilibili](https://img.shields.io/badge/B%E7%AB%99-59438380-00a1d6?logo=bilibili)](https://space.bilibili.com/59438380)
[![YouTube](https://img.shields.io/badge/YouTube-10000%20AI%20Share-ff0000?logo=youtube&logoColor=white)](https://www.youtube.com/channel/UCqgvZnCN9-9pZcL4SWxmnDw)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

> [!IMPORTANT]
> **项目终止维护与归档公告 (Project Sunset & Archive Notice)**
> 
> 本项目因平台政策变动、网络环境变化及不可抗力因素，现已**正式停止维护并封存归档**。
> 公开众测节点数据上报、DNS 自动优选同步及在线面板服务均已停用。

---

## 为什么停止维护？

### 1. 平台服务条款合规约束（Cloudflare ToS 限制）
Cloudflare 在最新的服务条款（*Self-Serve Subscription Agreement* 第 2.2.1 节）中，已明确将“直接或间接将代理域名流量发送至未分配 IP 地址”（即自定义优选 IP）以及“利用边缘网络提供代理/VPN 服务”列入限制与违规行为。继续运营自动化优选面板存在引发账号封禁、域名被列入黑名单及证书撤销的合规风险。

### 2. 外部网络环境与不可抗力因素
近年来国内运营商与主干网对 Cloudflare Anycast 节点及各类优选 IP 段的干扰、QoS 限速及阻断策略持续升级，优选节点的存活周期与连通稳定性大幅下降，常态化维护成本极高且用户体验不可逆退化。

### 3. 历史使命已圆满达成
「Cloudflare IP 优选助手」作为面向 OpenWrt 的分布式众测探索项目，已完整实现了 **“路由器自动直连测速 → 排除代理污染 → 智能识别省份/运营商 → 服务端可信聚合 → Cloudflare 边缘 DNS 自动化写回”** 的全链路技术方案验证。

---

## 历史源码与分支说明

为保留技术实践资料供开发者学习与交流，**本项目全部完整代码已迁移并封存在 `archive` 分支中**：

* 📦 **完整历史代码库**：[查看 `archive` 归档分支](https://github.com/10000ge10000/cf-ip-speed-panel/tree/archive)
  * `openwrt-packages/`：OpenWrt 客户端与 LuCI 控制面板源码
  * `src/`：Cloudflare Workers 服务端、D1 数据库操作与 DNS 调度逻辑
  * `scripts/`：客户端一键安装、环境检测与维护脚本
  * `migrations/`：D1 数据库结构与迁移文件

---

## 致谢

衷心感谢所有曾经部署 OpenWrt 插件、贡献日常测速数据以及参与项目测试的极客伙伴！感谢大家在开源技术探索之路上的同行与支持。

---

### 更多内容与交流
- 个人博客：[910501.xyz](https://blog.910501.xyz/)
- 哔哩哔哩：[一万AI分享](https://space.bilibili.com/59438380)
- YouTube：[10000 AI Share](https://www.youtube.com/channel/UCqgvZnCN9-9pZcL4SWxmnDw)
