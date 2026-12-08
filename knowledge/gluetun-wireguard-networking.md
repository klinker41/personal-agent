---
topic: gluetun-wireguard-networking
category: knowledge
tags: [knowledge, gluetun-wireguard-networking]
updated_at: 2026-12-08T07:02:41.820930+00:00
compacted_at: 2026-11-13T07:32:35.187917+00:00
confidence: 0.95
---

# Knowledge: Gluetun-Wireguard-Networking

- Gluetun's custom WireGuard parser strictly requires a raw IP address (not a
  DDNS hostname or domain name) for the `Endpoint` field because it configures
  iptables firewall killswitch rules for the endpoint IP before starting DNS or
  bringing up the WireGuard interface.
- Hosts on the remote Boulder LAN (such as `pi-studio` at `192.168.1.72`) are
  reachable via SSH from the Cabin network by hopping through the
  `semaphore-boulder` container attached to the `gluetun-home` WireGuard
  network namespace on `unraid-nas`.
- When a Gluetun container (`qmcgaw/gluetun`, such as `gluetun-home` or
  `gluetun-home-backup` on `unraid-nas`) restarts in place, dependent
  containers sharing its network namespace (e.g., `semaphore-boulder`) lose
  connectivity and cause upstream `502 Bad Gateway` errors until restarted.
- Docker resolves `network_mode: service:<service>`,
  `network_mode: container:<name>`, and `--net=container:<name>` to the target
  container's exact ID at creation time. When Gluetun is recreated with a new
  ID (e.g., during nightly/scheduled image updates or Komodo auto-updates),
  dependent sidecars remain pinned to the stale `container:<old_id>` namespace
  (causing exit code 143 and HTTP `502 Bad Gateway` errors on exposed ports).
  Standard restarts (`docker restart` or `komodo_restart_container`) fail with
  `joining network namespace of container: No such container: <old_id>`;
  dependents must be force-recreated (e.g., `docker compose up -d <service>`)
  to bind to the new Gluetun container ID.

- When `gluetun-home` restarts on `unraid-nas`, containers sharing its network
namespace (e.g., `semaphore-boulder`) remain attached to the stale namespace,
causing Nginx Proxy Manager to return `502 Bad Gateway` until the dependent
container is restarted.

- When a Gluetun container restarts (e.g., `gluetun-home` or
`gluetun-home-backup`), dependent containers configured with
`NetworkMode: container:<gluetun>` remain attached to the stale network
namespace—resulting in `502 Bad Gateway` errors from `nginx-proxy-manager` or
broken egress—until each dependent container is restarted to reattach to the new
namespace.

- When diagnosing an inter-site Boulder WAN outage from Cabin, both
`gluetun-home` and `gluetun-home-backup` on `unraid-nas` (targeting Boulder UDP
port 51820) transition to `unhealthy` with `PMTUD failed with both ICMP and TCP`
/ `i/o timeout` while Cabin outbound internet remains healthy. Rule out local
CrowdSec bans with `cscli decisions list -i <boulder-ip>` and `cs-unifi-bouncer`
logs.

- When Gluetun becomes unhealthy with 'ERROR [vpn] adding IPv4 rule: adding ip
rule 101: from all to all table 51820: netlink receive: file exists', restarting
the Gluetun container resolves the stale routing rule.
- After restarting a Gluetun container, any sidecar containers sharing its
network namespace (e.g., semaphore-boulder, rsync-backup) must also be restarted
to rebind to the new network namespace, otherwise they fail with 'Network
unreachable'.

- After a remote WAN failover and recovery where DDNS updates back to the
primary IP, Cabin `gluetun` WireGuard containers (`gluetun-home` and
`gluetun-home-backup` on `unraid-nas`, and `gluetun-home-backup` on
`unraid-seedbox`) cache the stale failover IP and stay stuck in a timeout loop
until restarted to re-resolve the DDNS endpoint.

- During Boulder cellular/CGNAT WAN failover, both `gluetun-home` and
`gluetun-home-backup` on `unraid-nas` enter an unhealthy WireGuard reconnect
loop (`i/o timeout` on port 51820), leaving all four Boulder Komodo environments
(`unraid-aibox`, `pi-studio`, `pi-lab-node`, `pi-swarm-node`) unreachable
(`NotOk`) from Cabin until Boulder's primary WAN recovers.
