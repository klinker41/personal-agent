---
topic: komodo-container-management
category: knowledge
tags: [knowledge, komodo-container-management]
updated_at: 2027-01-02T07:00:52.452415+00:00
compacted_at: 2026-12-28T07:34:39.549211+00:00
compacted_bullets: 23
compacted_chars: 8412
confidence: 0.95
---

# Knowledge: Komodo Container Management

## Architecture & Hosting

- **Images & Swarm v2**: On GHCR (`ghcr.io/moghtech/komodo-core` and
  `komodo-periphery`), `:latest` is frozen on v1; use `:2` for v2 (required
  for `[[swarm]]` orchestration, outbound WebSocket periphery, and
  public/private key auth). Swarm stacks set `swarm = "<swarm_name>"` instead
  of `server = "<server_name>"`, targeting manager `Server` nodes.
- **Core Hosting, Auth & MongoDB**: `komodo-core`
  (`komodo.klinker-cabin.computer`) runs on `unraid-nas` alongside
  `komodo-mongo`, `gluetun-home`, and `nginx-proxy-manager`. Core v2.4.0+
  requires a 32-byte min `KOMODO_JWT_SECRET` (e.g., 64 hex chars); shorter
  values cause crash-loops (`Invalid 'jwt_secret'`), HTTP 502s, and unhealthy
  agents. Periphery < v2.4 logs reconnect warnings for missing login-key
  encryption. On constrained hosts, pass
  `--quiet --wiredTigerCacheSizeGB 0.25` to `mongo` (~250 MB cap).

## API & MCP Tooling

- **Redeploy API**: `POST /execute` with `X-Api-Key`/`X-Api-Secret` headers
  and body `{"type": "DeployStack", "params": {"stack": "<stack_name>"}}`.
- **`komodo_get_container_logs`**: Normalize LLM aliases (`lines`, `limit`,
  `num_lines`, `line_count`) and boolean `tail: true` to integer `tail` to
  avoid unexpected keyword argument errors.

## Automation, Variables & Updates

- **Core Built-ins**: Daily DB backups (`BackupCoreDatabase`), declarative
  TOML sync (`ResourceSync`), and native polling (`poll_for_updates` /
  `auto_update`) replace Watchtower, Shepherd, and external backup containers
  for managed stacks. With `auto_update = true` in `homelab.toml`, pushing to
  `homelab-stacks` pulls remote images and overwrites unpushed local builds.
- **Scoped ResourceSyncs**: `match_tags` restricts reconciliation to tagged
  resources, leaving untagged entries (e.g., standalone alerters) untouched.
- **Variables & Restarts**: Restarting does not re-interpolate `[[VAR_NAME]]`;
  run `Deploy` after variable changes to re-render `.env` and recreate.
- **Updating Komodo Itself**: Exclude `komodo-periphery` from
  `GlobalAutoUpdate` and `DeployStack` via `komodo.skip` (stopping itself
  mid-`docker compose up -d` aborts recreation). On Compose hosts, use
  `nickfedor/watchtower` (Docker Engine 29.x) scoped to `komodo-core` and
  `komodo-periphery`. Watchtower cannot update Swarm services (`@sha256`
  digest pinning); update Swarm `komodo_periphery` via `docker service update`
  on the manager (e.g., post-reboot Ansible play + `docker image prune -f`).

## Alerting Configuration

- **Slack Alerter**: Native `slack_client_rs` sends only `text` and `blocks`
  (no `username`/`icon_url` overrides); use a dedicated Slack App webhook to
  customize sender name and icon.
- **`alert_types` Filtering**: Empty `[]` forwards all events, including
  routine ones (`StackAutoUpdated`, `DeploymentAutoUpdated`,
  `StackImageUpdateAvailable`, `DeploymentImageUpdateAvailable`,
  `ResourceSyncPendingUpdates`, `ScheduleRun`, `None`). For failure, health,
  and test alerts only, set: `ServerUnreachable`, `ServerCpu`, `ServerMem`,
  `ServerDisk`, `ServerVersionMismatch`, `SwarmUnhealthy`,
  `AwsBuilderTerminationFailed`, `ContainerStateChange`, `StackStateChange`,
  `ProcedureFailed`, `ActionFailed`, `BuildFailed`, `RepoBuildFailed`, `Test`,
  and `Custom`.
- **Resource Thresholds & Spikes**: Override per-server limits in
  `[server.config]` (or `UpdateServer` API) via `send_cpu_alerts`,
  `cpu_warning`, `cpu_critical`, `mem_warning`, and `mem_critical` (defaults:
  80%/95%). Komodo v2 lacks a duration threshold (`moghtech/komodo#1384`);
  `AlertBuffer::ready_to_open` fires `ServerCpu` after 2 consecutive polls
  (`KOMODO_MONITORING_INTERVAL`) unless debounced externally.
- **Not Unraid Notifications**: Komodo alerts (`komodo-server-*` unreachable,
  stack transitions like `pi-studio-reverse-proxy` `unhealthy`/`Running`) are
  Komodo-level events; never dismiss Unraid notifications for them.

## Sync, Deploy & Procedure Failures

