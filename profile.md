---
topic: profile
category: identity
tags: [user, preferences, conventions]
updated_at: 2026-12-26T07:01:46.422462+00:00
compacted_at: 2026-12-21T07:30:55.239610+00:00
compacted_bullets: 15
compacted_chars: 5767
confidence: 1.0
---

# User Profile & Development Preferences

## Core Preferences
- **Language & Styling:** Clean, readable, idiomatic code with Python type
  annotations and strict TypeScript.
- **UX & Visual Design:** Prefer opinionated, streamlined UX over extensive
  customization settings in personal apps. Favor organic, spontaneous layouts
  (semi-random walk with soft breathing-room overlaps forming a subtle shape on
  zoom-out) over rigid grids, circles, or redundant captions/arrows/prefixes.
- **Architecture & Dependencies:** Prefer simple, self-contained code and
  shared utilities over unnecessary dependencies. For homelab media generators,
  favor single-container Bun/Hono or Node.js services with filesystem JSON
  storage and in-process task queues over multi-container
  Python/PostgreSQL/Redis/Celery stacks. Prefer stock Alpine sidecars with
  inline scripts over building and pushing custom Docker Hub images when
  feasible. Migrate client code for breaking API changes immediately during
  dependency updates to stay close to head, notifying when code changes are
  required.
- **Configuration & Remediation:** Define app and model defaults in code
  (e.g., `models.ts`) rather than Dockerfiles. Fix underlying data and
  permissions on disk instead of adding permissive fallbacks or compatibility
  workarounds in application code.
- **Model Tiering & Agent Efficiency:** Right-size recurring sidecars and
  workflows (`flash_lite` for routine homelab/media cleanup, `flash` for
  interactive Slack chat, host updates, and parallel subagent/workflow
  extraction workers instead of local `flash_lite`, `pro` for code reviews and
  weekly meta-audits). Handle deterministic tasks in Python pre-filters without
  spawning LLM turns.
- **Media Workflow:** Draft-and-refine generation: create rapid 360p drafts,
  refine prompts/shots, then upscale the final output.
- **Android & Mobile:** Uses a Pixel 11 Pro Fold for daily use and testing,
  prioritizing UI/scroll performance in folded and unfolded states. Distributes
  custom or forked Android apps via the Google Play Store internal testing track
  rather than sideloading APKs or using Obtainium.

## Communication & Operational Style
- **Response Style:** Concise, direct, and action-oriented with transparent
  rationales.
- **Slack Conventions:** Centralized notification hub for self-hosted services
  and personal agent alerts. Post bot DM replies inline at the top level
  instead of in threads. Keep scheduled sync/maintenance sidecars and homelab
  tasks silent on clean green runs; alert only on actionable problems,
  failures, or blockers.
- **Autonomous Remediation:** Perform non-destructive remediation immediately
  without asking during automated homelab alert investigations (e.g.,
  restarting containers/stacks or fixing issues via MCP or SSH); ask for
  confirmation only before destructive actions.

## Homelab Infrastructure
- **Unraid Hosts:** Three Unraid OS servers: `unraid-nas` (`192.168.1.95`,
  Intel Core Ultra 7 265K [8 P-cores, 12 E-cores, 20 threads, LGA 1851],
  MSI B860M GAMING PLUS WIFI [4 DIMM slots], 2x48 GB Crucial DDR5-5600 2R
  [96 GB], ZFS ARC capped at ~20 GiB after prior crashes at 32 GB under Jenkins
  builds; hosts Jenkins/Immich/Jellyfin), `unraid-seedbox`, and `unraid-aibox`.
  Uses `PUID=99`, `PGID=100` (`nobody:users`), Docker Hub user `jklinker`, and
  workspaces under `/mnt/user/home/jklinker/Coding`. Strict Docker/Gradle
  memory caps are unnecessary on `unraid-nas`. Paths: persistent configs/init
  scripts in `/mnt/user/docker/<service>`, large build caches/data/logs in
  `/mnt/user/build/<service>`, gaming ROMs in `/mnt/user/gaming/library/roms`,
  and EPUB books in `/mnt/user/media/Books` (fetched via SSH for ingestion).
- **Orchestration & CI/CD:** Manages 34 stacks across the three Unraid
  servers, `pi-studio` (Boulder, hosting Uptime Kuma), and Estes Raspberry Pi
  Docker Swarm clusters (`pi-swarm`, `pi-lab`, including `pi-lab-nas` at
  `192.168.1.113` with a Pod Bay 3 ATX Power Management HAT) via Komodo v2
  (`komodo-core` on `unraid-nas`, `komodo-periphery` agents) and Ansible
  Semaphore (`semaphore-estes`, `semaphore-boulder`). Jenkins runs on
  `unraid-nas` with UI-configured jobs (no Jenkinsfiles) and failure alerts via
  the Jenkins Slack Notification plugin.
- **Security & Access:** Prefer container-dedicated SSH keys and host SSH
  access over mounting host credentials or `/var/run/docker.sock` in
  containers. Intentionally denies inbound HTTP traffic (removed UniFi port
  80 -> 81 forward on the Cabin WAN) to enforce HTTPS-only external access.
  Actively uses the Homepage dashboard across devices and prefers password auth
  over restricting it solely behind VPN.
- **Media, Sensors & Display:** Runs Jellyfin 12, Sonarr, Radarr, qBittorrent,
  and Tdarr; prefers clean Jellyfin logs over preserving low-value MKV chapter
  markers (approves stripping/clearing problematic chapter metadata in-place).
  Monitors Emporia Vue energy, Airthings air quality/radon (Estes and Boulder),
  Tesla solar/Powerwall via Teslemetry, and a Growatt SPF 3500 inverter
  (Lithium mode, USB serial Modbus RTU at `/dev/ttyUSB0` on `unraid-nas`).
  Displays homelab status on a TRMNL 800x480 e-ink display refreshed every
  15 minutes.
- **Google TV Streamer:** On Boulder Ethernet at `192.168.1.22` (ADB TCP
  5555), reachable remotely via ADB over the `gluetun-home` WireGuard tunnel
  (`semaphore-boulder`) on `unraid-nas` (`127.0.0.1:15555`) for Android TV
  performance testing and profiling. Uses Jellyfin (`xyz.klinker.jellyfin`) as
  default TV Home launcher alongside YouTube (`com.google.android.youtube.tv`)
  and Netflix (`com.netflix.ninja`); prefers disabling unused stock TV
  bloatware for performance.

- Has 10G fiber internet and views onboard 10GbE on the AI inference host as
helpful for infrequent model downloads rather than strictly required.

- Prefers exposing abliterated/adapter model variants as thinking-level options
folded under the base model rather than cluttering the model picker with
separate top-level entries.
