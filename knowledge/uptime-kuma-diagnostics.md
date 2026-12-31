---
topic: uptime-kuma-diagnostics
category: knowledge
tags: [knowledge, uptime-kuma-diagnostics, uptime-kuma, komodo, pi-studio]
updated_at: 2026-12-31T07:33:32.418902+00:00
compacted_at: 2026-12-31T07:33:32.418902+00:00
compacted_bullets: 18
compacted_chars: 6034
confidence: 0.95
---

# Knowledge: Uptime-Kuma-Diagnostics

## Topology

Uptime Kuma (`https://uptime.klinker.computer`) runs in `pi-studio-dashboard`
on `pi-studio` (Boulder, `67.161.134.25`) behind `pi-studio-reverse-proxy`
(`openresty`). It probes Cabin services (`unraid-nas` at `38.75.214.203` /
LAN `192.168.1.95`, `unraid-seedbox` at `192.168.1.46`, `unraid-aibox` at
`192.168.1.57` in Estes) over inter-site WAN / `gluetun-home` WireGuard.

## Timeout & Reachability Diagnostics

- **Simultaneous 48,000ms timeouts (`.klinker-cabin.computer`)**: When local
  containers and `openresty` are healthy, this indicates one of:
  - **Transient inter-site WAN or WireGuard drop**.
  - **CrowdSec ban on Boulder WAN (`67.161.134.25`)**: CrowdSec on
    `unraid-nas` bans the shared IP and `cs-unifi-bouncer` adds it to the
    Cabin UniFi drop group (e.g., `crowdsecurity/http-probing` from `404`
    bursts like missing Jellyfin `GET /Audio/<uuid>/Lyrics`). Inspect with
    `docker exec crowdsec cscli decisions list`, remove false positives via
    `docker exec crowdsec cscli decisions delete --ip <ip>`, and confirm in
    `cs-unifi-bouncer` logs.
  - **Boulder WAN failover to T-Mobile cellular (AS21928, CGNAT)**: Cloudflare
    DDNS updates `*.klinker.computer` (`home`, `uptime`) to CGNAT
    (`172.59.x.x`), blocking inbound/hairpin TCP/443 and WireGuard UDP/51820.
    Symptoms: `TCP_TIMEOUT` on 443, `kuma_get_monitors` returns `HTTP 0`,
    `gluetun-home` / `gluetun-home-backup` on `unraid-nas` and
    `unraid-seedbox` go `unhealthy` (`:51820` `i/o timeout`), and Komodo
    marks Boulder nodes (`unraid-aibox`, `pi-studio`, `pi-lab-node`,
    `pi-swarm-node`) `NotOk`. Outbound traffic from Boulder (Slack alerts,
    `home-api.klinker-cabin.computer` posts) keeps working. Verify Cabin
    services on LAN (e.g., Syncthing `http://192.168.1.95:8384`) and check
    `cscli decisions list` to rule out a failover-IP ban; tunnels recover
    when primary WAN and DDNS restore.
- **Alert deduplication**: Slower monitors fire 6–8 minutes after the initial
  timeout burst, bypassing 120s–180s dedup windows. Coalesce unrecovered
  timeout alerts over 15 minutes.
- **`kuma_get_monitors` `HTTP 502` vs `HTTP 0`**: A `502` confirms `pi-studio`
  and `pi-studio-reverse-proxy` are WAN-reachable, isolating the fault to
  `uptime-kuma` restarting or initializing.
- **Blocked inbound port 80**: Monitors redirecting via `http://` (Radarr,
  Sonarr, Lidarr, Prowlarr, NAS, Seedbox, AIBox) go `DOWN`/`PENDING` while
  direct-HTTPS services stay `UP`, because Kuma follows `http://` `Location`
  headers literally without HSTS upgrades.

## Upstream Host & Container Outages (`HTTP 502`)

