---
topic: komodo-container-management
category: knowledge
tags: [knowledge, komodo-container-management]
updated_at: 2026-12-17T07:02:03.949637+00:00
compacted_at: 2026-12-14T07:38:28.467703+00:00
compacted_bullets: 22
compacted_chars: 9092
confidence: 0.95
---

# Knowledge: Komodo Container Management

## Architecture & Hosting

- **Images & Swarm v2**: On GHCR (`ghcr.io/moghtech/komodo-core` and
  `komodo-periphery`), `:latest` is frozen on v1 to avoid breaking
  auto-updaters; use `:2` for v2 (required for native `[[swarm]]`
  orchestration, outbound WebSocket periphery connections, and public/private
  key auth). Swarm stacks set `swarm = "<swarm_name>"` (via Swarm manager
  `Server` nodes running `komodo-periphery`) instead of
  `server = "<server_name>"`.
- **Core Hosting, Auth & MongoDB**: `komodo-core`
  (`komodo.klinker-cabin.computer`) runs on `unraid-nas` alongside
  `komodo-mongo`, `gluetun-home`, and `nginx-proxy-manager`. Core v2.4.0+
  strictly enforces a 32-byte minimum for `KOMODO_JWT_SECRET` (e.g., 64 hex
  chars); shorter values cause startup crash-loops (`Invalid 'jwt_secret'`),
  HTTP 502s, and unhealthy periphery agents. On resource-constrained hosts,
  pass `--quiet --wiredTigerCacheSizeGB 0.25` to `mongo` to cap WiredTiger
  cache at ~250 MB.

## API & MCP Tooling

- **Redeploy API**: `POST /execute` with `X-Api-Key` and `X-Api-Secret`
  headers and JSON body:
  `{"type": "DeployStack", "params": {"stack": "<stack_name>"}}`.
- **`komodo_get_container_logs`**: LLM callers often pass `lines`, `limit`,
  `num_lines`, or `line_count` alongside boolean `tail: true`; normalize these
  aliases to integer `tail` to avoid unexpected keyword argument errors.

## Automation, Variables & Updates

- **Core Features**: Komodo Core provides daily DB backups
  (`BackupCoreDatabase` procedure), declarative TOML sync (`ResourceSync`),
  and native image polling (`poll_for_updates` / `auto_update`), replacing
  Watchtower, Shepherd, and external backup containers for managed stacks.
  With `auto_update = true` in `homelab.toml`, pushing to `homelab-stacks`
  pulls the remote registry image and overwrites unpushed local builds.
- **Scoped ResourceSyncs**: Resource Syncs using `match_tags` only reconcile
  and overwrite resources carrying matching tags, leaving untagged resources
  (e.g., standalone alerters) untouched in Komodo's database.
- **Variables & Restarts**: Restarting a container preserves existing
  environment variables and does not re-interpolate `[[VAR_NAME]]`
  secrets/variables. After creating or updating a Komodo variable, run
  `Deploy` on the stack or service to re-render `.env` and recreate the
  container.
- **Updating Komodo Itself**: Exclude `komodo-periphery` from
  `GlobalAutoUpdate` and `DeployStack` via the `komodo.skip` label; because it
  runs `docker compose up -d` itself, stopping its own container mid-command
  aborts recreation and leaves the host offline. Use `nickfedor/watchtower`
  (maintained fork supporting Docker Engine 29.x) scoped explicitly to
  `komodo-core` and `komodo-periphery` to auto-update Komodo externally.

## Alerting Configuration

- **Slack Alerter**: Native `slack_client_rs` sends only `text` and `blocks`
  without `username` or `icon_url` overrides (ignored by Slack App Incoming
  Webhooks anyway); use a dedicated Slack App webhook to customize sender name
  and icon.
- **`alert_types` Filtering**: Leaving `alert_types` empty (`[]`) forwards all
  categories, including routine events (`StackAutoUpdated`,
  `DeploymentAutoUpdated`, `StackImageUpdateAvailable`,
  `DeploymentImageUpdateAvailable`, `ResourceSyncPendingUpdates`,
  `ScheduleRun`, `None`). To limit an alerter to failure, health, and manual
  test alerts, explicitly set `alert_types` to: `ServerUnreachable`,
  `ServerCpu`, `ServerMem`, `ServerDisk`, `ServerVersionMismatch`,
  `SwarmUnhealthy`, `AwsBuilderTerminationFailed`, `ContainerStateChange`,
  `StackStateChange`, `ProcedureFailed`, `ActionFailed`, `BuildFailed`,
  `RepoBuildFailed`, `Test`, and `Custom`.
- **Resource Thresholds & Spike Sensitivity**: Override per-server thresholds
  under `[server.config]` in Resource Sync TOML (or `UpdateServer` API): CPU
  via `send_cpu_alerts`, `cpu_warning`, and `cpu_critical`, and memory via
  `mem_warning` and `mem_critical` (defaults: 80% warning, 95% critical).
  Komodo v2 lacks a built-in alert duration threshold
  (`moghtech/komodo#1384`); `AlertBuffer::ready_to_open` triggers `ServerCpu`
  after 2 consecutive monitoring polls above threshold, tying sensitivity to
  `KOMODO_MONITORING_INTERVAL` unless debounced externally via a Custom
  Alerter webhook.

## Sync, Deploy & Procedure Failures

- **Offline Targets**: Syncing `Swarm`, `Stack`, and `Alerter` definitions
  (`ResourceSync` / `CommitSync`) while servers are offline/disabled
  (`Cannot send command when Server is unreachable or disabled`) or Swarm
  managers are disconnected
  (`Failed to request from Swarm: No managers connected`) marks the Swarm
  unhealthy, fires critical alerts, and fails the sync procedure even if
  online stacks deploy cleanly.
