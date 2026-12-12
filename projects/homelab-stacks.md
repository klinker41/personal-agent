---
topic: homelab-stacks
category: projects
tags: [komodo, gitops, docker, stacks, homelab]
updated_at: 2026-12-12T07:01:05.440282+00:00
compacted_at: 2026-12-10T07:36:59.905044+00:00
compacted_bullets: 41
confidence: 1.0
---

# Homelab-Stacks

## GitOps & Komodo Architecture

- **Repo & Sync**: `/workspace/homelab-stacks` (`klinker41/homelab-stacks`)
  manages 34 Komodo v2 stacks across 6 environments (`unraid-nas`,
  `unraid-seedbox`, `unraid-aibox`, `pi-studio`, `pi-lab`, `pi-swarm`). Stacks
  `<prefix>-<subpath>` map to `stacks/<host>/<subpath>/compose.yaml` with
  `${VAR_NAME}` substitution. `syncs/homelab.toml` (`homelab-sync`,
  `match_tags = ["gitops"]`) declares servers, alert thresholds, and binds
  `environment` entries to encrypted Komodo `Variable`s via
  `VAR_NAME=[[KOMODO_SECRET_NAME]]`. Commit UI/API edits on `gitops`-tagged
  resources to `syncs/homelab.toml` or sync reverts them.

- **Deploy Procedure**: Pushing to `main` triggers `gitops-deploy`
  (`https://komodo.klinker-cabin.computer/listener/github/procedure/gitops-deploy`):
  Stage 1 runs `RunSync` (`homelab-sync`); Stage 2 runs
  `BatchDeployStackIfChanged` (`Deploy Changed Stacks` for `nas-*`,
  `seedbox-*`, `aibox-*`, `pi-studio-*`). Because `gitops-deploy` self-locks
  while running, commits editing it in `syncs/homelab.toml` fail Stage 1 on
  webhook runs and require manual `km execute -y run-sync homelab-sync` on
  `komodo-core`.

- **Core & Periphery**: `komodo-core`, `komodo-mongo`, and `komodo-periphery`
  (UI `https://komodo.klinker-cabin.computer`) run on `unraid-nas`
  (`stacks/unraid-nas/komodo/compose.yaml`, host
  `/mnt/user/docker/komodo/compose.yaml`), polling every 15s
  (`KOMODO_MONITORING_INTERVAL: 15-sec`). Periphery clones stacks to
  `/mnt/user/docker/komodo/periphery/stacks/<stack>/stacks/unraid-nas/<subpath>`.
  After power outages or `nas` reboots, remote Periphery agents (e.g.,
  `unraid-seedbox`) may transiently report `Server <id> is not connected` while
  reconnecting.

- **Auto-Updates & Watchtower**: Daily `Global Auto Update` (03:00 MT / 10:00
  UTC, in `syncs/homelab.toml`) pulls `:latest` images and recreates stacks
  with `poll_for_updates = true` and `auto_update = true` (e.g.,
  `pi-studio-files`). `komodo-core` and `komodo-periphery` are excluded
  (`komodo.skip`, `PROTECTED_CONTAINERS`); dedicated
  `{nas,seedbox,aibox,pi-studio}-watchtower` stacks run
  `nickfedor/watchtower:latest` (`WATCHTOWER_SCHEDULE=0 0 4 * * *`,
  `WATCHTOWER_CLEANUP=true`) scoped strictly to those two containers.

- **Tests (`tests/test_stacks.py`)**: Validates `syncs/homelab.toml`,
  Watchtower scoping, absence of Docker memory limits (`deploy`, `memory`,
  `mem_limit`, `memswap_limit`) on `antigravity` (planned 96 GiB RAM upgrade)
  and `jellyfin`, and `antigravity`'s persistent `.android` ADB keypair mount.

- **Alerting**: `slack-homelab` routes Komodo Slack alerts (`cpu_warning: 90%`,
  `cpu_critical: 99%` on `unraid-nas`, `unraid-seedbox`, `pi-studio`;
  `unraid-nas` sets `send_cpu_alerts = false` under `[server.config]`). Its
  problem-only `alert_types` allowlist suppresses routine `Global Auto Update`,
  `ScheduleRun` (`Backup Core Database`, `Rotate Server Keys`), and
  `homelab-sync` updates; it omits the `gitops` tag and `[[alerter]]` entry in
  `syncs/homelab.toml` so this config persists.