- **Offline Targets**: Syncing `Swarm`, `Stack`, or `Alerter` definitions
  while servers are offline/disabled (`Cannot send command when Server is
  unreachable or disabled`) or managers are disconnected (`Failed to request
  from Swarm: No managers connected`) marks the Swarm unhealthy, fires
  critical alerts, and fails the sync even if online stacks deploy cleanly.
- **Sync Convergence**: `RunSync` loops until diffs converge; persistent diffs
  or a self-modifying Procedure abort with `procedure sync loop exited after
  max iterations` (skipping downstream stages). Run `RunSync` manually outside
  the procedure for self-updates.
- **Private GitHub Pulls (Compose Hosts)**: When `git_account` is empty,
  Periphery runs `git remote set-url origin https://github.com/...` before
  `git fetch --all --prune`. `komodo-core` (`unraid-nas`) and
  `komodo-periphery` (`unraid-nas`, `unraid-seedbox`, `unraid-aibox`,
  `pi-studio`) must bind-mount `ssh:/root/.ssh` and
  `gitconfig:/root/.gitconfig` (`url."git@github.com:".insteadOf =
  https://github.com/`). Paths: `/mnt/user/docker/komodo/` on Unraid
  (`unraid-aibox` off RAM `/etc/komodo` for `{keys,periphery,ssh,gitconfig}`)
  and `/home/jklinker/komodo/` on `pi-studio`. Perms: `700` `ssh`, `600`
  `id_ed25519`, `644` `known_hosts` and `gitconfig`. Missing mounts (e.g.,
  post-Watchtower) fail with `could not read Username for 'https://github.com'`
  (or `No such device or address`) and `Validate Files: Missing files:
  compose.yaml`.
- **Registry Rate Limits**: Transient `toomanyrequests` errors on `lscr.io` or
  GHCR cause `Compose Pull` to exit non-zero and skip `Compose Up`; rerun via
  `RunProcedure` once cleared.

## Periphery Connectivity & Diagnostics

- **Swarm Service Down**: If Swarm `komodo-periphery` reports down while
  SSH/Ansible works, check `docker info` and `journalctl -u docker` on the
  manager for Swarm cert expiration or `Swarm: error`.
- **WebSocket Disconnects & Stalls**: Outbound WebSocket `komodo-periphery`
  (`address: ""` on Core) can emit brief unreachable alerts with `Timed out
  waiting for Ping: deadline has elapsed`, `Connection closed`, and a session
  nonce mismatch retry, then self-recover within seconds. If it stays stalled
  after a Core restart or `unraid-nas` reboot (no default healthcheck, so
  `unless-stopped` will not recover it), run `docker restart
  komodo-periphery`.

## Transient State & Alert Anomalies

- **Reconnects & `pi-studio` Restarts**: After Core restarts or `unraid-nas`
  reboots, Core's 15s initial health check can fire before WS backoff or
  `gluetun-home` WireGuard tunnels finish. `pi-studio` (hosting
  `komodo-periphery`, `uptime-kuma`, `nginx-proxy-manager`, `crowdsec`,
  `cs-unifi-bouncer`, `watchtower`, `cloudflare-ddns`) sees ~2-min Boulder
  WAN/router blips around 03:01-03:04 MST (10:00 UTC). A WS drop (`Connection
  reset without closing handshake`), brief port 443 refusal, and simultaneous
  restart of all containers at 00:00 MST (07:00 UTC) indicates a brief host
  reboot or scheduled midnight restart, not a CrowdSec ban.
- **Health Checks, Crash Loops & Missing Services**: `(health: starting)`
  (e.g., `homepage` in `nas-dashboard`) briefly flags a stack `unhealthy`.
  ~15s crash loops flap `Running`/`unhealthy` and can emit false `Running`
  alerts if sampled mid-retry; confirm recovery by verifying `restart_count`
  stops climbing and dependency healthchecks pass. Missing `compose.yaml`
  services mark stacks `unhealthy`; if container, image, and host data dir
  were all removed, treat as intentional teardown—remove from `compose.yaml`
  and `syncs/homelab.toml`, then re-sync/redeploy.
- **Git Poll Resets**: Concurrent SSH `git pull` ops during
  `KOMODO_RESOURCE_POLL_INTERVAL` can transiently flip stack state to `down`
  until the next poll.
- **Auto-Updates & Prune Window**: `GlobalAutoUpdate` runs at 10:00 UTC
  (03:00 MST), emitting transient `running -> Down` alerts for
  `auto_update = true` stacks. Auto image prune runs at 00:00 UTC (17:00 MST),
  leaving dangling images ~14h (transient disk warnings on small roots like
  `pi-studio`'s 13.8 GiB disk).
- **Jenkins Builds on `unraid-nas`**: Transient 100% CPU alerts alongside
  ephemeral `sha256:...` containers (`--log-driver=none`) indicate active
  `docker build` jobs from `jenkins-docker-agent` via the host Docker socket.

- Homelab Unraid host IPs: `unraid-nas` (`192.168.1.95`), `unraid-seedbox`
(`192.168.1.46`), and `unraid-aibox` (`192.168.1.57`).

- The `gitops-deploy` procedure runs `homelab-sync` (Stage 1) followed by
`BatchDeployStackIfChanged` (Stage 2); a missing image manifest during
`Compose Pull` fails only the affected stack and leaves existing services
running on the previous deployed commit.
