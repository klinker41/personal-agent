---
topic: homelab-stacks
category: projects
tags: [komodo, gitops, docker, stacks, homelab]
updated_at: 2026-12-22T07:01:23.581562+00:00
compacted_at: 2026-12-21T07:33:29.781483+00:00
compacted_bullets: 57
compacted_chars: 20086
confidence: 1.0
---

# Homelab-Stacks

## GitOps & Komodo Architecture

- **Repo & Sync**: `/workspace/homelab-stacks` (`klinker41/homelab-stacks`)
  manages 34 Komodo v2 stacks across 6 environments (`unraid-nas`,
  `unraid-seedbox`, `unraid-aibox`, `pi-studio`, `pi-lab`, `pi-swarm`).
  `<prefix>-<subpath>` maps to `stacks/<host>/<subpath>/compose.yaml` with
  `${VAR_NAME}` substitution. `syncs/homelab.toml` (`homelab-sync`,
  `match_tags = ["gitops"]`) declares servers, alert thresholds, and encrypted
  `Variable` bindings (`VAR_NAME=[[KOMODO_SECRET_NAME]]`); commit UI/API edits
  on `gitops`-tagged resources or sync reverts them.
- **Deploy Procedure**: Pushing to `main` triggers `gitops-deploy`
  (`https://komodo.klinker-cabin.computer/listener/github/procedure/gitops-deploy`):
  Stage 1 `RunSync` (`homelab-sync`), Stage 2 `BatchDeployStackIfChanged`
  (`Deploy Changed Stacks` for `nas-*`, `seedbox-*`, `aibox-*`, `pi-studio-*`).
  It self-locks while running, so edits to it in `syncs/homelab.toml` fail
  Stage 1 on webhooks; run `km execute -y run-sync homelab-sync` on
  `komodo-core`.
- **Core, Periphery & Git Auth**: `komodo-core` (port `9120`, mounts
  `/config/keys`, `/backups`, `/syncs`, `komodo_default` alias `core`),
  `komodo-mongo`, and `komodo-periphery` run on `unraid-nas`
  (`stacks/unraid-nas/komodo/compose.yaml`, host
  `/mnt/user/docker/komodo/compose.yaml`, UI
  `https://komodo.klinker-cabin.computer`), polling every 15s
  (`KOMODO_MONITORING_INTERVAL: 15-sec`). `/mnt/user/docker/komodo/.env`
  (`0600`) holds `KOMODO_DB_PASSWORD`, `KOMODO_WEBHOOK_SECRET`, and
  `KOMODO_JWT_SECRET`. Periphery clones to
  `/mnt/user/docker/komodo/periphery/stacks/<stack>/stacks/unraid-nas/<subpath>`.
  `unraid-nas`, `unraid-seedbox`, `unraid-aibox`, and `pi-studio` auth via
  `/root/.ssh` and `/root/.gitconfig` mounts
  (`/mnt/user/docker/komodo/{ssh,gitconfig}` on Unraid;
  `/home/jklinker/komodo/{ssh,gitconfig}` on `pi-studio`). After outages or
  `nas` reboots, remote Periphery agents (e.g., `unraid-seedbox`) may
  transiently report `Server <id> is not connected`.
- **Auto-Updates & Watchtower**: Daily `Global Auto Update` (03:00 MT / 10:00
  UTC; image prune 00:00 UTC / 17:00 MT) recreates stacks with
  `poll_for_updates = true` and `auto_update = true` (e.g., `pi-studio-files`).
  It excludes `komodo-core`/`komodo-periphery` (`komodo.skip`,
  `PROTECTED_CONTAINERS`) and Swarm `komodo_periphery` (not Komodo-managed).
  `{nas,seedbox,aibox,pi-studio}-watchtower` (`nickfedor/watchtower:latest`,
  `WATCHTOWER_SCHEDULE=0 0 4 * * *`, `WATCHTOWER_CLEANUP=true`) update only
  those two containers on Compose hosts.
