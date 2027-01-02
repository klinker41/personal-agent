---
topic: homelab-stacks
category: projects
tags: [komodo, gitops, docker, stacks, homelab]
updated_at: 2027-01-02T07:01:02.146352+00:00
compacted_at: 2026-12-28T07:32:55.612024+00:00
compacted_bullets: 65
compacted_chars: 21836
confidence: 1.0
---

# Homelab-Stacks

## GitOps & Komodo Architecture

- **Repo & Sync**: `/workspace/homelab-stacks` (`klinker41/homelab-stacks`),
  34 Komodo v2 stacks across 6 envs (`unraid-nas`, `unraid-seedbox`,
  `unraid-aibox`, `pi-studio`, `pi-lab`, `pi-swarm`). `<prefix>-<subpath>` maps
  to `stacks/<host>/<subpath>/compose.yaml` (`${VAR_NAME}`).
`syncs/homelab.toml`
  (`homelab-sync`, `match_tags = ["gitops"]`) declares servers, thresholds, and
  `Variable` bindings (`VAR_NAME=[[KOMODO_SECRET_NAME]]`); commit UI/API edits
  on `gitops`-tagged resources or sync reverts them.
- **Deploy**: Pushes to `main` trigger `gitops-deploy`
  (`https://komodo.klinker-cabin.computer/listener/github/procedure/gitops-deploy`):
  Stage 1 `RunSync` (`homelab-sync`), Stage 2 `BatchDeployStackIfChanged`
  (`nas-*`, `seedbox-*`, `aibox-*`, `pi-studio-*`). Self-locks while running
  (webhook edits fail Stage 1); run `km execute -y run-sync homelab-sync` on
  `komodo-core`.
- **Core & Periphery**: `unraid-nas` runs `komodo-core` (`9120`, alias `core`,
  UI `https://komodo.klinker-cabin.computer`, mounts `/config/keys`, `/backups`,
  `/syncs`), `komodo-mongo`, and `komodo-periphery` (15s poll;
  `stacks/unraid-nas/komodo/compose.yaml`, host
  `/mnt/user/docker/komodo/compose.yaml`). `/mnt/user/docker/komodo/.env`
  (`0600`) holds `KOMODO_DB_PASSWORD`, `KOMODO_WEBHOOK_SECRET`,
  `KOMODO_JWT_SECRET`. Periphery clones to
  `/mnt/user/docker/komodo/periphery/stacks/<stack>/stacks/unraid-nas/<subpath>`.
  Git auth mounts `/root/.ssh` and `/root/.gitconfig` from
  `/mnt/user/docker/komodo/{ssh,gitconfig}` (Unraid) or
  `/home/jklinker/komodo/{ssh,gitconfig}` (`pi-studio`). Remote agents may
  briefly show `Server <id> is not connected` after outages or `nas` reboots.
- **Updates**: `Global Auto Update` (03:00 MT / 10:00 UTC; prune 00:00 UTC /
  17:00 MT) recreates stacks with `poll_for_updates` and `auto_update` (e.g.,
  `pi-studio-files`), skipping `komodo-core`/`komodo-periphery` (`komodo.skip`,
  `PROTECTED_CONTAINERS`) and Swarm `komodo_periphery`.
  `{nas,seedbox,aibox,pi-studio}-watchtower` (`nickfedor/watchtower:latest`,
  `0 0 4 * * *`, `WATCHTOWER_CLEANUP=true`) update only those two containers.
- **Alerting**: `slack-homelab` (UI-only; omits `gitops`/`[[alerter]]` in
  `syncs/homelab.toml`) sends problem-only Slack alerts (`cpu_warning: 90%`,
  `cpu_critical: 99%` on `unraid-nas`, `unraid-seedbox`, `pi-studio`;
  `unraid-nas` sets `send_cpu_alerts = false`), suppressing
`Global Auto Update`,
  `ScheduleRun` (`Backup Core Database`, `Rotate Server Keys`), and
  `homelab-sync` updates.
