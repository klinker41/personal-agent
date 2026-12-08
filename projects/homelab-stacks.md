---
topic: homelab-stacks
category: projects
tags: [komodo, gitops, docker, stacks, homelab]
updated_at: 2026-12-08T07:34:05.204512+00:00
compacted_at: 2026-12-08T07:34:05.204512+00:00
compacted_bullets: 45
confidence: 1.0
---

# Homelab-Stacks

## GitOps & Komodo Architecture

- **Repo & Sync**: `/workspace/homelab-stacks` (`klinker41/homelab-stacks`)
  manages 34 Komodo v2 stacks across 6 environments (`unraid-nas`,
  `unraid-seedbox`, `unraid-aibox`, `pi-studio`, `pi-lab`, `pi-swarm`). Stacks
  `<prefix>-<subpath>` map to `stacks/<host>/<subpath>/compose.yaml` with
  `${VAR_NAME}` substitution. `syncs/homelab.toml` (`homelab-sync` Resource
  Sync, `match_tags = ["gitops"]`) binds `environment` entries to encrypted
  Komodo `Variable` resources via `VAR_NAME=[[KOMODO_SECRET_NAME]]`. Commit
  UI/API edits on `gitops`-tagged resources to `syncs/homelab.toml` or sync
  reverts them.
- **Deploy Procedure**: Pushing to `main` triggers the two-stage `gitops-deploy`
  Procedure at
  `https://komodo.klinker-cabin.computer/listener/github/procedure/gitops-deploy`:
  Stage 1 runs `RunSync` (`homelab-sync`); Stage 2 runs
  `BatchDeployStackIfChanged` (`Deploy Changed Stacks`,
  `pattern = "nas-*,seedbox-*,pi-studio-*"`, omitting `aibox-*` since AIBox
  stays off when idle). Because `gitops-deploy` self-locks while running, edits
  to it in `syncs/homelab.toml` require `km execute -y run-sync homelab-sync`
  directly on `komodo-core`.
- **Core & Periphery**: `komodo-core`, `komodo-mongo`, and `komodo-periphery`
  (UI `https://komodo.klinker-cabin.computer`) run on `unraid-nas`
  (`stacks/unraid-nas/komodo/compose.yaml`, host
  `/mnt/user/docker/komodo/compose.yaml`), polling every 15s
  (`KOMODO_MONITORING_INTERVAL: 15-sec`). Periphery clones stacks to
  `/mnt/user/docker/komodo/periphery/stacks/<stack>/stacks/unraid-nas/<subpath>`.
  After a power outage or `nas` reboot, remote Periphery agents (e.g.,
  `unraid-seedbox`) may transiently report `Server <id> is not connected` while
  reconnecting even when healthy.
- **Auto-Updates & Watchtower**: Daily `Global Auto Update` (03:00 MT / 10:00
  UTC, in `syncs/homelab.toml`) pulls `:latest` images and recreates stacks
  with `poll_for_updates = true` and `auto_update = true` (e.g.,
  `pi-studio-files`). `komodo-core` and `komodo-periphery` are excluded
  (`komodo.skip` labels, `PROTECTED_CONTAINERS`) so Periphery cannot kill
  itself mid-deploy; dedicated Watchtower stacks (`nas-`, `seedbox-`, `aibox-`,
  `pi-studio-watchtower`) run `nickfedor/watchtower:latest`
  (`WATCHTOWER_SCHEDULE=0 0 4 * * *`, `WATCHTOWER_CLEANUP=true`; `unraid-aibox`
  sets `send_alerts = false`) scoped strictly to `komodo-core` and
  `komodo-periphery`.
- **Test Invariants (`tests/test_stacks.py`)**: Enforces Watchtower scoping, no
  Docker memory limits (`deploy`, `memory`, `mem_limit`, `memswap_limit`) on
  `antigravity` (planned 96 GiB RAM upgrade) or `jellyfin`, and `antigravity`'s
  persistent `.android` ADB keypair mount.
- **Alerting**: `slack-homelab` routes Komodo Slack alerts (`cpu_warning: 90%`,
  `cpu_critical: 99%` on `unraid-nas`, `unraid-seedbox`, `pi-studio`;
  `unraid-nas` sets `send_cpu_alerts = false` under `[server.config]`). Its
  problem-only `alert_types` allowlist suppresses routine `Global Auto Update`,
  `ScheduleRun` (`Backup Core Database`, `Rotate Server Keys`), and
  `homelab-sync` updates; it omits the `gitops` tag and `[[alerter]]` entry in
  `syncs/homelab.toml` so its failure-only config persists.

