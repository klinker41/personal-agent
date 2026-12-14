---
topic: crowdsec-unifi-bouncer
category: knowledge
tags: [knowledge, crowdsec-unifi-bouncer]
updated_at: 2026-12-14T07:01:01.203167+00:00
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
