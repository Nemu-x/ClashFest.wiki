# Settings

> 🌐 **English** · [Русский](Settings-ru) · [中文](Settings-zh)

## Appearance / Theme

- **Dark / Light / Auto** — follows the system by default (`Auto`), or force one.
- **Palette & accent** — pick a preset palette or a **custom accent color** (color wheel + hex).
- **Material You** — use the system's dynamic colors (Android 12+).
- **Pure black (OLED)** — true-black surfaces in dark mode, easy on OLED battery.

## Network

- **TUN stack** — how the VPN tunnel processes packets:
  - **System** (default) — kernel stack; lightest on battery and fastest to tear down on disconnect.
  - **Auto** — follows the `tun.stack` declared in your subscription's config.
  - **gVisor** — userspace network stack; broadest compatibility, higher CPU/battery.
  - **Mixed** — gVisor for TCP, system for UDP.
  - **MIPS (mihomo)** — mihomo's own pure-Go userspace stack, the engine's default since 1.19.32.
  - An operator can lock the stack for a subscription via the `X-Network-Stack` header, which overrides your choice (`X-Network-Stack: auto` locks it to the stack in the subscription's config). While connected the row shows the effective stack, e.g. `Auto: gvisor` or `Set by operator: mixed`.
- **TCP congestion control** (since 1.5.1) — shown only while the MIPS stack is in use: **Auto** (default), **CUBIC**, **Reno**, **BBR**, **BBRv3**. Auto follows `tun.congestion-controller` in your subscription's config, else CUBIC. Your own pick wins over the config.
- **REALITY: ML-KEM key share** — how REALITY nodes greet Xray servers. **Auto** (default) tries the classic handshake, switches after a failure and remembers what works for each server, so subscriptions that mix old (24.x) and new (26.9+) Xray servers just work. **Always** / **Never** force one side; use them only if your provider says so.
- **REALITY: client version** — the version reported to servers that only accept certain clients (`minClientVer`). Leave it empty for the default.
- **App Routing** — choose which apps use the VPN: **All**, **VPN** (only the ticked apps use the tunnel) or **Bypass** (the ticked apps skip it). Also under **Routing → App Routing**, with search and regional bypass presets (local banks and services outside the tunnel).

## App: connecting automatically

Under **Settings → App** (since 1.5.0):

- **Connect when the device starts** — connects on every device start. Unlike **Auto Restart**, which only restores a VPN that was running when the device shut down, this one also connects after the VPN was turned off. The VPN permission must have been granted once (connect from the app the first time).
- **Connect when the app opens** — opening the app connects right away, as if you tapped Connect.
- Your provider can turn these on by default for its subscription (the `X-Auto-Connect` header, handy on TVs). Once you flip a switch yourself, your choice wins.

## DNS & Hosts

Per-profile control over the Mihomo `dns:` block — nameservers for direct vs. proxied lookups, fake-ip mode, hosts overrides, and more. Turned on with its own toggle; changes are written back into the config and preserved across subscription updates.

## Expert features

A master toggle exposes advanced tooling:

- **Config override** — a structured editor over the effective config.
- **find-process-mode**, geo data source, and other engine-level knobs.

Keep this off if you just want the basics.

## Companion / TV remote

Entry point to pair with and control another ClashFest instance over LAN — see **[TV Remote & Companion](Companion-Remote)**.

## About & updates

- **Check for updates** — manual check with an in-app dialog; a badge lights on Home when a new release is available.
- **About** — version, licenses, and (when a subscription is branded) the operator's info, always with the fixed `— powered by ClashFest` line.

## Related

- [Getting Started](Getting-Started)
- [Routing & Rules](Routing-and-Rules)