- **Tests (`tests/test_stacks.py`)**: Validates `syncs/homelab.toml`,
  Watchtower scoping, no Docker memory limits (`deploy`, `memory`, `mem_limit`,
  `memswap_limit`) on `antigravity` (planned 96 GiB RAM upgrade) and `jellyfin`,
  `antigravity`'s persistent `.android` mount, and `nas-ai` `media-generator`
  `BASE_URL` (`test_nas_ai_media_generator_base_url`).
- **Alerting**: `slack-homelab` routes Komodo Slack alerts (`cpu_warning: 90%`,
  `cpu_critical: 99%` on `unraid-nas`, `unraid-seedbox`, `pi-studio`;
  `unraid-nas` sets `send_cpu_alerts = false` under `[server.config]`). Its
  problem-only `alert_types` allowlist suppresses `Global Auto Update`,
  `ScheduleRun` (`Backup Core Database`, `Rotate Server Keys`), and
  `homelab-sync` updates. It omits `gitops` and `[[alerter]]` in
  `syncs/homelab.toml` so UI config persists.

## Reverse Proxy, Security & Networking

- **NPM Default-Deny & Basic Auth**: Both `unraid-nas` and `pi-studio` NPM
  instances default-deny (403) via `/data/nginx/custom/server_proxy.conf`
  including `/data/nginx/custom/admin_allowlist.conf` (`127.0.0.1/32`,
  `192.168.1.0/24`, `192.168.2.0/24`, `172.16.0.0/12`, Boulder/Estes DDNS IPs).
  `allow all` exceptions: `dashboard`, `jellyfin`, `jellyseerr/request`,
  `photos`, `podcast.klinker.media` (`unraid-nas`), `/listener/github/` on
  `komodo`, and `uptime.klinker.computer` (`pi-studio`). Basic auth Access Lists
  protect `home-api.klinker-cabin.computer`,
`monitoring-studio.klinker.computer`,
  and `audiobook-metadata.klinker-cabin.computer`.
- **Reverse Proxy Sidecars & CrowdSec**: Both sites'
  `reverse-proxy/compose.yaml` run `nginx-proxy-manager`, `cloudflare-ddns`,
  `crowdsec` (`DISABLE_ONLINE_API=false`, CAPI bouncer origin),
  `crowdsec-web-ui`, `cs-unifi-bouncer`, and `alpine:latest`
  `npm-allowlist-updater`. On `unraid-nas`, `cs-unifi-bouncer` syncs bans to
  UCK G2 Plus (`https://192.168.1.181:443`, e.g., `cs-unifi-bouncer-ipv4-0`),
  protecting `.klinker-cabin.computer` WAN ingress incl. `unraid-seedbox`. ~9s
  LAPI (`8080`) init on `crowdsec` restart causes a brief bouncer restart-loop
  and Komodo alert. Local `unraid-nas` whitelists under
  `/mnt/user/docker/crowdsec/config/`:
  - `parsers/s02-enrich/immich-whitelist.yaml` (`homelab/immich-whitelist`):
    `GET` 404s on `photos.klinker-cabin.computer` matching
    `(?i)^/api/assets/[a-f0-9-]+/thumbnail([?]|$)`.
  - `postoverflows/s01-whitelist/boulder-home-whitelist.yaml` (mounted to
    `/etc/crowdsec/postoverflows/s01-whitelist/boulder-home-whitelist.yaml`):
    Boulder WAN IP via `LookupHost('home.klinker.computer')` for inter-site
    traffic and Uptime Kuma probes.
- **Internalized Traffic**: Removed host ports/NPM hosts for `flaresolverr`
  (Prowlarr uses `http://flaresolverr:8191/`), `homelab-ops`, `mousetrap`,
  `monitoring-seedbox`, `monitoring-aibox`, `metube`, and `prototype`.
  Homepage/TRMNL poll seedbox/aibox Glances over LAN (`192.168.1.46:61208`,
  `192.168.1.57:61208`) and `home-api` via `http://home-api-server:5002/api/`.
