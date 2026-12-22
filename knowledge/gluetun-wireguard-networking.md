---
topic: gluetun-wireguard-networking
category: knowledge
tags: [knowledge, gluetun-wireguard-networking]
updated_at: 2026-12-22T07:32:50.121367+00:00
compacted_at: 2026-12-22T07:32:50.121367+00:00
compacted_bullets: 9
compacted_chars: 3525
confidence: 0.95
---

# Knowledge: Gluetun WireGuard Networking

## Configuration & Topology

- Gluetun's (`qmcgaw/gluetun`) custom WireGuard parser strictly requires a raw
  IP address (not a DDNS hostname or domain) for `Endpoint`, because it applies
  iptables killswitch rules for that IP before starting DNS or bringing up the
  WireGuard interface.
- Cabin Gluetun WireGuard containers targeting Boulder UDP port `51820` are
  `gluetun-home` and `gluetun-home-backup` on `unraid-nas`, plus
  `gluetun-home-backup` on `unraid-seedbox`.
- Remote Boulder LAN hosts (e.g., `pi-studio` at `192.168.1.72`) are reachable
  via SSH from Cabin by hopping through `semaphore-boulder`, which shares
  `gluetun-home`'s network namespace on `unraid-nas`.

## Restarts & Network Namespace Rebinding

- **In-place restart**: When a Gluetun container restarts in place, sidecars
  sharing its namespace (`NetworkMode: container:<gluetun>`, e.g.,
  `semaphore-boulder`, `rsync-backup`) stay attached to the stale namespace.
  This causes `Network unreachable`, broken egress, and Nginx Proxy Manager
  `502 Bad Gateway` errors until each dependent container is restarted to
  rebind.
- **Container recreation**: Docker resolves `network_mode: service:<service>`,
  `network_mode: container:<name>`, and `--net=container:<name>` to the exact
  container ID at creation time. When Gluetun is recreated with a new ID (e.g.,
  during nightly/scheduled image updates or Komodo auto-updates), sidecars
  stay pinned to `container:<old_id>` (exit code `143`, HTTP `502 Bad Gateway`
  on exposed ports). Standard restarts (`docker restart` or
  `komodo_restart_container`) fail with `joining network namespace of container:
  No such container: <old_id>`; force-recreate dependents (e.g.,
  `docker compose up -d <service>`) to bind to the new ID.

## Troubleshooting & Failure Modes

- **Stale IPv4 routing rule**: If Gluetun becomes unhealthy with `ERROR [vpn]
  adding IPv4 rule: adding ip rule 101: from all to all table 51820: netlink
  receive: file exists`, restarting Gluetun clears the stale rule (then restart
  dependent sidecars).
- **Missing `.conf` bind mount**: If Watchtower recreates Gluetun while its
  host WireGuard `.conf` file is missing, Docker creates an empty directory at
  that path. Gluetun fails healthchecks (`127.0.0.1:9999` connection refused)
  and dependents (e.g., `rsync-backup`) crash-loop with `exit code 3`. After
  removing the directory and restoring the regular `.conf` file, a plain restart
  still fails with `not a directory` due to the stale mount; run
  `docker compose up -d --force-recreate` on Gluetun and its dependents.
- **Boulder WAN outages & failover**: During a Boulder outage or cellular/CGNAT
  failover, `gluetun-home` and `gluetun-home-backup` on `unraid-nas` turn
  `unhealthy` with `PMTUD failed with both ICMP and TCP` / `i/o timeout` on UDP
  `51820` while Cabin internet remains healthy. This leaves all four Boulder
  Komodo environments (`unraid-aibox`, `pi-studio`, `pi-lab-node`,
  `pi-swarm-node`) unreachable (`NotOk`) until primary WAN recovers. Rule out
  local CrowdSec bans with `cscli decisions list -i <boulder-ip>` and
  `cs-unifi-bouncer` logs.
- **Stale failover IP after recovery**: After Boulder WAN recovers and DDNS
  reverts to the primary IP, Cabin Gluetun containers (`gluetun-home` and
  `gluetun-home-backup` on `unraid-nas`; `gluetun-home-backup` on
  `unraid-seedbox`) cache the stale failover IP and stay in a timeout loop
  until restarted to re-resolve the DDNS endpoint.
