# 设置

> 🌐 [English](Settings) · [Русский](Settings-ru) · **中文**

## 外观 / 主题

- **深色 / 浅色 / 自动** —— 默认跟随系统（`自动`），或强制其一。
- **调色板与强调色** —— 选择预设调色板或**自定义强调色**（色轮 + 十六进制）。
- **Material You** —— 使用系统动态取色（Android 12+）。
- **纯黑（OLED）** —— 深色模式下的纯黑表面，省 OLED 电量。

## 网络

- **TUN 栈** —— VPN 隧道如何处理数据包：
  - **System**（默认）—— 内核栈；最省电，断连时拆除最快。
  - **自动** —— 采用你订阅配置中声明的 `tun.stack`。
  - **gVisor** —— 用户态网络栈；兼容性最广，CPU/电量开销较高。
  - **Mixed** —— TCP 用 gVisor，UDP 用 system。
  - 运营商可通过 `X-Network-Stack` 头为某订阅锁定栈，会覆盖你的选择。连接时该行显示生效的栈，例如 `Auto: gvisor` 或 `由运营商设置：mixed`。
- **分应用代理（Access Control）** —— 选择哪些应用走 VPN（允许列表或拒绝列表）。可用于排除银行类应用，或仅包含浏览器。

## DNS 与 Hosts

按配置文件控制 Mihomo 的 `dns:` 块 —— 直连与代理查询的 nameserver、fake-ip 模式、hosts 覆盖等。位于实验性开关之后；更改会写回配置并在订阅更新时保留。

## 专家功能

主开关会开放高级工具：

- **Config override** —— 面向生效配置的结构化编辑器。
- **find-process-mode**、geo 数据源及其他引擎级选项。

如果只想用基础功能，保持关闭即可。

## Companion / 电视遥控

通过 LAN 配对并控制另一台 ClashFest 实例的入口 —— 见 **[电视遥控与 Companion](Companion-Remote-zh)**。

## 关于与更新

- **检查更新** —— 手动检查并弹出应用内对话框；有新版本时主页会亮起提示徽标。
- **关于** —— 版本、许可证，以及（当订阅被品牌化时）运营方信息，始终带有固定的 `— powered by ClashFest` 一行。

## 相关

- [快速上手](Getting-Started-zh)
- [路由与规则](Routing-and-Rules-zh)
