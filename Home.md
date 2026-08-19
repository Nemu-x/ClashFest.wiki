# ClashFest Wiki

> 🌐 **English** · [Русский](Home-ru) · [中文](Home-zh)

**ClashFest** is a modern Android client for the Clash.Meta / Mihomo proxy core — a rebranded, redesigned fork focused on a clean UI, reliable subscriptions, and first-class operator branding.

This wiki has three sections:

---

## 📱 For users

New to ClashFest? Start here.

- **[Getting Started](Getting-Started)** — install, import your subscription, connect
- **[Profiles & Nodes](Profiles-and-Nodes)** — manage subscriptions, pick nodes, Rule vs Global
- **[Routing & Rules](Routing-and-Rules)** — how traffic is routed and how to customise it
- **[Settings](Settings)** — theme, TUN stack, per-app proxy, DNS
- **[Deep Links](Deep-Links)** — import a subscription via `clashfest://` links
- **[Encrypted Subscriptions](Encrypted-Subscriptions)** — age-encrypted configs, one-link key delivery
- **[Config Scripts](Config-Scripts)** — rewrite your config with JavaScript, surviving every update
- **[Troubleshooting](Troubleshooting)** — error codes (E-10…E-30) and common situations

## 🏢 For operators

Ship ClashFest branded as **your** service — logo, colors, links, per-user context — all through HTTP headers on your subscription URL.

- **[Operator API — Overview](Operator-API)** — what it is and why headers
- **[Quick Start](Operator-API-Quick-Start)** — minimum branding in 3 headers, per-panel setup
- **[Header Reference](Operator-API-Headers)** — every `X-Brand-*` header
- **[Template Variables](Operator-API-Template-Variables)** — `{{USERNAME}}`, `{{DAYS_LEFT}}`, …
- **[Security](Operator-API-Security)** — validation, limits, SSRF protection

## 📺 Companion / TV remote

Control a ClashFest instance (e.g. on Android TV) from your phone over the local network.

- **[TV Remote & Companion](Companion-Remote)** — pairing, QR / PIN, sharing a subscription

---

> ClashFest is built on the [Mihomo](https://github.com/MetaCubeX/mihomo) core and derives from ClashMetaForAndroid. The app identity (launcher icon, package name) is always visible — branding customises what the user sees on screen, never what the app *is*.