## Site-to-Site WireGuard VPN (`gluetun`)

- **Tunnel & DDNS**: Boulder connectivity (`klinker.computer` UDP `51820`,
  updated by `cloudflare-ddns`) uses 2 Gluetun WireGuard services on
  `unraid-nas` (`gluetun-home` and `gluetun-home-backup`; `seedbox` and `aibox`
  `gluetun-home-backup` tunnels were retired). Because Gluetun requires a raw
  IPv4 `Endpoint`, both mount `/tmp/wg0.conf:ro` and run an inline `/bin/sh`
  entrypoint resolving `klinker.computer` into `/gluetun/wireguard/wg0.conf` at
  startup and every 5 minutes, restarting `/gluetun-entrypoint` in-place without
  dropping the network namespace.

- **Shared-Namespace Dependents**: Recreate via Compose whenever upstream
  Gluetun is recreated/updated:
  - `semaphore-boulder` (`nas-management`, Uptime Kuma ID `68`, port
    `3008:3000` at `https://ansible-boulder.klinker-cabin.computer` via
    `service:gluetun-home`, reaching `pi-studio` `192.168.1.72`).
  - `rsync-backup` (`nas-files` via `service:gluetun-home-backup`).

## Raspberry Pi Clusters & Ansible

- **Ansible Playbooks**: Stored on `unraid-nas` at
  `/mnt/user/docker/ansible-{estes,boulder}/main/` (`install-docker.yml`,
  `remove-docker.yml`, `setup-docker.yml`, `configure-reboot-scripts.yml`,
  `setup-nas.yml`). `setup-nas.yml` probes I2C `0x5a` and configures the ATX
  Power Management HAT with watchdog (`i2cset -y 1 0x5a 0x35 0x80`) and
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

- **`nas-reverse-proxy`**: `nginx-proxy-manager` (admin API port `81`, SQLite
  `/mnt/user/docker/nginx-proxy-manager/data/database.sqlite`),
  `cloudflare-ddns`, `crowdsec` (config `/mnt/user/docker/crowdsec/config`),
  `crowdsec-web-ui`, and `cs-unifi-bouncer` (syncs bans to Cabin UniFi firewall
  `https://192.168.1.181:443`, protecting WAN ingress for all
  `.klinker-cabin.computer` services including `unraid-seedbox`). On `crowdsec`
  restart, ~9s LAPI (`8080`) init causes a brief `cs-unifi-bouncer`
  restart-loop and transient Komodo unhealthy alert. Local whitelists under
  `/mnt/user/docker/crowdsec/config/`:
  - `parsers/s02-enrich/immich-whitelist.yaml` (`homelab/immich-whitelist`):
    whitelists `GET` 404s on `photos.klinker-cabin.computer` matching
    `(?i)^/api/assets/[a-f0-9-]+/thumbnail([?]|$)`.
  - `postoverflows/s01-whitelist/boulder-home-whitelist.yaml` (mounted to
    `/etc/crowdsec/postoverflows/s01-whitelist/boulder-home-whitelist.yaml`):
    whitelists Boulder WAN IP via `LookupHost('home.klinker.computer')` for
    inter-site traffic and Uptime Kuma probes.

- **`nas-ai`**: Separate from `nas-buildbox` so `antigravity-plugin` reaches
  `http://homelab-ops:5005/sse` via `ai_default`, `ANTIGRAVITY_*` secrets stay
  scoped, and `nas-buildbox` deploys do not restart `antigravity` (pushing
  `nas-ai` `compose.yaml` edits recreates it and disconnects active sessions).
  Mounts: `/mnt/user/media/Reels:/reels`,
  `/mnt/user/docker/Instagram:/instagram` (`cookies.txt`),
  `/mnt/user/docker/antigravity/android:/home/developer/.android` (ADB
  keypairs), `/mnt/user/build/antigravity/{gradle,m2}` ->
  `/home/developer/{.gradle,.m2}` (`GRADLE_USER_HOME=/home/developer/.gradle`),
  `/mnt/user/docker/gradle-cache/init.d` rw -> `/home/developer/.gradle/init.d`
  (no `:ro` for `entrypoint.sh` `chown -R`); joins external `gradle-cache`
  network. GitHub App: `GITHUB_APP_ID=5864331`,
  `GITHUB_APP_INSTALLATION_ID=184407633`, `GITHUB_APP_PRIVATE_KEY_PATH`:
  `/home/developer/.gemini/jklinker-antigravity-bot.2026-11-21.private-key.pem`.
  Retired: `llm-plays-pokemon` (service, Jenkins job, appdata).