## Site-to-Site WireGuard VPN (`gluetun`)

- **Tunnel & DDNS**: Boulder connectivity (`klinker.computer` UDP `51820`,
  updated by `cloudflare-ddns`) uses 4 Gluetun WireGuard services
  (`gluetun-home`, `gluetun-home-backup` across `unraid-nas`, `unraid-seedbox`,
  `unraid-aibox`). Because Gluetun requires a raw IPv4 `Endpoint`, all 4 mount
  `/tmp/wg0.conf:ro` and run an inline `/bin/sh` entrypoint resolving
  `klinker.computer` into `/gluetun/wireguard/wg0.conf` at startup and every 5
  minutes, restarting `/gluetun-entrypoint` in-place without dropping the
  network namespace.
- **Shared-Namespace Dependents**: Containers using `network_mode`
  (`service:<gluetun>` or `container:<gluetun>`) must be recreated via Compose
  whenever upstream Gluetun is recreated/updated:
  - `semaphore-boulder` (`nas-management`, Uptime Kuma ID `68`, port
    `3008:3000` at `https://ansible-boulder.klinker-cabin.computer` via
    `service:gluetun-home`, reaching `pi-studio` `192.168.1.72`).
  - `rsync-backup` (`nas-`, `seedbox-`, `aibox-files` via
    `service:gluetun-home-backup`).

## Raspberry Pi Clusters & Ansible

- **Ansible Playbooks**: Stored on `unraid-nas` at
  `/mnt/user/docker/ansible-{estes,boulder}/main/` (`install-docker.yml`,
  `remove-docker.yml`, `setup-docker.yml`, `configure-reboot-scripts.yml`,
  `setup-nas.yml`). `setup-nas.yml` probes I2C `0x5a` and configures the ATX
  Power Management HAT with watchdog enabled (`i2cset -y 1 0x5a 0x35 0x80`) and
  always-on auto power restore (`i2cset -y 1 0x5a 0x34 0x03`).
- **Swarm Periphery**: `pi-swarm` (`pi-rack-1`,
  `PERIPHERY_CONNECT_AS=pi-swarm-node`) and `pi-lab` (`pi-lab-nas`,
  `PERIPHERY_CONNECT_AS=pi-lab-node`) run `komodo_periphery` as a Swarm service
  constrained to `node.role == manager` with keys at `/etc/komodo/keys`.
- **Pi Swarm (19 nodes)**: Manager `pi-rack-1` (`192.168.1.78`); storage
  workers `pi-rack-5` (`primary-storage=true, storage=true`) and `pi-rack-6..8`
  (`storage=true`); compute workers `pi-rack-2..4`, `pi-rack-9..10`,
  `pi-rack-cm-1..3`, and 6 `super6c-1-*` nodes.
- **Pi Lab**: `pi-lab-control-1` (`192.168.1.92`) reaches LAN via bridge `br0`
  (`eth0`, `eth1`) on `pi-lab-nas` (`192.168.1.113`).
  `/etc/systemd/system/br0-forward-allow.service` (`PartOf=docker.service`,
  `WantedBy=multi-user.target docker.service`) inserts
  `iptables -I FORWARD -i br0 -j ACCEPT` and `-o br0 -j ACCEPT` so Docker's
  `FORWARD DROP` policy does not block bridged traffic.

## Host-Specific Stack Notes

### `unraid-nas` (`192.168.1.95`, also `unraid-server`)

#### Reverse Proxy & CrowdSec (`nas-reverse-proxy`)

- Runs `nginx-proxy-manager` (admin API port `81`, SQLite
  `/mnt/user/docker/nginx-proxy-manager/data/database.sqlite`),
  `cloudflare-ddns`, `crowdsec` (config `/mnt/user/docker/crowdsec/config`),
  `crowdsec-web-ui`, and `cs-unifi-bouncer`.
- `crowdsec` + `cs-unifi-bouncer` sync active bans to the Cabin UniFi firewall
  drop/block group (`https://192.168.1.181:443`), protecting WAN ingress across
  all `.klinker-cabin.computer` services (including `unraid-seedbox`). On
  `crowdsec` restart, LAPI (port `8080`) takes ~9s to initialize, causing
  `cs-unifi-bouncer` (`http://crowdsec:8080/v1/decisions/stream`) to briefly
  restart-loop and trigger a transient Komodo unhealthy alert.