- **Tests (`tests/test_stacks.py`)**: Checks `syncs/homelab.toml`; Watchtower
  scope; no memory limits (`deploy`, `memory`, `mem_limit`, `memswap_limit`) on
  `antigravity` (planned 96 GiB RAM) and `jellyfin`; `antigravity` `.android`
  and Books mounts; `nas-ai` `media-generator` `BASE_URL`; `TIER_MODEL_*`
  (spaces allowed; `TIER_MODEL_PRO` matches
  `gemini-pro-orchestrator(?:-[a-z0-9-]+)?`, asserts `TIER_MODEL_FLASH_LITE`);
  `*arr`/`rename` `/mnt/remotes:/remotes:rslave` (bans
  `/mnt/remotes/seedbox_torrent/completed`); `nas-photos` CPU ML fallback (bans
  deprecated `IMMICH_MACHINE_LEARNING_URL=`); `speedtest-tracker` servers.

## Reverse Proxy, Security & Networking

- **NPM Default-Deny**: `unraid-nas` and `pi-studio` default-deny via
  `/data/nginx/custom/server_proxy.conf`, including
  `/data/nginx/custom/admin_allowlist.conf` (`127.0.0.1/32`, `192.168.1.0/24`,
  `192.168.2.0/24`, `172.16.0.0/12`, Boulder/Estes DDNS IPs), turning `403` into
  silent `444` (`error_page 403 = @deny_drop;`, `allow all; auth_basic off;
  return 444;`). `unraid-nas` keeps `proxy_redirect http:// https://;`.
  `allow all`: `dashboard`, `jellyfin`, `jellyseerr/request`, `photos`,
  `podcast.klinker.media` (`unraid-nas`); `/listener/github/` on `komodo`;
  `uptime.klinker.computer` (`pi-studio`). Basic auth guards
  `home-api.klinker-cabin.computer`, `monitoring-studio.klinker-cabin.computer`,
  `audiobook-metadata.klinker-cabin.computer`.
- **Proxy Sidecars & CrowdSec**: Both `reverse-proxy/compose.yaml` run
  `nginx-proxy-manager`, `cloudflare-ddns`, `crowdsec`
  (`DISABLE_ONLINE_API=false`), `crowdsec-web-ui`, `cs-unifi-bouncer`, and
  `alpine:latest` `npm-allowlist-updater`. On `unraid-nas`, `cs-unifi-bouncer`
  syncs bans to UCK G2 Plus (`https://192.168.1.181:443`,
  `cs-unifi-bouncer-ipv4-0`), guarding `.klinker-cabin.computer` WAN ingress
  incl. `unraid-seedbox`. ~9s LAPI (`8080`) init causes brief bouncer
  loop/alert on restart. Local `unraid-nas` whitelists
  (`/mnt/user/docker/crowdsec/config/`):
  - `parsers/s02-enrich/immich-whitelist.yaml` (`homelab/immich-whitelist`):
    `GET` 404s on `photos.klinker-cabin.computer` matching
    `(?i)^/api/assets/[a-f0-9-]+/thumbnail([?]|$)`.
  - `postoverflows/s01-whitelist/boulder-home-whitelist.yaml`: Boulder WAN IP
    via `LookupHost('home.klinker.computer')` (inter-site & Uptime Kuma).
- **Internalized Traffic**: No host ports/NPM hosts for `flaresolverr`
  (`http://flaresolverr:8191/`), `homelab-ops`, `mousetrap`,
  `monitoring-seedbox`, `monitoring-aibox`, `metube`, `prototype`.
  Homepage/TRMNL poll Glances over LAN (`192.168.1.46:61208`,
  `192.168.1.57:61208`) and `home-api` via `http://home-api-server:5002/api/`.