- **`unraid-seedbox` (`192.168.1.46`) L2/L3 outage**: Ping unreachable,
  `ip neigh` `INCOMPLETE` from `unraid-nas`, and Komodo `NotOk` /
  `reachable: false` cause `nginx-proxy-manager` (`openresty`) on
  `unraid-nas` to return `HTTP 502` (`HTTP_5XX_REVERSE_PROXY_UPSTREAM_DOWN`)
  with healthy DNS/TCP/TLS. `Seedbox`, `Seedbox Notifications`, `qui`,
  `qBittorrent`, and `qBittorrent Private` failing together points to a
  Seedbox host or LAN outage, not the reverse proxy.
- **`Local Models` (ID `85`, `https://ai.klinker-cabin.computer`)**: A `502`
  from `openresty` means either:
  - `basalt` on `unraid-aibox` is intentionally stopped for `basalt-bench`
    (check ephemeral `jklinker/basalt:latest` containers and GPU VRAM before
    restarting `basalt`), or
  - `unraid-aibox` (`192.168.1.57`) is offline/unreachable on LAN. Check
    Komodo (`NotOk`/`reachable: false`),
    `unraid_get_server_health(server="aibox")`, and `proxy-host-83_error.log`
    on `unraid-nas`.
- **Stale `gluetun` network refs after auto-updates (~03:00 AM)**: On
  `unraid-nas`, `semaphore-boulder` (`Ansible Boulder`, `management` stack)
  uses `network_mode: service:gluetun-home` and `rsync-backup` (`files`
  stack) uses `network_mode: service:gluetun-home-backup`. Recreating either
  `gluetun` leaves dependents pinned to the destroyed container ID (`HTTP
  502`, `No such container: <old_id>` on `komodo_restart_container`). Fix:

  ```bash
  docker exec \
    -w /mnt/user/docker/komodo/periphery/stacks/nas-management/stacks/unraid-nas/management \
    komodo-periphery docker compose -p management --env-file .env \
    up -d --force-recreate semaphore-boulder
  ```

## Scheduled Noise & Value Thresholds

- **`~00:00 MST` (`pi-studio` ~90s reboot)**: Transient Komodo `NotOk`
  (`reachable: false`), `pi-studio-reverse-proxy` unhealthy alerts, and
  `TCP_CONNECTION_REFUSED`; self-recovers.
- **`06:34–06:35 MST` (`ECONNREFUSED`)**: Maintenance restarts on `unraid-nas`
  (including `nginx-proxy-manager` on `:443`) and `unraid-seedbox` briefly
  drop `Seedbox Notifications`, `NAS Notifications`, `qui`, `Cabin`, and
  `Upload Assistant`; self-recovers in ~2 minutes.
- **`Estes Battery` (ID `80`, `json-query`, `http://192.168.1.95:5002`)**:
  `DOWN` with `200 - OK, but value is not equal to expected value` (e.g.,
  `[49%]`) is a battery state-of-charge threshold mismatch, not a telemetry
  or container outage.

## Configuration & Maintenance

- **API vs Socket.IO auth**: `UPTIME_KUMA_API_KEY` only authenticates the
  read-only Prometheus `/metrics` endpoint. Mutating monitors or status
  pages (`deleteMonitor`, `saveStatusPage`) requires Socket.IO WebSocket
  auth with admin username and password.
- **JSONata thresholds (`HTTP(s) - Json Query`)**: Use `$number`, `$replace`,
  and ternary `? :` with Expected Value `ok` to parse string metrics without
  changing the upstream API and surface the failing value (`[49%]`) instead
  of `false`:

  ```text
  $number($replace($[2].estes_battery, "%", "")) >= 50 ? "ok" : $[2].estes_battery
  ```

- **Compacting `kuma.db` on SD cards**: Avoid conditional
  `DELETE FROM heartbeat WHERE ...` (heavy B-tree churn and `.db-wal`
  bloat). Stash retained rows in `/dev/shm`, run unconditional
  `DELETE FROM heartbeat` (`O(1)` truncation), and compact in RAM with
  `VACUUM INTO '/dev/shm/kuma_compact.db'`.