- **Local Whitelists** (under `/mnt/user/docker/crowdsec/config/`):
  - `parsers/s02-enrich/immich-whitelist.yaml` (`homelab/immich-whitelist`):
    whitelists `GET` 404s on `photos.klinker-cabin.computer` matching
    `(?i)^/api/assets/[a-f0-9-]+/thumbnail([?]|$)`.
  - `postoverflows/s01-whitelist/boulder-home-whitelist.yaml` (mounted to
    `/etc/crowdsec/postoverflows/s01-whitelist/boulder-home-whitelist.yaml`):
    whitelists the Boulder home WAN IP via
    `LookupHost('home.klinker.computer')` so `cs-unifi-bouncer` does not block
    inter-site traffic or Uptime Kuma probes.

#### AI / Antigravity (`nas-ai`)

- Separate from `nas-buildbox` so `antigravity-plugin` reaches
  `http://homelab-ops:5005/sse` via `ai_default`, `ANTIGRAVITY_*` secrets scope
  to `nas-ai`, and `nas-buildbox` deploys do not restart `antigravity`. Pushing
  edits to `nas-ai`'s `compose.yaml` triggers GitOps recreation and disconnects
  active sessions.
- **Mounts & Network**: `/mnt/user/media/Reels:/reels` (Instagram Reels),
  `/mnt/user/docker/Instagram:/instagram` (`cookies.txt`),
  `/mnt/user/docker/antigravity/android:/home/developer/.android` (ADB
  keypairs), `/mnt/user/build/antigravity/{gradle,m2}` ->
  `/home/developer/{.gradle,.m2}` (`GRADLE_USER_HOME=/home/developer/.gradle`),
  and `/mnt/user/docker/gradle-cache/init.d` rw ->
  `/home/developer/.gradle/init.d` (no `:ro` so `entrypoint.sh`'s `chown -R`
  succeeds); joins external network `gradle-cache`.
- **GitHub App**: `GITHUB_APP_ID=5864331`,
  `GITHUB_APP_INSTALLATION_ID=184407633`, `GITHUB_APP_PRIVATE_KEY_PATH`:
  `/home/developer/.gemini/jklinker-antigravity-bot.2026-11-21.private-key.pem`.

#### Buildbox, Jenkins & Gradle Cache (`nas-buildbox`)

- Cache-backed `/mnt/user/build` keeps heavy build caches/workspaces off
  `docker.img` and outside nightly `/mnt/user/docker` `rsync-backup` runs
  (mounted in `filebrowser-quantum` at `/srv/build`).
- `jenkins` (`https://jenkins.klinker.computer`): mounts
  `/mnt/user/docker/jenkins/home` (`1000:1000`) -> `/var/jenkins_home`
  (controller state, `jobs/<job>/config.xml` reloaded by restarting `jenkins`
  via Komodo, GitHub credentials ID `klinker41`, archived artifacts at
  `jobs/<job>/builds/<build-number>/archive` copied from ephemeral agents).
- `jenkins-android-agent` (`unraid-server-android-agent`): JDK 21,
  `android-37.2`, `build-tools/37.0.0`; mounts
  `/mnt/user/build/jenkins/{gradle,work,m2}` (`1000:1000`) ->
  `/home/jenkins/{.gradle,work,.m2}` and
  `/mnt/user/docker/gradle-cache/init.d:/home/jenkins/.gradle/init.d:ro`.
- `jenkins-docker-agent` (`unraid-server-docker-agent`): mounts host Docker
  socket to spawn intermediate `docker build` containers directly on NAS.
- `gradle-cache` (`gradle/build-cache-node:latest`): mounts
  `/mnt/user/build/gradle-cache-node:/data` and
  `/mnt/user/docker/gradle-cache/conf:/data/conf` (no host ports), defines the
  `gradle-cache` network, and shares
  `/mnt/user/docker/gradle-cache/init.d/remote-cache.gradle.kts` targeting
  `http://gradle-cache:5071/cache/`.

#### Media & Torrent Automation