- **Site-to-Site WireGuard**: Boulder (`klinker.computer` UDP `51820`,
  `cloudflare-ddns`) uses `gluetun-home` and `gluetun-home-backup` on
  `unraid-nas`. Both mount `/tmp/wg0.conf:ro` with an inline `/bin/sh`
  entrypoint resolving `klinker.computer` to raw IPv4 in
  `/gluetun/wireguard/wg0.conf` at startup and every 5m, restarting
  `/gluetun-entrypoint` in-place (preserving netns). Recreate dependents via
  Compose on Gluetun updates:
  - `semaphore-boulder` (`nas-management`, Kuma ID `68`, `3008:3000`,
    `https://ansible-boulder.klinker-cabin.computer`, `service:gluetun-home`,
    `/mnt/user/home/jklinker/VPN/home-wireguard.conf`, reaches `pi-studio`
    `192.168.1.72`).
  - `rsync-backup` (`nas-files`, `service:gluetun-home-backup`,
    `/mnt/user/home/jklinker/VPN/home-backup-wireguard.conf`).

## Raspberry Pi Clusters & Ansible

- **Ansible** (`/mnt/user/docker/ansible-{estes,boulder}/main/` on
  `unraid-nas`):
  - `ansible-boulder`: `pi-studio` only (`inventory-2.yml`, cron `0 7 * * 0`
    `update-nodes.yml`, `ping.yml`, `setup-storage-2.yml`).
  - `ansible-estes`: `install-docker.yml`, `remove-docker.yml`,
    `setup-docker.yml`, `configure-reboot-scripts.yml`, `setup-nas.yml` (I2C
    `0x5a` ATX HAT watchdog `0x35 0x80`, auto power restore `0x34 0x03`).
    `update-swarm.yml` (`pi-swarm-managers[0]`) and `update-nodes.yml`
    (`pi-lab`, `pi-lab-nas`) run post-reboot `update-periphery` (wait for
    Swarm, update `komodo_periphery` to `ghcr.io/moghtech/komodo-periphery:2`,
    `docker image prune -f`).
- **Swarm Periphery**: `pi-swarm` (`pi-rack-1`,
  `PERIPHERY_CONNECT_AS=pi-swarm-node`) and `pi-lab` (`pi-lab-nas`,
  `PERIPHERY_CONNECT_AS=pi-lab-node`) run `komodo_periphery` on
  `node.role == manager` (keys at `/etc/komodo/keys`).
- **Pi Swarm (19 nodes)**: Manager `pi-rack-1` (`192.168.1.78`); storage
  `pi-rack-5` (`primary-storage=true, storage=true`), `pi-rack-6..8`
  (`storage=true`); compute `pi-rack-2..4`, `pi-rack-9..10`, `pi-rack-cm-1..3`,
  6 `super6c-1-*`.
- **Pi Lab**: `pi-lab-control-1` (`192.168.1.92`) reaches LAN via `br0`
  (`eth0`, `eth1`) on `pi-lab-nas` (`192.168.1.113`).
  `/etc/systemd/system/br0-forward-allow.service` (`PartOf=docker.service`,
  `WantedBy=multi-user.target docker.service`) adds `iptables -I FORWARD ACCEPT`
  for `-i/-o br0` to bypass Docker `FORWARD DROP`.

## Hosts & Stacks

### `unraid-nas` / `unraid-server` (`192.168.1.95`)

- **`nas-reverse-proxy`**: NPM API `81`, SQLite
  `/mnt/user/docker/nginx-proxy-manager/data/database.sqlite`, CrowdSec
  `/mnt/user/docker/crowdsec/config`.
