---
topic: unraid-notification-monitoring
category: knowledge
tags: [knowledge, unraid-notification-monitoring]
updated_at: 2026-12-21T07:01:52.269445+00:00
confidence: 0.95
---

# Knowledge: Unraid-Notification-Monitoring

- Uptime Kuma monitors tracking Unraid notification states remain DOWN even
after an underlying transient issue self-resolves because Unraid keeps notices
in unread status until they are explicitly dismissed.

- Because Uptime Kuma (`uptime.klinker.computer`) is hosted at the remote site
and probes Cabin services (`*.klinker-cabin.computer`) over WAN, remote WAN or
WireGuard outages trigger false-positive `timeout of 48000ms exceeded` Down
alerts across Cabin monitors while `kuma_get_monitors` itself times out (`HTTP
0`).

- During Cabin utility power outages, `unraid-seedbox` shuts down after ~8–9
minutes on UPS battery (`unraid-server`) to preserve battery capacity for
`unraid-nas` and networking equipment; checking `unraid-nas` notifications for
an active `UPS Alert` (`Power failure on UPS unraid-server. Running on
batteries.`) distinguishes a graceful UPS shutdown of `unraid-seedbox` from a
host or network crash.

- At the Cabin site, `unraid-nas` and `unraid-seedbox` share UPS status via
`apcupsd`; during a utility power outage, `seedbox` is configured with a
~10-minute time-on-battery threshold to perform an early graceful shutdown and
conserve UPS battery runtime for `nas` and core network equipment.

- On the Cabin Unraid servers, `seedbox` monitors the UPS hosted on `nas`
(`unraid-server`) as a network slave; during a power outage, `nas` logs
`Power failure on UPS unraid-server. Running on batteries.` followed shortly by
`seedbox` logging `Power failure on UPS Not found. Running on batteries.`.

- When triaging Uptime Kuma Unraid notification monitors (e.g.,
`Seedbox Notifications`, `AIbox Notifications`) after power events, verify both
loss and recovery notices (such as UPS communication loss/restoration) before
clearing via `unraid_dismiss_notification`, while leaving active operational
warnings (such as an in-progress `Parity-Check started` alert after an unclean
reboot) unread.

- `unraid-nas` (`192.168.1.95`) serves as the network UPS master
(`unraid-server`) for `unraid-seedbox` (`192.168.1.46`), so an `unraid-nas`
reboot generates paired UPS communications lost/restored unread notifications on
`seedbox` that should be cleared via `unraid_dismiss_notification`.

- Transient UPS communication blips on Unraid (e.g., a 5-second drop on
`seedbox`) emit paired ALERT/INFO unread notifications that trigger Uptime Kuma
keyword monitors such as `Seedbox Notifications` until archived.
- When Unraid UPS telemetry drops briefly and reconnects, the recovery INFO
notification may literally report `UPS Not found` instead of the configured UPS
name (e.g., `unraid-seedbox`).