- **Site-to-Site WireGuard (`gluetun`)**: Boulder (`klinker.computer` UDP
  `51820`, updated by `cloudflare-ddns`) uses `gluetun-home` and
  `gluetun-home-backup` on `unraid-nas`. Both mount `/tmp/wg0.conf:ro` and run
  an inline `/bin/sh` entrypoint resolving `klinker.computer` to raw IPv4 in
  `/gluetun/wireguard/wg0.conf` at startup and every 5m, restarting
  `/gluetun-entrypoint` in-place without dropping the network namespace.
  Shared-namespace dependents (recreate via Compose on Gluetun updates):
  - `semaphore-boulder` (`nas-management`, Kuma ID `68`, port `3008:3000`,
    `https://ansible-boulder.klinker-cabin.computer` via `service:gluetun-home`,
    reaching `pi-studio` `192.168.1.72`).
  - `rsync-backup` (`nas-files` via `service:gluetun-home-backup`).

## Raspberry Pi Clusters & Ansible

- **Ansible Playbooks** (on `unraid-nas` under
  `/mnt/user/docker/ansible-{estes,boulder}/main/`):
  - `ansible-boulder`: Manages only `pi-studio` (`inventory-2.yml`, weekly cron
    `0 7 * * 0` running `update-nodes.yml`, plus `ping.yml`,
    `setup-storage-2.yml`); legacy `pi-lab` and OpenClaw files were removed.
  - `ansible-estes`: Includes `install-docker.yml`, `remove-docker.yml`,
    `setup-docker.yml`, `configure-reboot-scripts.yml`, and `setup-nas.yml`
    (probes I2C `0x5a` for ATX Power Management HAT watchdog
    `i2cset -y 1 0x5a 0x35 0x80` and auto power restore
    `i2cset -y 1 0x5a 0x34 0x03`). `update-swarm.yml` (`hosts:
    pi-swarm-managers[0]`) and `update-nodes.yml` (`pi-lab`, `pi-lab-nas`)
    include a post-reboot `update-periphery` play that waits for Swarm active
    state, updates `komodo_periphery` to `ghcr.io/moghtech/komodo-periphery:2`,
    and runs `docker image prune -f`.
- **Swarm Periphery**: `pi-swarm` (`pi-rack-1`,
  `PERIPHERY_CONNECT_AS=pi-swarm-node`) and `pi-lab` (`pi-lab-nas`,
  `PERIPHERY_CONNECT_AS=pi-lab-node`) run `komodo_periphery` as a Swarm service
  on `node.role == manager` with keys at `/etc/komodo/keys`.
- **Pi Swarm (19 nodes)**: Manager `pi-rack-1` (`192.168.1.78`); storage
  `pi-rack-5` (`primary-storage=true, storage=true`), `pi-rack-6..8`
  (`storage=true`); compute `pi-rack-2..4`, `pi-rack-9..10`,
  `pi-rack-cm-1..3`, and 6 `super6c-1-*` nodes.
- **Pi Lab**: `pi-lab-control-1` (`192.168.1.92`) reaches LAN via bridge `br0`
  (`eth0`, `eth1`) on `pi-lab-nas` (`192.168.1.113`).
  `/etc/systemd/system/br0-forward-allow.service` (`PartOf=docker.service`,
  `WantedBy=multi-user.target docker.service`) inserts `iptables -I FORWARD`
  `ACCEPT` rules for `-i br0`/`-o br0` to bypass Docker's `FORWARD DROP`.

## Hosts & Stacks

### `unraid-nas` / `unraid-server` (`192.168.1.95`)

- **`nas-reverse-proxy`**: Hosts NPM (API `81`, SQLite
  `/mnt/user/docker/nginx-proxy-manager/data/database.sqlite`),
  `cloudflare-ddns`, `crowdsec` (`/mnt/user/docker/crowdsec/config`),
  `crowdsec-web-ui`, `cs-unifi-bouncer`, and `npm-allowlist-updater`.
- **`nas-ai`** (`stacks/unraid-nas/ai/compose.yaml`): Split from `nas-buildbox`
  so `antigravity-plugin` reaches `http://homelab-ops:5005/sse` via