- **`nas-ai`** (`stacks/unraid-nas/ai/compose.yaml`): Split from `nas-buildbox`
  so `antigravity-plugin` reaches `http://homelab-ops:5005/sse` via
  `ai_default`, `ANTIGRAVITY_*` secrets stay scoped, and `nas-buildbox` deploys
  skip restarting `antigravity` (pushing `nas-ai` drops active sessions).
  - Mounts & Net: `/mnt/user/media/Reels:/reels`,
    `/mnt/user/docker/Instagram:/instagram` (`cookies.txt`),
    `/mnt/user/docker/antigravity/android:/home/developer/.android`,
    `/mnt/user/build/antigravity/{gradle,m2}` -> `/home/developer/{.gradle,.m2}`
    (`GRADLE_USER_HOME=/home/developer/.gradle`),
    `/mnt/user/docker/gradle-cache/init.d` rw ->
    `/home/developer/.gradle/init.d` (for `entrypoint.sh` `chown -R`),
    `/mnt/ssd-pool/media/Books:/media/Books-cache:ro` (hourly `book-watcher`),
    `/mnt/user/media/Books:/media/Books:ro` (fallback for `/kb-ingest`);
    external `gradle-cache` net.
  - Auth & Models: `GITHUB_APP_ID=5864331`,
    `GITHUB_APP_INSTALLATION_ID=184407633`, `GITHUB_APP_PRIVATE_KEY_PATH`:
    `/home/developer/.gemini/jklinker-antigravity-bot.2026-11-21.private-key.pem`.
    Overrides: `TIER_MODEL_PRO=gemini-pro-orchestrator-neon` (default
    `gemini-4-neon-high`), `TIER_MODEL_FLASH=gemini-helium-medium`,
    `TIER_MODEL_FLASH_LITE=custom-openai-Qwen4-35B-A3B-xhigh` (`aaff74f`).
    `media-generator` `BASE_URL=https://podcast.klinker.media`.
- **`nas-buildbox`**: Cache-backed `/mnt/user/build` stays off `docker.img` and
  nightly `/mnt/user/docker` `rsync-backup` (`filebrowser-quantum` at
  `/srv/build`).
  - `jenkins` (`https://jenkins.klinker.computer`):
    `/mnt/user/docker/jenkins/home` (`1000:1000`) -> `/var/jenkins_home` (reload
    `jobs/<job>/config.xml` via Komodo restart; GitHub cred `klinker41`;
    artifacts `jobs/<job>/builds/<build-number>/archive`). Job `basalt`
    (`jobs/basalt/config.xml`, `0644`) builds `jesdga95/basalt.git` (`main`,
    `BASALT_MODELS=qwen4exp;museglimmer;mistral5`), pushes `:latest`,
    `:<version>`, `:<version>-<sha>` to Docker Hub, prunes dangling images &
    cache > `25GB`, and deploys via `komodo` cred
    (`KOMODO_KEY`/`KOMODO_SECRET`, `DeployStack` `aibox-ai`, `[basalt]`).
  - `jenkins-android-agent` (`unraid-server-android-agent`): JDK 21,
    `android-37.2`, `build-tools/37.0.0`;
    `/mnt/user/build/jenkins/{gradle,work,m2}` (`1000:1000`) ->
    `/home/jenkins/{.gradle,work,.m2}`;
    `/mnt/user/docker/gradle-cache/init.d:/home/jenkins/.gradle/init.d:ro`.
  - `jenkins-docker-agent` (`unraid-server-docker-agent`): host Docker socket.
  - `gradle-cache` (`gradle/build-cache-node:latest`): no host ports;
    `/mnt/user/build/gradle-cache-node:/data`,
    `/mnt/user/docker/gradle-cache/conf:/data/conf`; defines `gradle-cache`
    net; shares `/mnt/user/docker/gradle-cache/init.d/remote-cache.gradle.kts`
    (`http://gradle-cache:5071/cache/`).
