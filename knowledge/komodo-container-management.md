---
topic: komodo-container-management
category: knowledge
tags: [knowledge, komodo-container-management]
updated_at: 2026-12-22T07:00:56.566153+00:00
compacted_at: 2026-12-21T07:35:51.394702+00:00
compacted_bullets: 22
compacted_chars: 8222
confidence: 0.95
---

# Knowledge: Komodo Container Management

## Architecture & Hosting

- **Images & Swarm v2**: On GHCR (`ghcr.io/moghtech/komodo-core` and
  `komodo-periphery`), `:latest` is frozen on v1; use `:2` for v2 (required
  for native `[[swarm]]` orchestration, outbound WebSocket periphery, and
  public/private key auth). Swarm stacks set `swarm = "<swarm_name>"` instead
  of `server = "<server_name>"`, targeting manager `Server` nodes running
  `komodo-periphery`.
- **Core Hosting, Auth & MongoDB**: `komodo-core`
  (`komodo.klinker-cabin.computer`) runs on `unraid-nas` alongside
  `komodo-mongo`, `gluetun-home`, and `nginx-proxy-manager`. Core v2.4.0+
  enforces a 32-byte minimum `KOMODO_JWT_SECRET` (e.g., 64 hex chars); shorter
  values cause crash-loops (`Invalid 'jwt_secret'`), HTTP 502s, and unhealthy
  agents. Periphery agents below v2.4 log reconnect warnings due to missing
  login-key connection encryption. On constrained hosts, pass
  `--quiet --wiredTigerCacheSizeGB 0.25` to `mongo` (~250 MB cache cap).

## API & MCP Tooling

- **Redeploy API**: `POST /execute` with `X-Api-Key` and `X-Api-Secret`
  headers and body:
  `{"type": "DeployStack", "params": {"stack": "<stack_name>"}}`.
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
- **Variables & Restarts**: Restarting a container does not re-interpolate
  `[[VAR_NAME]]`; run `Deploy` after variable changes to re-render `.env` and
  recreate the container.
- **Updating Komodo Itself**: Exclude `komodo-periphery` from
  `GlobalAutoUpdate` and `DeployStack` via `komodo.skip` (stopping itself
  mid-`docker compose up -d` aborts recreation). On Compose hosts, use
  `nickfedor/watchtower` (supports Docker Engine 29.x) scoped explicitly to
  `komodo-core` and `komodo-periphery`. Watchtower does not support Swarm
  services because Swarm pins tags to `@sha256` digests; update
  Swarm-deployed `komodo_periphery` via `docker service update` on the manager
  (e.g., a post-reboot Ansible play that waits for Swarm, updates the service
  image, and runs `docker image prune -f`).

## Alerting Configuration

- **Slack Alerter**: Native `slack_client_rs` sends only `text` and `blocks`
  (no `username`/`icon_url` overrides, which Slack App webhooks ignore); use a
  dedicated Slack App webhook to customize sender name and icon.
- **`alert_types` Filtering**: Empty `[]` forwards all events, including
  routine ones (`StackAutoUpdated`, `DeploymentAutoUpdated`,
  `StackImageUpdateAvailable`, `DeploymentImageUpdateAvailable`,
  `ResourceSyncPendingUpdates`, `ScheduleRun`, `None`). For failure, health,
  and test alerts only, set: `ServerUnreachable`, `ServerCpu`, `ServerMem`,
  `ServerDisk`, `ServerVersionMismatch`, `SwarmUnhealthy`,
  `AwsBuilderTerminationFailed`, `ContainerStateChange`, `StackStateChange`,
  `ProcedureFailed`, `ActionFailed`, `BuildFailed`, `RepoBuildFailed`, `Test`,
  and `Custom`.
- **Resource Thresholds & Spikes**: Override per-server limits under
  `[server.config]` (or `UpdateServer` API) using `send_cpu_alerts`,
  `cpu_warning`, `cpu_critical`, `mem_warning`, and `mem_critical` (defaults:
  80% warning, 95% critical). Komodo v2 lacks a duration threshold
  (`moghtech/komodo#1384`); `AlertBuffer::ready_to_open` fires `ServerCpu`
  after 2 consecutive polls above threshold, tied to
  `KOMODO_MONITORING_INTERVAL` unless debounced externally via a Custom
  Alerter webhook.

## Sync, Deploy & Procedure Failures

- **Offline Targets**: Syncing `Swarm`, `Stack`, or `Alerter` definitions
  while servers are offline/disabled (`Cannot send command when Server is
  unreachable or disabled`) or Swarm managers are disconnected (`Failed to
  request from Swarm: No managers connected`) marks the Swarm unhealthy, fires
  critical alerts, and fails the sync even if online stacks deploy cleanly.