`ai_default`,
  `ANTIGRAVITY_*` secrets stay scoped, and `nas-buildbox` deploys do not
  restart `antigravity` (pushing `nas-ai` `compose.yaml` disconnects active
  sessions).
  - Mounts & Net: `/mnt/user/media/Reels:/reels`,
    `/mnt/user/docker/Instagram:/instagram` (`cookies.txt`),
    `/mnt/user/docker/antigravity/android:/home/developer/.android`,
    `/mnt/user/build/antigravity/{gradle,m2}` -> `/home/developer/{.gradle,.m2}`
    (`GRADLE_USER_HOME=/home/developer/.gradle`),
    `/mnt/user/docker/gradle-cache/init.d` rw ->
    `/home/developer/.gradle/init.d` (no `:ro` for `entrypoint.sh` `chown -R`);
    joins external `gradle-cache` net.
  - Auth & Models: `GITHUB_APP_ID=5864331`,
    `GITHUB_APP_INSTALLATION_ID=184407633`, `GITHUB_APP_PRIVATE_KEY_PATH`:
    `/home/developer/.gemini/jklinker-antigravity-bot.2026-11-21.private-key.pem`.
    Overrides `TIER_MODEL_FLASH=gemini-helium-medium` and
    `TIER_MODEL_FLASH_LITE=custom-openai-qwen4-35b-a3b-ud-iq4_xs-medium`; omits
    `TIER_MODEL_PRO` to inherit `gemini-4-neon-xhigh`. `media-generator` sets
    `BASE_URL=https://podcast.klinker.media`.
- **`nas-buildbox`**: Cache-backed `/mnt/user/build` keeps caches/workspaces off
  `docker.img` and nightly `/mnt/user/docker` `rsync-backup` (mounted in
  `filebrowser-quantum` at `/srv/build`).
  - `jenkins` (`https://jenkins.klinker.computer`):
    `/mnt/user/docker/jenkins/home` (`1000:1000`) -> `/var/jenkins_home`
    (reload `jobs/<job>/config.xml` via Komodo restart; GitHub cred `klinker41`;
    artifacts at `jobs/<job>/builds/<build-number>/archive`). Job `basalt`
    (`jobs/basalt/config.xml`, `1000:1000`, `0644`) builds
    `https://github.com/jesdga95/basalt.git` (`main`) with `--build-arg
    BASALT_MODELS=qwen4exp`, tags `:latest`, `:<version>`, `:<version>-<sha>`,
    pushes to Docker Hub, and prunes dangling images + build cache > `25GB`.
  - `jenkins-android-agent` (`unraid-server-android-agent`): JDK 21,
    `android-37.2`, `build-tools/37.0.0`; mounts
    `/mnt/user/build/jenkins/{gradle,work,m2}` (`1000:1000`) ->
    `/home/jenkins/{.gradle,work,.m2}` and
    `/mnt/user/docker/gradle-cache/init.d:/home/jenkins/.gradle/init.d:ro`.
  - `jenkins-docker-agent` (`unraid-server-docker-agent`): mounts host Docker
    socket for `docker build`.
  - `gradle-cache` (`gradle/build-cache-node:latest`):
    `/mnt/user/build/gradle-cache-node:/data`,
    `/mnt/user/docker/gradle-cache/conf:/data/conf` (no host ports), defines
    `gradle-cache` net, shares
    `/mnt/user/docker/gradle-cache/init.d/remote-cache.gradle.kts`
    (`http://gradle-cache:5071/cache/`).
