# Getting Started

> 🌐 **English** · [Русский](Getting-Started-ru) · [中文](Getting-Started-zh)

## Install

1. Download the latest APK from the [Releases](https://github.com/Nemu-x/ClashFest/releases) page.
   - `universal` works on any device. `arm64-v8a` is smaller and fits most modern phones.
2. Open the APK and allow installation from your browser / file manager if prompted.
3. Launch **ClashFest**.

## Add your subscription

Most people connect with a **subscription URL** from their VPN provider.

1. Open the **Profiles** tab (bottom bar).
2. Tap **＋ Add subscription**.
3. Paste your subscription **URL** and confirm. ClashFest downloads the config and imports it as a profile.
   - You can also **import from a file** (a `.yaml` config) from the same sheet.
4. The new profile appears in the list. Tap it to make it **Active**.

> Subscriptions auto-update on their own interval. You can also pull to refresh or tap **Update** at any time.

## Connect

1. Go to the **Home** tab.
2. Tap the big **power button** in the middle.
3. On first connect Android asks to allow the **VPN connection** — accept it.
4. The button turns on and the status shows **Connected**. You're now routing through your active profile.

To disconnect, tap the power button again.

## The Home screen at a glance

| Element | What it does |
|---|---|
| **Power button** | Connect / disconnect the VPN |
| **↓ / ↑ speed** | Live download / upload rate while connected |
| **Mode: Rule / Global** | How traffic is routed — see [Routing & Rules](Routing-and-Rules) |
| **Active profile** | The subscription currently in use (with quota / days left) |
| **Node** | The currently selected server — tap to open the node picker |

## Next steps

- **[Profiles & Nodes](Profiles-and-Nodes)** — manage multiple subscriptions and choose servers
- **[Routing & Rules](Routing-and-Rules)** — decide what goes through the proxy
- **[Settings](Settings)** — theme, TUN stack, per-app proxy, DNS