- **`nas-files`** (`stacks/unraid-nas/files/compose.yaml`):
  - `filebrowser-quantum`: mounts `/mnt/remotes/seedbox_torrent:rslave` at
    `/srv/torrents` (`viewable: true`, on-demand browsing). Hardened with
    `/mnt/user/docker` `:ro`; `/boot`, `/srv/downloads`, `/srv/unraid` removed.
  - `rsync-backup-pull`: Sun `00:30` `America/Denver` LAN SSH pull (key
    `/mnt/user/docker/rsync-backup/ssh/id_ed25519`) into
    `/mnt/docker-pool/appdata/rsync-backup/remotes/` (also
`/mnt/user/appdata/`):
    - `seedbox/{docker,unraid}`; writes UTC `.last_pull` gated on
      `SEEDBOX_OK=1`.
    - `aibox` (`root@192.168.1.57`): `docker` (`/mnt/user/docker/`, ~4.9 MB),
      `basalt` (`/mnt/u2-pool/ai/basalt/data/`, ~248 KB; excludes
      `conversation-cache*`, `.cache/`, `.nv/`, omits `models`), and `unraid`
      (`/boot/`). Writes UTC `/backups/aibox/.last_pull` gated on `AIBOX_OK=1`
      (exit `0` or `24`).
  - `rsync-backup` (`alpine:latest`, via `gluetun-home-backup`): Sun `01:00`
    `America/Denver` (`CRON_SCHEDULE=0 1 * * 0`) to
    `192.168.1.72:/mnt/external_hdd/backup/`. Env in `/etc/backup.env`;
    `pi-studio` password in `/run/ssh_pass` (`sshpass -f /run/ssh_pass`).
    Non-empty guards before `--delete` for `server`, `seedbox`, and `aibox`
    (`push_target "aibox"` checks `/rsync_src/aibox/{docker,basalt,unraid}`,
    `-rtvO`).
- **Media, Torrent, Photos & Misc**:
  - `*arr` & `rename` (`4eac8e5`): `radarr`, `sonarr`, `lidarr`
    (`media-pipeline-acquisition-torrent/compose.yaml`) and `rename`
    (`media-pipeline-processing/compose.yaml`, `USE_POLLING=yes`) bind-mount
    `/mnt/remotes:/remotes:rslave`. Remote Path Mappings map `/data/completed/`
    to `/remotes/seedbox_torrent/completed/` (Sonarr 2, Radarr 2, Lidarr 1);
    6 `rename` inotify configs/scripts target `/remotes`.
  - Sonarr (`v5.0.0.3190`) Custom Format `AMZN` (`id: 11`,
    `includeCustomFormatWhenRenaming: false`): regex `\b(amzn|amazon)\b` with
    optional OR'd Source specs `Web` (3) or `WebRip` (4). UHD profiles (`UHD` id
    `5`, `UHD - 1080p/2160p` id `7`, `UHD HDR` id `8`) score `AMZN` `+5` with
    `cutoffFormatScore: 30` (`Good Release Group` +10, `Ultra-HD HDR` +10,
    `Ultra-HD DV & HDR` +5, `AMZN` +5) to upgrade HMAX without overriding HDR,
    DV, or group scores; non-UHD profiles stay `AMZN: 0`.
  - `nas-media-playback`: `jellyfin` sets
    `<ParallelImageEncodingLimit>2</ParallelImageEncodingLimit>` in
    `/mnt/user/docker/jellyfin/config/config/system.xml` (prevents OOM on
    `/mnt/user/home/jklinker/Photo Shoots`) and mounts
    `animation-generator/movies/` into `Videos`. Pokémon Horizons featurettes
    live at `/mnt/user/media/TV/Pokemon/Horizons (JPN)/Featurettes/` (`1000:100`
    `jklinker:users`, mode `664`).
  - `nas-media-pipeline-processing`: `tdarr-server` (`tdarr`), `tdarr-node`
    (`unraid-server`, QSV/VAAPI, video GID `18` for `/dev/dri`),
    `metadata-remote`, `rename`.
  - `autobrr` (`https://autobrr.klinker-cabin.computer`,
    `/mnt/user/docker/autobrr/config/autobrr.db`): 7 IRC networks
    (`irc.seedpool.org`, `irc.rizon.net`, `irc.torrentleech.org`,
    `irc.reelflix.cc`, `irc.lst.gg`, `irc.p2p-network.net`,
    `irc.myanonamouse.net`); `mousetrap` updates MAM session ID via API key;
    Homepage polls stats via read-scoped API key. Priorities: Sonarr/Radarr
    trackers (ReelFliX, SeedPool, LST, TorrentLeech) `100`, `Qui Cross Seed`
    (`https://qui.klinker-cabin.computer/api/cross-seed/webhook/check`) `10`,
    standalone `0`. Prowlarr syncs private indexers as `<Tracker> (Prowlarr)`
    -> `qBittorrent Private` (unmatched -> `qBittorrent`); Sonarr Delay Profile
    sets `torrentDelay: 0`.
  - `nas-photos` (`stacks/unraid-nas/photos/compose.yaml`): sets
    `IMMICH_TRUSTED_PROXIES` and
    `IMMICH_CONFIG_MACHINE_LEARNING_URLS=http://192.168.1.57:3003,http://immich-machine-learning:3003`
    (AIbox GPU primary, local CPU fallback).
  - `speedtest-tracker` (`stacks/unraid-nas/dashboard/compose.yaml`,
    `8084:8084`): sets `SPEEDTEST_SERVERS=73328,52125,24079` (Fort Collins
    Connexion, Loveland Pulse, ALLO - Denver), no `SPEEDTEST_BLOCKED_SERVERS`.
    On `unraid-nas` (Core Ultra 7 265K, Aquantia AQC113 `eth1` `10000Mb/s` Full
    on PCIe 4.0 x1, BBR), Trailblazer `28600` averaged 3.41/4.01 Gbps (120/123
    runs) vs Connexion `73328` at 7.98/9.04 Gbps (1.92 ms ping).
