---
topic: speedtest-tracker-servers
category: knowledge
tags: [knowledge, speedtest-tracker-servers]
updated_at: 2026-12-27T07:01:00.972458+00:00
confidence: 0.95
---

# Knowledge: Speedtest-Tracker-Servers

- Set `SPEEDTEST_SERVERS` (comma-separated Ookla server IDs) to override
auto-selection when the lowest-ping ISP server bottlenecks 10 Gbps links.
- Docker bridge networking matched host networking throughput (~6.8–7.4 Gbps DL
/ ~6.0–6.8 Gbps UL) in apples-to-apples multi-gigabit speedtest benchmarks, so
bridge mode is not the limiting factor at ~7 Gbps.
- Unthrottled background WAN uploads (e.g., seeding) on the same fiber uplink
directly reduce measured Speedtest Tracker upload ceiling.