- `nas-media-playback`: `jellyfin` sets
  `<ParallelImageEncodingLimit>2</ParallelImageEncodingLimit>` in
  `/mnt/user/docker/jellyfin/config/config/system.xml` to prevent OOM crashes
  thumbnailing ultra-high-res photos in `/mnt/user/home/jklinker/Photo Shoots`,
  and mounts `animation-generator/movies/` into its `Videos` library.
- `nas-media-pipeline-processing` (Compose project
  `media-pipeline-processing`): runs `tdarr-server` (service `tdarr`),
  `tdarr-node` (registered as `unraid-server`, QSV/VAAPI), `metadata-remote`,
  and `rename`.
- `autobrr` (`https://autobrr.klinker-cabin.computer`, SQLite
  `/mnt/user/docker/autobrr/config/autobrr.db`): joins 7 IRC networks
  (`irc.seedpool.org`, `irc.rizon.net`, `irc.torrentleech.org`,
  `irc.reelflix.cc`, `irc.lst.gg`, `irc.p2p-network.net`,
  `irc.myanonamouse.net`). `mousetrap` (`unraid-seedbox`) updates the MAM
  session ID via an autobrr API key; Homepage polls stats via a read-scoped API
  key. Filter priorities: Sonarr/Radarr trackers (ReelFliX, SeedPool, LST,
  TorrentLeech) `100`, `Qui Cross Seed` (webhook
  `https://qui.klinker-cabin.computer/api/cross-seed/webhook/check`) `10`,
  standalone `0`.
- **Private Tracker Routing (Prowlarr / Sonarr / Radarr)**: Prowlarr syncs
  private indexers as `<Tracker> (Prowlarr)` (e.g., `SeedPool (Prowlarr)`,
  `TorrentLeech (Prowlarr)`) routing to `qBittorrent Private` (unmatched fall
  back to `qBittorrent`). Sonarr's Delay Profile sets `torrentDelay: 0` so
  Autobrr pushes grab immediately to protect seed ratios.

#### Dashboards & Files (`nas-dashboard`, `nas-files`)

- `nas-dashboard`: runs `inverter-dashboard`
  (`jklinker/inverter-dashboard:latest`, owns `/dev/ttyUSB0`, SQLite
  `/mnt/user/docker/inverter-dashboard/inverter.db`, linked from Homepage's
  **Solar Generation** card at `https://inverter.klinker-cabin.computer`,
  built/pushed via Jenkins job `inverter-dashboard` `H/15 * * * *` `SCMTrigger`
  triggering Komodo `DeployStack`), `home-api-server`, `trmnl-dashboard`, and
  `homepage` (`gethomepage/homepage`, widgets at
  `/mnt/user/docker/homepage/config/widgets.yaml`; `unRAID Server` and
  `Media Storage` use the local resources widget while `unRAID Seedbox`,
  `Pi Studio`, `Seedbox Storage`, and `Backup Storage` poll Glances on
  `unraid-seedbox` and `pi-studio`).
- `nas-files`: `rsync-backup` runs daily at 01:00 `America/Denver`
  (`RSYNC_CRONTAB=0 1 * * *`) to `192.168.1.72:/mnt/external_hdd/backup/server`
  using `-rtv --timeout=7200 --delete`. Mappings:
  `/mnt/user/{ai,docker,downloads,gaming,photos}` -> matching subdirs,
  `/mnt/user/home` -> `homes`, `/boot` (Unraid flash) -> `unraid`.

### `unraid-seedbox` (`192.168.1.46`)

- **Host**: 30.8 GiB RAM with 0 swap.
- `seedbox-torrent`: `qbittorrent` (`binhex/arch-qbittorrentvpn`, WebUI port
  `8081`, `https://qbittorrent.klinker-cabin.computer`,
  `/mnt/user/docker/qbittorrent/config/wireguard/wg0.conf`, `VPN_PROV=pia`,
  `VPN_CLIENT=wireguard`, `STRICT_PORT_FORWARD=yes`, endpoint
  `netherlands.pvt.site:1337`), `qbittorrent-private`
  (`lscr.io/linuxserver/qbittorrent`, WebUI `http://192.168.1.46:8086`), `qui`
  (`https://qui.klinker-cabin.computer`, healthcheck `localhost:7476`),
  `mousetrap` (healthcheck `127.0.0.1:39842`), and `upload-assistant`.
- `seedbox-files`: `rsync-backup` (`tun0` `192.168.2.4/32` via
  `gluetun-home-backup`) also serves as an alternate hop to `pi-studio`
  (`192.168.1.72`) when `gluetun-home` is unhealthy.

