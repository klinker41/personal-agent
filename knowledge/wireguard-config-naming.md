---
topic: wireguard-config-naming
category: knowledge
tags: [knowledge, wireguard-config-naming]
updated_at: 2026-12-21T07:03:33.266844+00:00
confidence: 0.95
---

# Knowledge: Wireguard-Config-Naming

- WireGuard derives the tunnel interface name from the .conf filename; on
Android/Linux it rejects spaces/special characters (only letters, numbers, -, _)
and names longer than 15 characters excluding .conf, so UniFi exports often need
renaming (e.g., estes-vpn.conf).