- **`nas-buildbox`**: Cache-backed `/mnt/user/build` keeps build
  caches/workspaces off `docker.img` and outside nightly `/mnt/user/docker`
  `rsync-backup` (mounted in `filebrowser-quantum` at `/srv/build`).
  - `jenkins` (`https://jenkins.klinker.computer`):
    `/mnt/user/docker/jenkins/home` (`1000:1000`) -> `/var/jenkins_home`
    (reload `jobs/<job>/config.xml` via Komodo restart; GitHub cred ID
    `klinker41`; archived artifacts at
    `jobs/<job>/builds/<build-number>/archive`).
  - `jenkins-android-agent` (`unraid-server-android-agent`): JDK 21,
    `android-37.2`, `build-tools/37.0.0`; mounts
    `/mnt/user/build/jenkins/{gradle,work,m2}` (`1000:1000`) ->
    `/home/jenkins/{.gradle,work,.m2}` and
    `/mnt/user/docker/gradle-cache/init.d:/home/jenkins/.gradle/init.d:ro`.
  - `jenkins-docker-agent` (`unraid-server-docker-agent`): mounts host Docker
    socket for intermediate `docker build` containers.
  - `gradle-cache` (`gradle/build-cache-node:latest`):
    `/mnt/user/build/gradle-cache-node:/data`,
    `/mnt/user/docker/gradle-cache/conf:/data/conf` (no host ports), defines
    `gradle-cache` network, shares
    `/mnt/user/docker/gradle-cache/init.d/remote-cache.gradle.kts`
    (`http://gradle-cache:5071/cache/`).

- **Media & Torrent Automation**:
  - `nas-media-playback`: `jellyfin` sets
    `<ParallelImageEncodingLimit>2</ParallelImageEncodingLimit>` in
    `/mnt/user/docker/jellyfin/config/config/system.xml` (prevents OOM
    thumbnailing `/mnt/user/home/jklinker/Photo Shoots`) and mounts
    `animation-generator/movies/` into `Videos`.
  - `nas-media-pipeline-processing` (project `media-pipeline-processing`):
    `tdarr-server` (`tdarr`), `tdarr-node` (`unraid-server`, QSV/VAAPI),
    `metadata-remote`, `rename`.
  - `autobrr` (`https://autobrr.klinker-cabin.computer`, SQLite
    `/mnt/user/docker/autobrr/config/autobrr.db`): 7 IRC networks
    (`irc.seedpool.org`, `irc.rizon.net`, `irc.torrentleech.org`,
    `irc.reelflix.cc`, `irc.lst.gg`, `irc.p2p-network.net`,
    `irc.myanonamouse.net`); `mousetrap` (`unraid-seedbox`) updates MAM session
    ID via API key; Homepage polls stats via read-scoped API key. Filter
    priorities: Sonarr/Radarr trackers (ReelFliX, SeedPool, LST, TorrentLeech)
    `100`, `Qui Cross Seed`
    (`https://qui.klinker-cabin.computer/api/cross-seed/webhook/check`) `10`,
    standalone `0`.
  - Private tracker routing: Prowlarr syncs private indexers as
    `<Tracker> (Prowlarr)` -> `qBittorrent Private` (unmatched ->
    `qBittorrent`). Sonarr Delay Profile sets `torrentDelay: 0` for immediate
    Autobrr grabs.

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