- **`nas-files`**:
  - `filebrowser-quantum`: mounts `/mnt/remotes/seedbox_torrent:rslave` at
    `/srv/torrents` (`viewable: true`, on-demand browsing). Hardened with
    `/mnt/user/docker` `:ro` and `/boot`, `/srv/downloads`, `/srv/unraid`
    removed.
  - `rsync-backup-pull`: LAN passwordless SSH pull (Sun `00:30`
    `America/Denver`, key `/mnt/user/docker/rsync-backup/ssh/id_ed25519`) into
    `/mnt/docker-pool/appdata/rsync-backup/remotes/` (`seedbox/{docker,unraid}`,
    `aibox/unraid`; also `/mnt/user/appdata/...`), writing UTC `.last_pull`
    markers at `/backups/{seedbox,aibox}/.last_pull` on rsync exit `0` or `24`.
  - `rsync-backup` (`alpine:latest`, via `gluetun-home-backup`): Sun `01:00`
    `America/Denver` (`CRON_SCHEDULE=0 1 * * 0`) to
    `192.168.1.72:/mnt/external_hdd/backup/`. Env vars in `/etc/backup.env`;
    `pi-studio` SSH password in `/run/ssh_pass` (`sshpass -f /run/ssh_pass`,
    not `/etc/environment`/`SSH_PASS`). Non-empty source guards before
    `--delete` for `server`, `seedbox`, and `aibox` (`-rtvO` for `aibox`).
  - `radarr`, `sonarr`, `lidarr`, `rename` (`USE_POLLING=yes`) mount
    `/mnt/remotes/seedbox_torrent/completed:rslave`.
- **Media, Torrent & Misc Services**:
  - `nas-media-playback`: `jellyfin` sets
    `<ParallelImageEncodingLimit>2</ParallelImageEncodingLimit>` in
    `/mnt/user/docker/jellyfin/config/config/system.xml` (prevents OOM
    thumbnailing `/mnt/user/home/jklinker/Photo Shoots`) and mounts
    `animation-generator/movies/` into `Videos`.
  - `nas-media-pipeline-processing` (project `media-pipeline-processing`):
    `tdarr-server` (`tdarr`), `tdarr-node` (`unraid-server`, QSV/VAAPI, video
    GID `18` for `/dev/dri`), `metadata-remote`, `rename`.
  - `autobrr` (`https://autobrr.klinker-cabin.computer`, SQLite
    `/mnt/user/docker/autobrr/config/autobrr.db`): 7 IRC networks
    (`irc.seedpool.org`, `irc.rizon.net`, `irc.torrentleech.org`,
    `irc.reelflix.cc`, `irc.lst.gg`, `irc.p2p-network.net`,
    `irc.myanonamouse.net`); `mousetrap` (`unraid-seedbox`) updates MAM session
    ID via API key; Homepage polls stats via read-scoped API key. Priorities:
    Sonarr/Radarr trackers (ReelFliX, SeedPool, LST, TorrentLeech) `100`,
    `Qui Cross Seed`
    (`https://qui.klinker-cabin.computer/api/cross-seed/webhook/check`) `10`,
    standalone `0`. Prowlarr syncs private indexers as `<Tracker> (Prowlarr)`
    -> `qBittorrent Private` (unmatched -> `qBittorrent`); Sonarr Delay Profile
    sets `torrentDelay: 0`.
  - `photos/compose.yaml` sets `IMMICH_TRUSTED_PROXIES`.
  - `speedtest-tracker` listens on port `8084:8084`.
- **`nas-dashboard`**: `inverter-dashboard`
  (`jklinker/inverter-dashboard:latest`, owns `/dev/ttyUSB0`, SQLite
  `/mnt/user/docker/inverter-dashboard/inverter.db`, Homepage **Solar
  Generation** card at `https://inverter.klinker-cabin.computer`, built by
  Jenkins `inverter-dashboard` `H/15 * * * *` `SCMTrigger` -> Komodo
  `DeployStack`), `home-api-server`, `trmnl-dashboard`, and `homepage`
  (`gethomepage/homepage`, `/mnt/user/docker/homepage/config/widgets.yaml`;
  `unRAID Server`/`Media Storage` use local resources while `unRAID Seedbox`,
  `Pi Studio`, `Seedbox Storage`, `Backup Storage`, and `unraid-aibox` poll
  Glances).

### `unraid-seedbox` (`192.168.1.46`, 30.8 GiB RAM, 0 swap)

