# ClashFest Wiki

> 🌐 [English](Home) · [Русский](Home-ru) · **中文**

**ClashFest** 是一个面向 Clash.Meta / Mihomo 代理内核的现代 Android 客户端 —— 经过重新品牌化与界面重设计的分支，专注于简洁的 UI、可靠的订阅体验，以及一流的运营方品牌定制。

本 Wiki 分为三个部分：

---

## 📱 面向用户

第一次使用 ClashFest？从这里开始。

- **[快速上手](Getting-Started-zh)** —— 安装、导入订阅、连接
- **[配置与节点](Profiles-and-Nodes-zh)** —— 管理订阅、选择节点、Rule 与 Global
- **[路由与规则](Routing-and-Rules-zh)** —— 流量如何路由以及如何自定义
- **[设置](Settings-zh)** —— 主题、TUN 栈、分应用代理、DNS
- **[深度链接](Deep-Links-zh)** —— 通过 `clashfest://` 链接导入订阅
- **[加密订阅](Encrypted-Subscriptions-zh)** —— age 加密配置、单链接密钥下发
- **[配置脚本](Config-Scripts-zh)** —— 用 JavaScript 重写配置，且在每次更新后保留
- **[故障排查](Troubleshooting-zh)** —— 错误代码（E-10…E-30）与常见情况

## 🏢 面向运营方

以**你自己**的品牌分发 ClashFest —— 徽标、配色、链接、按用户上下文 —— 全部通过订阅 URL 上的 HTTP 响应头实现。

- **[Operator API — 概览](Operator-API-zh)** —— 是什么以及为什么用响应头
- **[快速开始](Operator-API-Quick-Start-zh)** —— 最小化品牌定制，各面板配置
- **[响应头参考](Operator-API-Headers-zh)** —— 每一个 `X-Brand-*`
- **[模板变量](Operator-API-Template-Variables-zh)** —— `{{USERNAME}}`、`{{DAYS_LEFT}}` 等
- **[安全](Operator-API-Security-zh)** —— 校验、限制、SSRF 防护

## 📺 Companion / 电视遥控

在同一局域网内，用手机控制另一台设备（例如 Android TV）上的 ClashFest。

- **[电视遥控与 Companion](Companion-Remote-zh)** —— 配对、QR / PIN、分享订阅

---

> ClashFest 基于 [Mihomo](https://github.com/MetaCubeX/mihomo) 内核，衍生自 ClashMetaForAndroid。应用身份（启动器图标、包名）始终可见 —— 品牌定制只改变用户在屏幕上看到的内容，而非应用本身。