### `unraid-aibox` (`192.168.1.57`, Komodo ID `22`)

- **Power & Hardware**: stays off when idle; wakes via WoL from `unraid-nas`
  (MACs `1a:4b:24:c7:26:c5`, `bc:fc:e7:3b:d2:f0`) and requires re-arming WoL on
  `eth0` and `eth1` after every boot/reboot. Runs 32 GB RAM and an RTX 2000 Ada
  GPU; `/boot/config/go` persists `nvidia-smi -pm 1` and a 50 W power limit
  (`nvidia-smi -pl 50`, down from 70 W) for thermals.
- **Stacks & Docker Storage**: hosts 5 core stacks (`aibox-dashboard`,
  `aibox-files`, `aibox-gaming`, `aibox-photos`, `aibox-ai`) plus
  `aibox-watchtower` on a 50 GB vdisk (`/mnt/user/system/docker/docker.img`).
  Five GPU/CUDA/gaming images (`wolf-den`, `wolf`, `ollama`,
  `immich-machine-learning:release-cuda`, `strata:latest-cuda13`) consume
  ~24 GB; with utility containers (`komodo-periphery`, `glances`,
  `filebrowser`, `gluetun`, `rsync-backup`) and named volumes
  (`nvidia-driver-vol`, `photos_model-cache`) under `/var/lib/docker/volumes`,
  baseline usage stays near Unraid's 70% warning threshold.
- `aibox-ai`: runs `ghcr.io/niko1221/strata:latest-cuda13` with Qwen4-35B-A3B
  (`FAMILY=qwen4-35b-a3b`, `MODEL=UD-IQ4_XS`, `VISION=off`, `CONTEXT=131072`,
  `KV=int8`, `API_KEY=${STRATA_API_KEY}`, `stop_grace_period: 120s`); weights
  and packs persist under `/mnt/user/ai/strata/{models,packs}/`.
- `aibox-gaming`: `wolf` and `wolf-den` share `/var/run/wolf/wolf.sock`;
  `wolf-den` requires `/var/run/wolf:rw` and write permissions on `wolf.sock`
  for its ASP.NET Core process to connect to the Wolf API.
- `aibox-files`: `rsync-backup` syncs weekly to
  `192.168.1.72:/mnt/external_hdd/backup/aibox/` as `jklinker`; requires
  `--omit-dir-times` (`-O`) if the top-level destination directory is owned by
  `root:root` to avoid non-zero exits from timestamp warnings.

### `pi-studio` (`192.168.1.72`, Boulder)

- **Host & Komodo**: 13.8 GiB SD card rootfs plus `/mnt/external_hdd`, with no
  site-to-site WireGuard route to Estes LAN. Uses Komodo inbound WebSocket
  (`address: ""`): `komodo-periphery` connects outbound to `komodo-core` on
  `unraid-nas` (port `9120`, `KOMODO_RESOURCE_POLL_INTERVAL: 1-hr`) at
  `wss://komodo.klinker-cabin.computer/ws/periphery?server=pi-studio`.
- `pi-studio-dashboard`: `glances` and `uptime-kuma`
  (`https://uptime.klinker.computer`, SQLite `/home/jklinker/uptime/kuma.db`).
  The `Estes Battery` monitor (ID `80`, `Server` group, `all` status page)
  polls `https://home-api.klinker-cabin.computer/api/solar` every 120s (48s
  timeout, 2 retries, `HTTP(s) - Json Query`) and alerts Slack below 50%.
- `pi-studio-reverse-proxy`: `nginx-proxy-manager` (`openresty`),
  `cloudflare-ddns`, `crowdsec`, `cs-unifi-bouncer`, and `crowdsec-web-ui`.
- `pi-studio-files`: `rsync-backup` and `filebrowser-quantum`
  (`https://files.klinker.computer`, config
  `/home/jklinker/filebrowser-quantum/data/config.yaml`), exposing `/srv/home`
  and `/srv/backup` (from `/mnt/external_hdd`) with
  `rules: [{ folderPath: "/", viewable: true }]` for on-demand browsing
  (`GetFsInfoViewableOnly`), avoiding container-layer SQLite indexing
  (`/home/filebrowser/tmp/sql/index_all.db`) and waking spun-down
  `/mnt/external_hdd`.