- **`nas-dashboard`**:
  - `inverter-dashboard` (`jklinker/inverter-dashboard:latest`, `/dev/ttyUSB0`,
    `/mnt/user/docker/inverter-dashboard/inverter.db`, Homepage **Solar
    Generation** card at `https://inverter.klinker-cabin.computer`, Jenkins
    `inverter-dashboard` `H/15 * * * *` `SCMTrigger` -> Komodo `DeployStack`).
  - `home-api-server`, `trmnl-dashboard`, `homepage` (`gethomepage/homepage`,
    `/mnt/user/docker/homepage/config/widgets.yaml`; `unRAID Server` and
    `Media Storage` use local resources; `unRAID Seedbox`, `Pi Studio`,
    `Seedbox Storage`, `Backup Storage`, and `unraid-aibox` poll Glances).

### `unraid-seedbox` (`192.168.1.46`, 30.8 GiB RAM, 0 swap)

- **NFS export**: `/mnt/nvme-pool/torrent` to `unraid-nas` (`192.168.1.95`,
  `all_squash,anonuid=1000,anongid=1000`), mounted via Unassigned Devices at
  `/mnt/remotes/seedbox_torrent` (`nfs4`, `automount=yes`,
  `remote_share_wait=30`).
- **`seedbox-torrent`** (`stacks/unraid-seedbox/torrent/compose.yaml`): both
  qBittorrent instances use file-based `BT_backup`, run as `1000:1000`, mount
  `/mnt/user/torrent` -> `/data`, and map `autobrr` category to
  `/data/completed`.
  - `qbittorrent` (`binhex/arch-qbittorrentvpn`, v5.3.1, libtorrent 2.1.2,
    `.fastresume` `file-version: 2`, WebUI `8081`,
    `https://qbittorrent.klinker-cabin.computer`, PIA WireGuard `wg0.conf`,
    `STRICT_PORT_FORWARD=yes`, `netherlands.pvt.site:1337`).
  - `qbittorrent-private` (`lscr.io/linuxserver/qbittorrent`, v5.2.4, libtorrent
    2.0.15, `.fastresume` `file-version: 1`, `http://192.168.1.46:8086`,
    `up_rate_limit: 0`—can use ~2.6–3.0 Gbps shared WAN UL during speedtests).
    `qBittorrent.conf`: `Session\DiskIOType=Posix`, `FilePoolSize=5000`,
    `AsyncIOThreadsCount=50` (page tables 19.27 GiB -> 1.3 MiB, ~25 GiB OS page
    cache).
  - `qui` (`https://qui.klinker-cabin.computer`, healthcheck `localhost:7476`):
    skips in-progress downloads—autobrr webhook returns `202 Accepted` for retry
    after completion, and completion auto-search waits until
    downloading/checking/moving finishes.
  - `mousetrap` (healthcheck `127.0.0.1:39842`).