- **NFS Export**: Privately exports `/mnt/nvme-pool/torrent` to `unraid-nas`
  (`192.168.1.95`, `all_squash,anonuid=1000,anongid=1000`), mounted via
  Unassigned Devices at `/mnt/remotes/seedbox_torrent` (`nfs4`, `automount=yes`,
  `remote_share_wait=30`) for `*arr` pickup and `nas` `filebrowser-quantum`.
- **`seedbox-torrent`**:
  - `qbittorrent` (`binhex/arch-qbittorrentvpn`, WebUI `8081`,
    `https://qbittorrent.klinker-cabin.computer`,
    `/mnt/user/docker/qbittorrent/config/wireguard/wg0.conf`, `VPN_PROV=pia`,
    `VPN_CLIENT=wireguard`, `STRICT_PORT_FORWARD=yes`,
    `netherlands.pvt.site:1337`).
  - `qbittorrent-private` (`lscr.io/linuxserver/qbittorrent`,
    `http://192.168.1.46:8086`,
    `/mnt/user/docker/qbittorrent-private/config/qBittorrent/qBittorrent.conf`:
    `Session\DiskIOType=Posix`, `FilePoolSize=5000`, `AsyncIOThreadsCount=50`,
    cutting page tables 19.27 GiB -> 1.3 MiB, ~25 GiB OS page cache).
  - `qui` (`https://qui.klinker-cabin.computer`, healthcheck `localhost:7476`)
    and `mousetrap` (healthcheck `127.0.0.1:39842`).

### `unraid-aibox` (`192.168.1.57`, Komodo ID `22`)

- **Hardware, Memory & Power**: Always-on; 32 GB RAM (~31.1 GiB usable, 0
  swap), RTX 2000 Ada GPU. Baseline RAM ~25 GiB (`strata` ~20.7 GiB, Unraid
  OS/tmpfs ~3 GiB, ZFS ARC ~1 GiB at `c_min`), leaving ~5.5 GiB headroom. Host
  Unraid Nvidia Driver plugin required by `strata` and
  `immich_machine_learning`. `/boot/config/go` sets `nvidia-smi -pm 1` and
  `-pl 70` for the upcoming Blackwell GPU; live RTX 2000 Ada stays capped at
  `50.00 W` (down from 70 W) until the swap. WoL MACs from `unraid-nas`:
  `1a:4b:24:c7:26:c5`, `bc:fc:e7:3b:d2:f0` (re-arm `eth0`/`eth1` after boot).
- **Stacks & Monitoring**: `aibox-dashboard`, `aibox-photos`, `aibox-ai`, and
  `aibox-watchtower` on 50 GB `/mnt/user/system/docker/docker.img`; Komodo
  periphery keys/stacks under `/mnt/user/docker/komodo/{keys,periphery}`. Komodo
  alerts enabled (`mem_warning = 90.0`, default `mem_critical = 95.0`).
  Monitored in Homepage (notifications, `m2-pool`/`u2-pool` storage, Glances),
  `trmnl-dashboard` (notifications), and Uptime Kuma (`AIBox`,
  `AIbox Notifications`, `Strata`).
- **`aibox-ai`**: `ghcr.io/niko1221/strata:latest-cuda13` (sole local LLM
  backend) running Qwen4-35B-A3B (`FAMILY=qwen4-35b-a3b`, `MODEL=UD-IQ4_XS`,
  `VISION=off`, `CONTEXT=131072`, `KV=int8`, `API_KEY=${STRATA_API_KEY}`,
  `stop_grace_period: 120s`); weights/packs in
  `/mnt/user/ai/strata/{models,packs}/`.
- **`aibox-photos`**: `immich-machine-learning:release-cuda`
  (`http://192.168.1.57:3003`, primary ML backend for `unraid-nas` Immich, cache
  volume `photos_model-cache`). Batches load 5 ONNX/TensorRT models (~4.2-4.3
  GiB), pushing RAM to 92-96% (OOM risk); cached models auto-unload after 300s
  idle (~231 MiB).