- **Sync Convergence**: `RunSync` loops until diffs converge; persistent diffs
  or a `RunSync` inside a Procedure modifying its own definition abort with
  `procedure sync loop exited after max iterations` (skipping downstream
  stages). Run `RunSync` manually outside the procedure for self-updates.
- **Private GitHub Pulls (Compose Hosts)**: When `git_account` is empty for a
  private repo, Periphery runs `git remote set-url origin
https://github.com/...`
  before `git fetch --all --prune`. `komodo-core` (`unraid-nas`) and
  `komodo-periphery` (`unraid-nas`, `unraid-seedbox`, `unraid-aibox`,
  `pi-studio`) must bind-mount `ssh:/root/.ssh` and
  `gitconfig:/root/.gitconfig` (with `url."git@github.com:".insteadOf =
  https://github.com/`). Paths: `/mnt/user/docker/komodo/` on Unraid
  (`unraid-aibox` migrated off RAM `/etc/komodo` for
  `{keys,periphery,ssh,gitconfig}`) and `/home/jklinker/komodo/` on
  `pi-studio`. Permissions: `chmod 700` on `ssh`, `600` on `id_ed25519`, and
  `644` on `known_hosts` and `gitconfig`. Missing mounts (e.g., after
  Watchtower recreation) fail with `fatal: could not read Username for
  'https://github.com': terminal prompts disabled` (or `No such device or
  address`) and `Validate Files: Missing files: compose.yaml`.
- **Registry Rate Limits**: Transient `toomanyrequests` errors on `lscr.io` or
  GHCR cause `Compose Pull` to exit non-zero and skip `Compose Up`; rerun via
  `RunProcedure` once cleared.

## Periphery Connectivity & Diagnostics

- **Swarm Service Down**: If Swarm `komodo-periphery` reports down while
  SSH/Ansible works, check `docker info` and `journalctl -u docker` on the
  manager for Swarm cert expiration or `Swarm: error`.
- **Stalled WebSocket Reconnects**: Outbound WebSocket `komodo-periphery`
  (`address: ""` on Core) can stall after a Core restart or `unraid-nas`
  reboot with `WARN Timed out waiting for Ping: deadline has elapsed`. Without
  a default healthcheck, `unless-stopped` will not recover it; run
  `docker restart komodo-periphery` on the host.

## Transient State & Alert Anomalies

- **Periphery & `pi-studio` Reconnects**: After Core restarts or `unraid-nas`
  reboots, Core's 15s initial health check can fire before WS backoff or
  `gluetun-home` WireGuard tunnels finish, causing transient
  `ServerUnreachable` alerts (unless Ping-timeout stalled). `pi-studio` also
  alerts around 03:01-03:04 MST (10:00 UTC) during ~2-min Boulder WAN/router
  maintenance blips.
- **Health Checks, Crash Loops & Missing Services**: `(health: starting)`
  (e.g., `homepage` in `nas-dashboard`) briefly flags a stack `unhealthy`;
  ~15s crash loops flap `Running`/`unhealthy`. Missing `compose.yaml` services
  also mark stacks `unhealthy`; if container, image, and host data dir were
  all removed together, treat as an intentional teardown and remove from
  `compose.yaml` and `syncs/homelab.toml`, then re-sync/redeploy.
- **Git Poll Resets**: Concurrent SSH `git pull` ops during
  `KOMODO_RESOURCE_POLL_INTERVAL` can hit transient resets, falsely flipping
  stack state to `down` until the next poll.
- **Nightly Auto-Updates & Prune Window**: `GlobalAutoUpdate` runs at 10:00 UTC
  (03:00 MST), emitting transient `running -> Down` alerts for
  `auto_update = true` stacks. Auto image prune runs at 00:00 UTC (17:00 MST),
  leaving dangling images ~14 hours and potentially causing transient disk
  warnings on small roots (e.g., `pi-studio`'s 13.8 GiB disk).
- **Jenkins Builds on `unraid-nas`**: Transient 100% CPU alerts alongside
  ephemeral random-named `sha256:...` containers (`--log-driver=none`)
  indicate active `docker build` jobs from `jenkins-docker-agent` via the
  mounted host Docker socket.

- Komodo can emit false "Running" recovery alerts for a crash-looping container
if it samples the container momentarily during a retry; confirm real recovery by
checking that `restart_count` stops climbing and dependency healthchecks pass.