- **Sync Convergence**: `RunSync` loops until pending changes converge;
  persistent diffs, state mismatches, or a `RunSync` executed inside an active
  Procedure attempting to update that same Procedure's definition abort with
  `procedure sync loop exited after max iterations` (failing the stage and
  skipping downstream stages). Run `RunSync` manually outside the procedure to
  apply self-updates cleanly.
- **Private GitHub Pulls (Compose Hosts)**: `komodo-core` on `unraid-nas` and
  `komodo-periphery` across all compose hosts (`unraid-nas`, `unraid-seedbox`,
  `unraid-aibox`, `pi-studio`) must bind-mount `ssh:/root/.ssh` and
  `gitconfig:/root/.gitconfig` (which rewrites `https://github.com/` to
  `git@github.com:`), stored under `/mnt/user/docker/komodo/` on Unraid hosts
  (`unraid-aibox` migrated off RAM `/etc/komodo` to `/mnt/user/docker/komodo/`
  for `{keys,periphery,ssh,gitconfig}`) and `/home/jklinker/komodo/` on
  `pi-studio`. Missing mounts cause `DeployStack`/`PullStack` to fail with
  `fatal: could not read Username for 'https://github.com': terminal prompts
  disabled` (or `No such device or address`) and `Missing files: compose.yaml`.
- **Registry Rate Limits**: Transient `toomanyrequests` errors on `lscr.io` or
  GHCR during `DeployStack` cause `Compose Pull` to exit non-zero and skip
  `Compose Up`; re-running via `RunProcedure` resolves deployment once the
  rate limit clears.

## Periphery Connectivity & Diagnostics

- **Swarm Service Down**: If `komodo-periphery` running as a Docker Swarm
  service reports down while the host responds over SSH/Ansible, check
  `docker info` and `journalctl -u docker` on the manager node for Swarm
  certificate expiration or `Swarm: error` states blocking startup.
- **Stalled WebSocket Reconnects**: Remote outbound WebSocket
  `komodo-periphery` containers (`address: ""` on Core) can stall after a
  `komodo-core` restart or `unraid-nas` reboot without reconnecting, logging
  `WARN Timed out waiting for Ping: deadline has elapsed`. Because the process
  stays alive and lacks a default Docker healthcheck,
  `RestartPolicy=unless-stopped` does not recover it; run
  `docker restart komodo-periphery` on the affected host to restore
  connectivity immediately.

## Transient State & Alert Anomalies

- **Periphery & `pi-studio` Reconnects**: After `komodo-core` restarts or
  `unraid-nas` reboots, Core's initial 15-second health check can fire before
  WebSocket reconnect backoff finishes or `gluetun-home` establishes WireGuard
  tunnels (e.g., to Boulder `pi-studio`), causing transient
  `ServerUnreachable` alerts that self-resolve next poll (unless stalled on
  Ping timeout above). `pi-studio` also fires transient `ServerUnreachable`
  alerts around 03:01-03:04 MST (10:00 UTC) during ~2-minute Boulder
  WAN/router maintenance blips, self-recovering once tunnels, DNS, and routing
  restore.
- **Health Checks, Crash Loops & Missing Services**: Containers in
  `(health: starting)` during redeploy/restart (e.g., `homepage` in
  `nas-dashboard`) briefly flag a stack `unhealthy`, and ~15-second crash
  loops flap the parent stack between `Running` and `unhealthy`. A stack is
  also marked `unhealthy` when a `compose.yaml` service is missing; if the
  container, Docker image, and host data directory were all removed together,
  treat it as an intentional teardown rather than a crash and clear the alert
  by removing the service from `compose.yaml` (and `syncs/homelab.toml`) and
  re-syncing/redeploying.
- **Git Poll Resets**: Scheduled polls (`KOMODO_RESOURCE_POLL_INTERVAL`) run
  concurrent SSH `git pull` operations across stacks and ResourceSyncs;
  transient connection resets falsely flip stack state to `down` until the
  next poll cycle while containers stay healthy.
- **Nightly Auto-Updates & Image Prune Window**: `GlobalAutoUpdate` runs at
  10:00 UTC (03:00 MST), emitting transient `running -> Down` alerts as
  `auto_update = true` stacks pull images and recreate containers. Because
  automatic image pruning runs daily at 00:00 UTC (17:00 MST), replaced
  dangling images stay on disk for ~14 hours, which can trigger transient disk
  warnings on constrained root filesystems (e.g., `pi-studio`'s 13.8 GiB disk)
  that self-resolve after pruning.
- **Jenkins Builds on `unraid-nas`**: Transient 100% CPU alerts alongside
  ephemeral random-named `sha256:...` containers (`--log-driver=none`)
  indicate active `docker build` jobs from `jenkins-docker-agent` via the
  mounted host Docker socket.

- When Komodo has no Git Provider Account configured (git_account is empty) for
a private repository, Periphery runs `git remote set-url origin
https://github.com/...` before `git fetch --all
--prune`; if `/root/.gitconfig` (with `url."git@github.com:".insteadOf =
https://github.com/`) and `/root/.ssh ` are not persistently mounted (e.g. after
a Watchtower container recreation), updates fail with `fatal: could not read
Username for 'https://github.com': terminal prompts
disabled` and a cascading `Validate Files: Missing files: compose.yaml` error.
- Persistent bind mounts for komodo-periphery SSH auth require `chmod 700` on
the `ssh` directory, `600` on `id_ed25519`, and `644` on `known_hosts` and
`gitconfig`.