- **`nas-files`**: `filebrowser-quantum` (includes `/srv/torrents` from
  `/mnt/remotes/seedbox_torrent:rslave` with `viewable: true` on-demand
  browsing), `rsync-backup-pull` (LAN SSH pull Sunday `00:30` `America/Denver`
  using `/mnt/user/docker/rsync-backup/ssh/id_ed25519` into
  `/mnt/user/appdata/rsync-backup/remotes/{seedbox/docker,seedbox/unraid,aibox/unraid}`),
  `gluetun-home-backup`, and `rsync-backup` (Sunday `01:00` `America/Denver`,
  `CRON_SCHEDULE=0 1 * * 0` to `192.168.1.72:/mnt/external_hdd/backup/` with
  non-empty source guards before `--delete` for `server`, `seedbox`, and
  `aibox` using `-rtvO` for `aibox`). `syncthing` was retired; `radarr`,
  `sonarr`, `lidarr`, and `rename` (`USE_POLLING=yes`) mount
  `/mnt/remotes/seedbox_torrent/completed` with `:rslave`.

### `unraid-seedbox` (`192.168.1.46`, 30.8 GiB RAM, 0 swap)

- **NFS Export**: Privately exports `/mnt/nvme-pool/torrent` to `192.168.1.95`
  (`all_squash,anonuid=1000,anongid=1000`), mounted on `unraid-nas` via
  Unassigned Devices at `/mnt/remotes/seedbox_torrent` (`remote_share_wait=30`).
- **`seedbox-torrent`**: `qbittorrent` (`binhex/arch-qbittorrentvpn`, WebUI
  `8081`, `https://qbittorrent.klinker-cabin.computer`,
  `/mnt/user/docker/qbittorrent/config/wireguard/wg0.conf`, `VPN_PROV=pia`,
  `VPN_CLIENT=wireguard`, `STRICT_PORT_FORWARD=yes`,
  `netherlands.pvt.site:1337`), `qbittorrent-private`
  (`lscr.io/linuxserver/qbittorrent`, `http://192.168.1.46:8086`,
  `/mnt/user/docker/qbittorrent-private/config/qBittorrent/qBittorrent.conf`
  with `Session\DiskIOType=Posix`, `FilePoolSize=5000`,
  `AsyncIOThreadsCount=50`, cutting page tables 19.27 GiB -> 1.3 MiB and
  leaving ~25 GiB for OS page cache), `qui`
  (`https://qui.klinker-cabin.computer`, healthcheck `localhost:7476`), and
  `mousetrap` (healthcheck `127.0.0.1:39842`). Retired: `upload-assistant`,
  `seedbox-files` (`filebrowser-quantum`, `syncthing`, `gluetun-home-backup`,
  `rsync-backup`).

### `unraid-aibox` (`192.168.1.57`, Komodo ID `22`)

- **Hardware, Memory & Power**: Always-on (not scheduled wake); 32 GB RAM
  (~31.1 GiB usable, 0 swap), RTX 2000 Ada GPU. Baseline RAM (~25 GiB:
  `strata` ~20.7 GiB, Unraid OS/tmpfs ~3 GiB, ZFS ARC ~1 GiB at `c_min`)
  leaves ~5.5 GiB headroom. Host Unraid Nvidia Driver plugin required by
  `strata`, `immich_machine_learning`, and `/boot/config/go`
  (`nvidia-smi -pm 1`, 50 W cap `nvidia-smi -pl 50`, down from 70 W). WoL MACs
  from `unraid-nas`: `1a:4b:24:c7:26:c5`, `bc:fc:e7:3b:d2:f0` (re-arm
  `eth0`/`eth1` after boot).

- **Stacks & Monitoring**: 3 core stacks (`aibox-dashboard`, `aibox-photos`,
  `aibox-ai`) plus `aibox-watchtower` on 50 GB
  `/mnt/user/system/docker/docker.img`.
  Komodo alerts enabled (`mem_warning = 90.0`, default `mem_critical = 95.0`
  given ~80% baseline RAM). Monitored in Homepage (notifications,
  `m2-pool`/`u2-pool` storage, Glances), `trmnl-dashboard` (notifications), and
  Uptime Kuma (`AIBox`, `AIbox Notifications`, `Strata`).
  Retired: `aibox-gaming` (`wolf`, `wolf-den`, `nvidia-driver-vol`), `ollama`,
  `aibox-files` (`filebrowser-quantum`, `gluetun-home-backup`, `rsync-backup`),
  and their NPM hosts.

