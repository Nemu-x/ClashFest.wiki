# Troubleshooting

> 🌐 **English** · [Русский](Troubleshooting-ru) · [中文](Troubleshooting-zh)

What error messages mean and what to do. Some messages carry a stable code like `[E-20]` — that code is the fastest thing to tell your provider's support.

## Error codes

| Code | Message says | What actually happened | What to do |
|---|---|---|---|
| **E-10** | server returned an empty response | The panel answered, but with nothing in it | Try again later; if it persists, contact your provider |
| **E-11** | server returned a web page, not a config | You got an HTML error / rate-limit page instead of YAML | Wait a minute and retry; check the link is the *subscription* URL, not the dashboard page |
| **E-20** | couldn't reach the subscription server | DNS/TLS/connect failed — network problem or the host is blocked | Check your connection; try another network; the panel's domain may be blocked in your region |
| **E-30** | subscription is age-encrypted, key missing or wrong | The body is encrypted and the app has no (or a wrong) decryption key | Import the **full** link from your dashboard (it carries the key after `#`), or set **Profile properties → Age secret key**. See [Encrypted Subscriptions](Encrypted-Subscriptions) |


### Config script errors

These come from a [config script](Config-Scripts) on the profile, not from downloading anything. **A failing script never breaks your tunnel** — the app rebuilds the config without it and carries on. Open **Profiles → ⋮ → Config script** and tap **Check** to see the cause.

| Code | Message says | What actually happened | What to do |
|---|---|---|---|
| **E-60** | syntax error | The script could not be parsed | Fix the syntax; **Check** points at the failure |
| **E-61** | the script must define `function main(config)` | The script parses but has no `main` | Wrap your code in `function main(config) { … return config }` |
| **E-62** | the script stopped with an error | `main()` threw while running | Usually a missing key — guard with `config.dns = config.dns || {}` |
| **E-63** | `main()` must return the config object | Nothing returned, or something that is not a config | End the function with `return config` |
| **E-64** | the script took too long and was stopped | It ran past 3 seconds — almost always an endless loop | Look for a `while` / `for` that never finishes |
| **E-65** | the script produced too large a config | The returned config is implausibly large | Check for a loop that keeps appending to a list |

## Common situations

### REALITY nodes don't connect

Xray servers come in two kinds: 24.x drops a handshake with the post-quantum key share, 26.9+ requires it. Since 1.2.2 the app works this out per server.

- Check **Settings → Network → REALITY: ML-KEM key share** is on **Auto** (the default). Give a failing node a second try: Auto switches after one failure and remembers what worked.
- Your provider says all their servers are new (26.9+)? Pick **Always**. All old? Pick **Never**.
- Still nothing: tap **Update** on the profile and send your provider a Logs screenshot from the moment you connect.

### Import succeeds, but nothing works after connecting

The most common cause: the subscription pulls its **rule lists through a proxy** (`proxy:` field in rule-providers) and that proxy node is down or unreachable. The app connects, but the rules stay empty and traffic goes nowhere.

- Open **Logs** and look for lines like `initial rule provider … error` or `dial … i/o timeout` — the address in the `dial` line tells you *which node* couldn't be reached.
- Pick a different node / check with your provider that the server is up, then reconnect.

### “Run timed out” right after adding a subscription

Same family as above: a rule source couldn't be downloaded in time (blocked host or a dead node in the middle). The subscription itself downloaded fine. Reconnect once the node is reachable — rule sources also retry in the background.

### The engine rejected this configuration

The subscription's YAML is genuinely invalid (the message quotes the exact reason, e.g. `proxy 'X' not found`). This is a problem in the config your panel serves — forward the message to your provider.

### Quota / expiry on the profile card looks stale

Usage numbers come from the same download as the config. Pull-to-refresh the profile; if the panel doesn't send `subscription-userinfo`, the previous numbers are kept rather than zeroed.

## Reading Logs

**Logs** (in the app) shows the engine's own messages. When reporting a problem, a screenshot of the seconds around connect/import is worth more than any description:

- `[TCP] dial <group> … error: <ip>:<port> … i/o timeout` — the node `<ip>` is unreachable
- `initial rule provider <name> error` — a rule list failed to download
- `decrypt config error` / `[E-30]` — encryption key missing or wrong