- **Pending Blackwell/Basalt Migration** (branch `feat/aibox-basalt-migration`):
  Upgrading RTX 2000 Ada (50 W) -> RTX PRO 4000 SFF Blackwell (70 W) and 96 GB
  DDR5 (2x48 GB), migrating Strata -> Basalt (`jklinker/basalt:latest`). NVMe
  dirs created bypassing FUSE: `/mnt/u2-pool/ai/basalt/data` (`1000:1000`,
  `0755`) and `/mnt/u2-pool/ai/basalt/models` (`0755`); downloading
  `Qwen3.8-FN-NVFP4-DQ6_K.basalt`. Cutover (do not push until user requests
  after hardware swap): merge/push branch to `main`, then delete
  `/mnt/u2-pool/ai/strata` (`/mnt/user/ai/strata`) once Basalt is running.

### `pi-studio` (`192.168.1.72`, Boulder)

- **Host & Komodo**: 13.8 GiB SD rootfs + `/mnt/external_hdd`; no WireGuard
  route to Estes LAN. `komodo-periphery` uses inbound WebSocket (`address: ""`,
  `KOMODO_RESOURCE_POLL_INTERVAL: 1-hr`) to
  `wss://komodo.klinker-cabin.computer/ws/periphery?server=pi-studio`.
- **`pi-studio-reverse-proxy` (11 containers)**:
  - Reverse proxy & security: `nginx-proxy-manager` (`openresty`),
    `cloudflare-ddns`, `crowdsec`, `cs-unifi-bouncer`, `crowdsec-web-ui`.
  - Monitoring & updates: `glances`, `komodo-periphery`, `watchtower`, and
    `uptime-kuma` (`https://uptime.klinker.computer`,
    `/home/jklinker/uptime/kuma.db`). `Estes Battery` monitor (ID `80`, `Server`
    group, `all` status page) polls
    `https://home-api.klinker-cabin.computer/api/solar` every 120s (48s timeout,
    2 retries, `HTTP(s) - Json Query`), alerting Slack below 50%.
  - Files & backup: `rsync-backup` (Sun `02:00` `America/Denver`,
    `CRON_SCHEDULE=0 2 * * 0`) and `filebrowser-quantum`
    (`https://files.klinker.computer`,
    `/home/jklinker/filebrowser-quantum/data/config.yaml`) exposing `/srv/home`
    and `/srv/backup` (`/mnt/external_hdd`) with
    `rules: [{ folderPath: "/", viewable: true }]` for on-demand browsing
    (`GetFsInfoViewableOnly`), avoiding SQLite indexing
    (`/home/filebrowser/tmp/sql/index_all.db`) and waking spun-down HDDs.

## Retired Services

- Removed: `gluetun` `seedbox`/`aibox` tunnels; `llm-plays-pokemon` (service,
  Jenkins job, appdata); `syncthing`; `upload-assistant`; `seedbox-files` and
  `aibox-files` (`filebrowser-quantum`, `gluetun-home-backup`, `rsync-backup`);
  `aibox-gaming` (`wolf`, `wolf-den`, `nvidia-driver-vol`); `ollama`; `metube`
  and the `prototype` NPM route; Unraid's `downloads` share
  (`/mnt/ssd-pool/downloads`, `/boot/config/shares/downloads.cfg`). NPM routes,
  Uptime Kuma monitors, and host directories were removed for retired `*-files`
  and `aibox-gaming` services.

- On `unraid-nas`, `nas-files` (`gluetun-home-backup` + `backup`/`rsync-backup`)
mounts `/mnt/user/home/jklinker/VPN/home-backup-wireguard.conf` and
`nas-management` (`gluetun-home` + `semaphore-boulder`) mounts
`/mnt/user/home/jklinker/VPN/home-wireguard.conf`.

- Set TIER_MODEL_PRO=gemini-pro-orchestrator-neon in
stacks/unraid-nas/ai/compose.yaml to override the pro subagent tier to
Orchestrator (Neon) without changing antigravity-docker's repo default
(gemini-4-neon-high).
- Updated test_nas_ai_antigravity_tier_model_env in tests/test_stacks.py to
require TIER_MODEL_PRO to match gemini-pro-orchestrator(?:-[a-z0-9-]+)?.
