---
topic: unraid-notification-monitoring
category: knowledge
tags: [knowledge, unraid-notification-monitoring]
updated_at: 2026-12-23T07:33:39.126171+00:00
compacted_at: 2026-12-23T07:33:39.126171+00:00
compacted_bullets: 12
compacted_chars: 2310
confidence: 0.95
---

# Knowledge: Unraid-Notification-Monitoring

## Uptime Kuma Behavior

- Keyword monitors tracking Unraid notifications (e.g., `Seedbox Notifications`,
  `AIbox Notifications`) remain DOWN after transient issues self-resolve because
  Unraid keeps notices unread until explicitly dismissed.
- `uptime.klinker.computer` is hosted remotely and probes Cabin services
  (`*.klinker-cabin.computer`) over WAN. Remote WAN or WireGuard outages cause
  false-positive `timeout of 48000ms exceeded` Down alerts across Cabin monitors
  while `kuma_get_monitors` itself times out (`HTTP 0`).

## Cabin UPS Topology (`apcupsd`)

- `unraid-nas` (`192.168.1.95`) is the network UPS master (`unraid-server`)
  hosting the Eaton 5SC UPS.
- `unraid-seedbox` (`192.168.1.46`) and `unraid-aibox` (`192.168.1.57`,
  `STATUS: ONLINE SLAVE`) monitor it as network slaves via `apcupsd`.
- On `unraid-seedbox`, UPS power-failure and recovery INFO notifications may
  literally report `UPS Not found` instead of the configured UPS name.

## Power Outages & Shutdown Diagnostics

- During utility outages, `unraid-nas` logs `Power failure on UPS unraid-server.
  Running on batteries.`, followed shortly by `unraid-seedbox` logging
  `Power failure on UPS Not found. Running on batteries.`.
- `unraid-seedbox` uses a ~10-minute (observed ~8–9 min) time-on-battery
  threshold to shut down gracefully early and preserve runtime for `unraid-nas`
  and core networking equipment. Check `unraid-nas` for an active `UPS Alert` to
  distinguish a graceful UPS shutdown from a host or network crash.
- A `/boot/config/forcesync` file with a recent boot-time timestamp confirms an
  unclean shutdown on Unraid hosts.
- When `unraid-aibox` (`192.168.1.57`) is offline, Unraid GraphQL API calls
  return HTTP 502 Bad Gateway via `nginx-proxy-manager` proxy host `60.conf`
  (forwarding to `192.168.1.57:443`).

## Notification Triage Rules

- Transient UPS communication blips (e.g., 5-second drops on `seedbox`) and
  `unraid-nas` reboots emit paired ALERT/INFO (lost/restored) unread notices on
  slaves.
- After power events, verify both loss and recovery notices before clearing them
  with `unraid_dismiss_notification`.
- Leave active operational warnings (e.g., an in-progress `Parity-Check started`
  alert after an unclean reboot) unread.