### `unraid-aibox` (`192.168.1.57`, Komodo ID `22`)

- **Hardware, memory & power** (upgraded 2026-12-22): always-on 2U mATX
  chassis, ASUS PRIME B760M-A AX (BIOS 1805), i5-14500, 96 GB DDR5 (2x48 GB @
  5600 MT/s), dual-slot NVIDIA RTX PRO 4000 Blackwell SFF (`10de:2c33`, 24467
  MiB / 24 GiB, 70 W, driver `620.70.06` Open Kernel Modules, CUDA 13.5),
  Broadcom PEX880xx U.2 switch, Aquantia 10GbE NIC.
  - Nvidia Driver plugin (`driver_version=latest_nos` in
    `/boot/config/plugins/nvidia-driver/settings.cfg`); `/boot/config/go` sets
    `nvidia-smi -pm 1` and `-pl 70`.
  - ZFS ARC capped at 256 MiB (`options zfs zfs_arc_max=268435456` in
    `/boot/config/modprobe.d/zfs.conf`, down from 6.4 GiB; backs only 2.7 GB
    `/boot` mirror).
  - WoL MACs from `unraid-nas`: `1a:4b:24:c7:26:c5`, `bc:fc:e7:3b:d2:f0`
    (re-arm `eth0`/`eth1` after boot).
- **Stacks & monitoring**: `aibox-dashboard`, `aibox-photos`, `aibox-ai`,
  `aibox-watchtower` on 50 GB `/mnt/user/system/docker/docker.img`; Komodo
  periphery in `/mnt/user/docker/komodo/{keys,periphery}` (`mem_warning = 90.0`,
  default `mem_critical = 95.0`). Monitored in Homepage (notifications,
  `m2-pool`/`u2-pool`, Glances), `trmnl-dashboard`, and Uptime Kuma (`AIBox`,
  `AIbox Notifications`, `Strata`).
- **`aibox-ai`** (migrated Strata -> Basalt `2026-12-22`, `c829e79`; removed
  236 GB `/mnt/u2-pool/ai/strata` and `ghcr.io/niko1221/strata:latest-cuda13`):
  - `jklinker/basalt:latest` (`v0.11.0-238c36651b`, port `8081:8080`), mounts
    `/mnt/u2-pool/ai/basalt/data` (`1000:1000`) and
    `/mnt/u2-pool/ai/basalt/models`; reuses `[[AIBOX_AI_STRATA_API_KEY]]` as
    `BASALT_API_KEY`. After Jenkins pushes a new `:latest`, pull and recreate
    `basalt` in Komodo (not a plain restart) so `/v1/models` updates.
  - Tuning (`ctx=262144`, `kv=int8`, `vision=off`, `max-running=2`,
    `vram-reserve-mib=1024` for Immich ML headroom). `basalt_config.json`
    (rollback: `basalt_config.pre-tuning.bak.json`) sets
    `conversation-cache-mib: 12288`, `conversation-cache-min-tokens: 4096`,
    `conversation-cache-eviction: "value"`, `conversation-cache-slots: 8`,
    `conversation-cache-disk-mib: 32768`, and
    `conversation-cache-dir: "/data/conversation-cache"`.
  - v2 multi-model router hosting `Qwen4-35B-A3B` (`models[0]`, preloaded),
    `Qwen3.8-Flash-Next` NVIDIA-NVFP4, `Muse Glimmer 1.5 30B` NVFP4, and
    `Mistral 5 Nano Preview` MXFP4 with isolated per-model conversation cache
    dirs under `/mnt/u2-pool/ai/basalt/data/`.
- **`aibox-photos`**: `immich-machine-learning:release-cuda`
  (`http://192.168.1.57:3003`, primary ML backend for `unraid-nas` Immich,
  volume `photos_model-cache`). Loads 5 ONNX/TensorRT models (~4.2–4.3 GiB);
  auto-unloads after 300s idle (~231 MiB).

