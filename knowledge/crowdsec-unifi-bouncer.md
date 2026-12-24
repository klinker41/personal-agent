---
topic: crowdsec-unifi-bouncer
category: knowledge
tags: [knowledge, crowdsec-unifi-bouncer]
updated_at: 2026-12-24T07:01:41.295148+00:00
confidence: 0.95
---

# Knowledge: Crowdsec-Unifi-Bouncer

- During a UniFi Cloud Key Plus (UCK G2 Plus) reboot or update (~4-5 minutes),
`cs-unifi-bouncer` crash-loops through a predictable sequence:
`no route to host`, then `connection refused` on port 443, then UniFi OS portal
HTML responses (including on `/proxy/network/status`) while the UniFi Network
app finishes initializing.
- Once the UniFi Network API finishes booting, `cs-unifi-bouncer` recovers and
resumes syncing firewall groups; restarting the container via Komodo clears
Docker restart backoff if needed.

- Enabling DISABLE_ONLINE_API=false with the CAPI bouncer origin pulls the
CrowdSec Community Blocklist and pushes cs-unifi-bouncer-ipv4-* lists to UniFi.
- Behind NPM, set IMMICH_TRUSTED_PROXIES=172.16.0.0/12,192.168.1.95 so Immich
logs real client IPs for CrowdSec parsing.

- When CrowdSec restarts and loads the community blocklist (~15,000 entries),
cs-unifi-bouncer may briefly restart-loop (exit code 0) waiting for LAPI,
triggering transient Komodo Unhealthy alerts before self-resolving once LAPI
responds and UniFi firewall groups reconcile.
- CrowdSec logs a warning when SQLite is not using WAL mode ('sqlite is not
using WAL mode, LAPI might become unresponsive when inserting the community
blocklist'); enabling SQLite WAL mode in CrowdSec's config can reduce LAPI
startup delays during blocklist inserts.

- Open admin browser tabs (such as Sonarr `/api/v5/...` or Antigravity
ConnectRPC `/exa.language_server_pb.LanguageServerService/*`) firing bursts of
requests while off VPN hit NPM's `admin_allowlist.conf` `403` response, tripping
`crowdsecurity/http-probing` (>10 distinct paths returning `400`/`403`/`404`)
and causing `cs-unifi-bouncer` to block the entire WAN IP in UniFi firewall
group `cs-unifi-bouncer-ipv4-1` (affecting public services too).
- Verify active local/manual CrowdSec bans using
`cscli decisions list --origin crowdsec` and
`cscli decisions list --origin cscli`; after deletion, `cs-unifi-bouncer`
reconciles the removal and posts the updated firewall group.