- **`aibox-ai`**: `ghcr.io/niko1221/strata:latest-cuda13` (sole local LLM
  backend) running Qwen4-35B-A3B (`FAMILY=qwen4-35b-a3b`, `MODEL=UD-IQ4_XS`,
  `VISION=off`, `CONTEXT=131072`, `KV=int8`, `API_KEY=${STRATA_API_KEY}`,
  `stop_grace_period: 120s`); weights/packs persist in
  `/mnt/user/ai/strata/{models,packs}/`.

- **`aibox-photos`**: `immich-machine-learning:release-cuda`
  (`http://192.168.1.57:3003`, primary ML backend for `unraid-nas` Immich,
  cache volume `photos_model-cache`). Batches load 5 ONNX/TensorRT models at
  once (~4.2-4.3 GiB), pushing host RAM to 92-96% (OOM risk); cached models
  auto-unload after 300s idle (~231 MiB).

- **`aibox-boot-backup`**: Backed up weekly by `nas-files` (`rsync-backup-pull`
  -> `rsync-backup` to `192.168.1.72:/mnt/external_hdd/backup/aibox/` with
  `-rtvO`).

### `pi-studio` (`192.168.1.72`, Boulder)

- **Host & Komodo**: 13.8 GiB SD rootfs + `/mnt/external_hdd`; no WireGuard
  route to Estes LAN. Uses Komodo inbound WebSocket (`address: ""`):
  `komodo-periphery` connects outbound to `komodo-core` on `unraid-nas` (port
  `9120`, `KOMODO_RESOURCE_POLL_INTERVAL: 1-hr`) at
  `wss://komodo.klinker-cabin.computer/ws/periphery?server=pi-studio`.

- **`pi-studio-dashboard`**: `glances` and `uptime-kuma`
  (`https://uptime.klinker.computer`, `/home/jklinker/uptime/kuma.db`).
  `Estes Battery` monitor (ID `80`, `Server` group, `all` status page) polls
  `https://home-api.klinker-cabin.computer/api/solar` every 120s (48s timeout,
  2 retries, `HTTP(s) - Json Query`), alerting Slack below 50%.

- **`pi-studio-reverse-proxy`**: `nginx-proxy-manager` (`openresty`),
  `cloudflare-ddns`, `crowdsec`, `cs-unifi-bouncer`, `crowdsec-web-ui`.

- **`pi-studio-files`**: `rsync-backup` (Sunday `02:00` `America/Denver`,
  `CRON_SCHEDULE=0 2 * * 0`) and `filebrowser-quantum`
  (`https://files.klinker.computer`,
  `/home/jklinker/filebrowser-quantum/data/config.yaml`), exposing `/srv/home`
  and `/srv/backup` (`/mnt/external_hdd`) with
  `rules: [{ folderPath: "/", viewable: true }]` for on-demand browsing
  (`GetFsInfoViewableOnly`), avoiding SQLite indexing
  (`/home/filebrowser/tmp/sql/index_all.db`) and waking spun-down HDDs.

- Consolidated containers across unraid-nas, unraid-seedbox, and unraid-aibox:
retired syncthing on nas/seedbox, retired filebrowser-quantum (seedbox-files,
aibox-files) and gluetun-home-backup/rsync-backup on seedbox and aibox, and
removed their Nginx Proxy Manager routes, Uptime Kuma monitors, and old host
directories.
- Exported /mnt/nvme-pool/torrent from unraid-seedbox (192.168.1.46) via private
NFS to unraid-nas (192.168.1.95), mounted via Unassigned Devices at
/mnt/remotes/seedbox_torrent (nfs4, UID/GID 1000:1000, automount=yes) for *arr
pickup and nas filebrowser-quantum visibility.
- Consolidated weekly backups onto unraid-nas (nas-files stack):
rsync-backup-pull pulls seedbox and aibox backups over passwordless SSH into
local staging (/mnt/docker-pool/appdata/rsync-backup/remotes) and writes UTC
.last_pull markers (/backups/seedbox/.last_pull, /backups/aibox/.last_pull) on
rsync exit code 0 or 24.
- The alpine:latest rsync-backup container on unraid-nas stores environment
variables in /etc/backup.env and the pi-studio SSH password in /run/ssh_pass
(used via sshpass -f /run/ssh_pass) rather than /etc/environment and SSH_PASS.