### `pi-studio` (`192.168.1.72`, Boulder)

- **Host & Komodo**: 13.8 GiB SD rootfs + `/mnt/external_hdd`; no WireGuard
  route to Estes LAN. `komodo-periphery` uses inbound WebSocket (`address: ""`,
  `KOMODO_RESOURCE_POLL_INTERVAL: 1-hr`) to
  `wss://komodo.klinker-cabin.computer/ws/periphery?server=pi-studio`.
- **`pi-studio-reverse-proxy`** (11 containers): `nginx-proxy-manager`
  (`openresty`), `cloudflare-ddns`, `crowdsec`, `cs-unifi-bouncer`,
  `crowdsec-web-ui`, `glances`, `komodo-periphery`, `watchtower`, `uptime-kuma`
  (`https://uptime.klinker.computer`, `/home/jklinker/uptime/kuma.db`; `Estes
  Battery` monitor ID `80`, `Server` group, `all` page, polls
  `https://home-api.klinker-cabin.computer/api/solar` every 120s, 48s timeout, 2
  retries, `HTTP(s) - Json Query`, Slack <50%), `rsync-backup` (Sun `02:00`
  `America/Denver`, `CRON_SCHEDULE=0 2 * * 0`), and `filebrowser-quantum`
  (`https://files.klinker.computer`,
  `/home/jklinker/filebrowser-quantum/data/config.yaml`, `/srv/home` and
  `/srv/backup` -> `/mnt/external_hdd`, `rules: [{ folderPath: "/", viewable:
  true }]` for on-demand browsing via `GetFsInfoViewableOnly` to avoid SQLite
  indexing and waking spun-down HDDs).

## Retired Services

- Removed: `gluetun` `seedbox`/`aibox` tunnels; `llm-plays-pokemon` (service,
  Jenkins job, appdata); `syncthing`; `upload-assistant`; `seedbox-files` and
  `aibox-files` (`filebrowser-quantum`, `gluetun-home-backup`, `rsync-backup`);
  `aibox-gaming` (`wolf`, `wolf-den`, `nvidia-driver-vol`); `ollama`; `metube`
  and `prototype` NPM route; Unraid `downloads` share
  (`/mnt/ssd-pool/downloads`, `/boot/config/shares/downloads.cfg`). Associated
  NPM routes, Uptime Kuma monitors, and host dirs removed for retired `*-files`
  and `aibox-gaming`.

- `unraid-nas` (LAN `192.168.1.95`) proxies `ai.klinker-cabin.computer` (Local
Models, `:8081`, NPM `proxy-host-83`) and `unraid-aibox.klinker-cabin.computer`
(`:443`) to `unraid-aibox` (LAN `192.168.1.57`).

- Added Docker memory limits to four `unraid-nas` compose files and validated
them via `test_stacks.py` and Komodo's `docker compose config` to prevent
container OOM spikes from wedging the host.

- On `unraid-nas`, only `antigravity` (`stacks/unraid-nas/ai/compose.yaml`) and
`jenkins-android-agent` (`stacks/unraid-nas/buildbox/compose.yaml`) carry Docker
memory limits (`24g` each, <= 48 GiB combined); memory limits were intentionally
removed from `media-generator`, `jenkins`, `jenkins-docker-agent`, `tdarr-node`,
and `immich-machine-learning`.
- `tests/test_stacks.py` enforces this policy via
`test_nas_memory_limits_only_on_antigravity_and_jenkins_android_agent`,
asserting `24g` on those two services and no memory-limit keys on any other
`unraid-nas` service.

- The `nas-dashboard` stack on `unraid-nas` hosts `homepage`,
`inverter-dashboard`, `trmnl-dashboard`, and `matter-radon` (added in commit
`ce3c433` referencing `jklinker/matter-radon:latest`).

- `matter-radon` is configured in the `nas-dashboard` stack on `unraid-nas`,
bound to `br0` (`192.168.1.95` + IPv6) with persistent volume
`/mnt/user/docker/matter-radon:/app/data`.
