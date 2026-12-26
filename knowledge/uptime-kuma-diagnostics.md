---
topic: uptime-kuma-diagnostics
category: knowledge
tags: [knowledge, uptime-kuma-diagnostics, uptime-kuma, komodo, pi-studio]
updated_at: 2026-12-26T07:01:33.402881+00:00
compacted_at: 2026-12-21T07:36:15.325779+00:00
compacted_bullets: 14
compacted_chars: 5014
confidence: 0.95
---

# Knowledge: Uptime-Kuma-Diagnostics

## Diagnostics & Alerts

Uptime Kuma (`https://uptime.klinker.computer`) runs in the
`pi-studio-dashboard` stack on `pi-studio` (Boulder, `67.161.134.25`) behind
`pi-studio-reverse-proxy` (`openresty`) and probes Cabin services (`unraid-nas`
at `38.75.214.203`, `unraid-seedbox`, `unraid-aibox` in Estes) over inter-site
WAN / `gluetun-home` WireGuard.

- **Simultaneous 48,000ms timeouts on `.klinker-cabin.computer` monitors**:
  When local containers and `openresty` are healthy, simultaneous
  `timeout of 48000ms exceeded` alerts indicate one of three causes:
  - **Transient inter-site WAN or WireGuard drop**.
  - **CrowdSec ban on Boulder WAN IP (`67.161.134.25`)**: CrowdSec on
    `unraid-nas` bans the shared Boulder IP and `cs-unifi-bouncer` adds it to
    the Cabin UniFi drop group (e.g., `crowdsecurity/http-probing` from `404`
    bursts like missing Jellyfin `GET /Audio/<uuid>/Lyrics`). Check with
    `docker exec crowdsec cscli decisions list`, remove false positives via
    `docker exec crowdsec cscli decisions delete --ip <ip>`, and confirm removal
    in `cs-unifi-bouncer` logs.
  - **Boulder WAN failover to T-Mobile cellular (AS21928, CGNAT)**: Cloudflare
    DDNS updates `*.klinker.computer` (`home`, `uptime`) to the CGNAT IP (e.g.,
    `172.59.x.x`), blocking inbound/hairpin TCP/443 and WireGuard UDP/51820.
    Symptoms: `TCP_TIMEOUT` on 443 and 48,000ms timeouts on
    `*.klinker.computer`; `kuma_get_monitors` returns `HTTP 0`; `gluetun-home`
    and `gluetun-home-backup` on `unraid-nas`/`unraid-seedbox` go `unhealthy`
    (`:51820` `i/o timeout`); Komodo marks Boulder nodes (`unraid-aibox`,
    `pi-studio`, `pi-lab-node`, `pi-swarm-node`) `NotOk`. Outbound traffic from
    Boulder (Slack alerts, sensor posts to `home-api.klinker-cabin.computer`)
    keeps working. Verify Cabin services over LAN (e.g., Syncthing at
    `http://192.168.1.95:8384`) and run `cscli decisions list` on `unraid-nas`
    to rule out a failover-IP ban; tunnels recover automatically when primary
    WAN and DDNS restore.
  - **Alert deduplication**: Slower-polling monitors can fire 6–8 minutes after
    the initial timeout burst, bypassing 120s–180s dedup windows. Coalesce
    unrecovered timeout alerts over 15 minutes to avoid duplicate threads.
- **`kuma_get_monitors` `HTTP 502` vs `HTTP 0`**: A `502` confirms `pi-studio`
  and `pi-studio-reverse-proxy` are reachable over WAN, isolating the issue to
  `uptime-kuma` restarting or initializing.
- **Blocked inbound port 80**: Monitors that redirect via `http://` (Radarr,
  Sonarr, Lidarr, Prowlarr, NAS, Seedbox, AIBox) go `DOWN`/`PENDING` while
  direct-HTTPS services stay `UP`, because Kuma follows `http://` `Location`
  headers literally without HSTS upgrades.
- **Scheduled reboots and maintenance spikes**:
  - `~00:00 MST` (`pi-studio` ~90s reboot): Transient Komodo `NotOk`
    (`reachable: false`), `pi-studio-reverse-proxy` unhealthy alerts, and
    `TCP_CONNECTION_REFUSED`; self-recovers.
  - `06:34–06:35 MST` (`ECONNREFUSED`): Backup/maintenance restarts on
    `unraid-nas` (including `nginx-proxy-manager` on `38.75.214.203:443`) and
    `unraid-seedbox` briefly drop `Seedbox Notifications`, `NAS Notifications`,
    `qui`, `Cabin`, and `Upload Assistant`; self-recovers in ~2 minutes.
- **Stale `gluetun` network refs after auto-updates (~03:00 AM)**: On
  `unraid-nas`, `semaphore-boulder` (`Ansible Boulder`, `management` stack) uses
  `network_mode: service:gluetun-home` and `rsync-backup` (`files` stack) uses
  `network_mode: service:gluetun-home-backup`. Recreating either `gluetun`
  container leaves dependents pinned to the destroyed container ID, causing
  HTTP 502 and `No such container: <old_id>` on `komodo_restart_container`.
  Recreate the dependent via:

  ```bash
  docker exec \
    -w /mnt/user/docker/komodo/periphery/stacks/nas-management/stacks/unraid-nas/management \
    komodo-periphery docker compose -p management --env-file .env \
    up -d --force-recreate semaphore-boulder
  ```

## Configuration & Maintenance

- **API vs Socket.IO auth**: `UPTIME_KUMA_API_KEY` only authenticates the
  read-only Prometheus `/metrics` endpoint. Mutating monitors or status pages
  (`deleteMonitor`, `saveStatusPage`) requires Socket.IO WebSocket auth with an
  admin username and password.
- **JSONata thresholds (`HTTP(s) - Json Query`)**: Use `$number`, `$replace`,
  and ternary `? :` with Expected Value `ok` to parse string metrics without
  changing the upstream API and surface the failing value (`value was: [49%]`)
  instead of `false`:

  ```text
  $number($replace($[2].estes_battery, "%", "")) >= 50 ? "ok" : $[2].estes_battery
  ```

- **Compacting `kuma.db` on SD cards**: Avoid conditional
  `DELETE FROM heartbeat WHERE ...` (heavy B-tree/index churn and `.db-wal`
  bloat). Stash retained rows in `/dev/shm`, run unconditional
  `DELETE FROM heartbeat` (`O(1)` truncation), and compact in RAM with
  `VACUUM INTO '/dev/shm/kuma_compact.db'`.

- The Local Models monitor (ID `85`, `https://ai.klinker-cabin.computer`)
returns HTTP 502 from `openresty` when `basalt` on `unraid-aibox` is
intentionally stopped for an active `basalt-bench` run; check for ephemeral
`jklinker/basalt:latest` benchmark containers and GPU VRAM usage before
restarting `basalt`.

- The `Estes Battery` monitor (ID `80`, type `json-query`) queries
`http://192.168.1.95:5002`; a `DOWN` status with `200 - OK, but value is not
equal to expected value` (e.g., ` [49%]`) reflects a battery state-of-charge
mismatch rather than a telemetry endpoint or container outage.
