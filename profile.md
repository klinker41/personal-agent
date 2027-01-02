---
topic: profile
category: identity
tags: [user, preferences, conventions]
updated_at: 2027-01-02T07:31:10.596688+00:00
compacted_at: 2027-01-02T07:31:10.596688+00:00
compacted_bullets: 16
compacted_chars: 6352
confidence: 1.0
---

# User Profile & Development Preferences

## Core Preferences
- **Language & Styling:** Clean, readable, idiomatic code with Python type
  annotations and strict TypeScript.
- **UX & Visual Design:** Prefer opinionated, streamlined UX over extensive
  settings in personal apps. Favor organic layouts (semi-random walk with soft
  overlaps forming a subtle shape on zoom-out) over rigid grids, circles, or
  redundant captions/arrows/prefixes. Fold abliterated/adapter model variants
  as thinking-level options under the base model rather than top-level entries.
- **Architecture & Dependencies:** Prefer simple, self-contained code and
  shared utilities over unnecessary dependencies. For homelab media generators,
  favor single-container Bun/Hono or Node.js services with filesystem JSON
  storage and in-process queues over Python/PostgreSQL/Redis/Celery stacks.
  Prefer stock Alpine sidecars with inline scripts over custom Docker Hub
  images. Migrate client code immediately for breaking API updates to stay
  close to head, noting when code changes are required.
- **Configuration & Remediation:** Define app and model defaults in code
  (e.g., `models.ts`) rather than Dockerfiles. Fix underlying data and
  permissions on disk instead of adding permissive fallbacks or workarounds.
- **Agent Efficiency & Optimization:** Right-size recurring sidecars/workflows
  (`flash_lite` for routine homelab/media cleanup, `flash` for Slack chat, host
  updates, and parallel extraction, `pro` for code reviews and weekly
  meta-audits). Handle deterministic tasks in Python pre-filters without LLM
  turns. Prefer incremental, automated hill climbing (1 change/run) over large
  manual audit batches, separating friction/token optimizations from
  creative/visual quality passes.
- **Media & Animation Workflow:** Draft at 360p, refine prompts/shots, then
  upscale final output; skip full movie re-stitching until all parts finish.
  Use brisk pacing (walks, movements, speech, pauses) with speech rates roughly
  equalized across the cast. Apply pipeline/visual upgrades forward only (no
  re-rendering completed movies), preserving legacy character appearances if
  old scenes are re-rendered. In `animation-generator`, iteratively improve
  existing art direction rather than drastically pivoting strategies. Isolate
  experimental polish from shared skills and production pipelines.
- **Android & Mobile:** Daily-drives and tests on a Pixel 11 Pro Fold,
  prioritizing UI/scroll performance folded and unfolded. Distributes custom or
  forked Android apps via Google Play Store internal testing rather than
  sideloading APKs or Obtainium.

## Communication & Operational Style
- **Response Style:** Concise, direct, and action-oriented with transparent
  rationales.
- **Slack Conventions:** Central notification hub for self-hosted services and
  agent alerts. Post bot DM replies inline at top level (not threads). Keep
  scheduled maintenance sidecars and homelab tasks silent on green runs; alert
  only on actionable issues, failures, or blockers.
- **Autonomous Remediation:** Perform non-destructive fixes immediately during
  automated homelab alert investigations (restarting containers/stacks or
  fixing issues via MCP/SSH); ask confirmation only for destructive actions.

## Homelab Infrastructure
- **Sites & Network:** Dual-site home setups in Boulder and Estes connected via
  a VPN tunnel (Boulder to Estes), with 10G fiber internet (onboard 10GbE on
  the AI host is nice-to-have, not required) and Google Home automations
  alongside the homelab dashboard.
- **Unraid Hosts & Paths:** Three Unraid servers: `unraid-nas` (`192.168.1.95`,
  Core Ultra 7 265K [8P/12E, 20T, LGA 1851], MSI B860M GAMING PLUS WIFI [4 DIMM
  slots], 2x48 GB Crucial DDR5-5600 2R [96 GB], ZFS ARC capped at ~20 GiB after
  crashes at 32 GB under Jenkins builds; hosts Jenkins/Immich/Jellyfin),
  `unraid-seedbox`, and `unraid-aibox`. Uses `PUID=99`, `PGID=100`
  (`nobody:users`), Docker Hub user `jklinker`, and workspaces under
  `/mnt/user/home/jklinker/Coding`. Strict Docker/Gradle memory caps are
  unnecessary on `unraid-nas`. Paths: configs/init scripts in
  `/mnt/user/docker/<service>`, large build caches/data/logs in
  `/mnt/user/build/<service>`, gaming ROMs in `/mnt/user/gaming/library/roms`,
  and EPUBs in `/mnt/user/media/Books` (fetched via SSH for ingestion).
- **Orchestration & CI/CD:** 34 stacks across the three Unraid servers,
  `pi-studio` (Boulder, Uptime Kuma), and Estes Pi Docker Swarm clusters
  (`pi-swarm`, `pi-lab`, incl. `pi-lab-nas` at `192.168.1.113` with Pod Bay 3
  ATX Power Management HAT), managed via Komodo v2 (`komodo-core` on
  `unraid-nas`, `komodo-periphery` agents) and Ansible Semaphore
  (`semaphore-estes`, `semaphore-boulder`). Jenkins runs on `unraid-nas` with
  UI-configured jobs (no Jenkinsfiles) and Slack failure alerts.
- **Security & Access:** Prefer container-dedicated SSH keys and host SSH over
  mounting host credentials or `/var/run/docker.sock`. Denies inbound HTTP
  (removed UniFi port 80 -> 81 forward on Cabin WAN) for HTTPS-only external
  access. Exposes Homepage dashboard across devices with password auth rather
  than VPN-only.
- **Media, Sensors & Display:** Runs Jellyfin 12, Sonarr, Radarr, qBittorrent,
  and Tdarr. Embeds all video metadata (summary, publish date, genres,
  chapters, cover art, subtitles, audio language) in single-file MKV containers
  rather than `.nfo` sidecars; approves stripping low-value MKV chapters
  in-place for clean Jellyfin logs. Monitors Emporia Vue energy, Airthings air
  quality/radon (Estes and Boulder), Tesla solar/Powerwall via Teslemetry, and
  a Growatt SPF 3500 inverter (Lithium mode, Modbus RTU at `/dev/ttyUSB0` on
  `unraid-nas`). Shows status on a TRMNL 800x480 e-ink display (15m refresh).
- **Google TV Devices:** Both use Jellyfin (`xyz.klinker.jellyfin`) as the
  default TV Home launcher. Boulder Google TV Streamer at `192.168.1.22` (ADB
  TCP 5555, remotely reachable via `gluetun-home` WireGuard tunnel /
  `semaphore-boulder` on `unraid-nas` at `127.0.0.1:15555` for profiling) also
  runs YouTube (`com.google.android.youtube.tv`) and Netflix
  (`com.netflix.ninja`), with unused stock bloatware disabled for performance.
  Bunk room Chromecast with Google TV (`sabrina`, Android 14) is at
  `192.168.1.210`.
