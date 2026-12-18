---
topic: profile
category: identity
tags: [user, preferences, conventions]
updated_at: 2026-12-18T07:01:47.543953+00:00
compacted_at: 2026-12-09T07:30:26.844208+00:00
compacted_bullets: 16
confidence: 1.0
---

# User Profile & Development Preferences

## Core Preferences
- **Language & Styling:** Clean, readable, idiomatic code with Python type
  annotations and strict TypeScript.
- **UX & Design:** Prefer opinionated, streamlined UX over exposing extensive
  customization settings in personal apps.
- **Architecture & Dependencies:** Prefer simple, self-contained code and
  shared utilities over unnecessary external dependencies. For homelab media
  generators, favor single-container Bun/Hono or Node.js services with
  filesystem JSON storage and in-process task queues over multi-container
  Python/PostgreSQL/Redis/Celery stacks. During dependency updates, migrate
  client code for breaking API changes immediately to stay close to head,
  notifying whenever code changes are required.
- **Configuration & Remediation:** Define app and model configuration defaults
  in code (e.g., `models.ts`) rather than Dockerfiles. Fix underlying data and
  permissions on disk instead of adding permissive fallbacks or compatibility
  workarounds in application code.
- **Model Tiering & Agent Efficiency:** Right-size recurring sidecars and
  workflows (`flash_lite` for routine homelab/media cleanup, `flash` for
  interactive Slack chat and host updates, `pro` for code reviews and weekly
  meta-audits). Handle deterministic tasks in Python pre-filters without
  spawning LLM turns.
- **Media Workflow:** Draft-and-refine generation: create rapid 360p drafts,
  refine prompts/shots, then upscale the final output.
- **Android & Mobile:** Uses a Pixel 11 Pro Fold for daily use and Android
  testing, prioritizing UI/scroll performance in folded and unfolded states.
  Prefers distributing custom or forked Android apps via the Google Play Store
  internal testing track rather than manually sideloading APKs or using
  Obtainium.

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
  96 GB RAM), `unraid-seedbox`, and `unraid-aibox`. Uses `PUID=99`, `PGID=100`
  (`nobody:users`), Docker Hub user `jklinker`, and workspaces under
  `/mnt/user/home/jklinker/Coding`. Strict Docker and Gradle memory caps are
  unnecessary on `unraid-nas`. Store persistent configs and init scripts in
  `/mnt/user/docker/<service>`, large build caches, data, and logs in
  `/mnt/user/build/<service>`, and gaming ROMs in
  `/mnt/user/gaming/library/roms`.
- **Orchestration:** Manages 34 stacks across the three Unraid servers,
  `pi-studio` (Boulder, hosting Uptime Kuma), and Estes Raspberry Pi Docker
  Swarm clusters (`pi-swarm`, `pi-lab`, including `pi-lab-nas` at
  `192.168.1.113` with a Pod Bay 3 ATX Power Management HAT) via Komodo v2
  (`komodo-core` on `unraid-nas`, `komodo-periphery` agents) and Ansible
  Semaphore (`semaphore-estes`, `semaphore-boulder`).
- **CI/CD:** Jenkins on `unraid-nas` with jobs manually configured in the UI
  (no Jenkinsfiles) and build failure alerts via the Jenkins Slack
  Notification plugin.
- **Security & Access:** Prefer container-dedicated SSH keys and host SSH
  access over mounting host credentials or `/var/run/docker.sock` in
  containers.
- **Media, Sensors & Display:** Runs Jellyfin 12, Sonarr, Radarr, qBittorrent,
  and Tdarr; prefers clean Jellyfin logs over preserving low-value MKV chapter
  markers (approves stripping or clearing problematic chapter metadata
  in-place). Monitors Emporia Vue energy, Airthings air quality/radon (Estes
  and Boulder), Tesla solar/Powerwall via Teslemetry, and a Growatt SPF 3500
  inverter (Lithium mode, connected to `unraid-nas` at `/dev/ttyUSB0` via USB
  serial Modbus RTU). Displays homelab status on a TRMNL 800x480 e-ink display
  refreshed every 15 minutes.
- **Google TV Streamer:** On the Boulder home network via Ethernet at
  `192.168.1.22` (ADB TCP port 5555), reachable remotely via ADB over the
  `gluetun-home` WireGuard VPN tunnel (`semaphore-boulder`) on `unraid-nas`
  (`127.0.0.1:15555`) for on-device Android TV performance testing and
  profiling. Uses Jellyfin (`xyz.klinker.jellyfin`) as default TV Home
  launcher alongside YouTube (`com.google.android.youtube.tv`) and Netflix
  (`com.netflix.ninja`), preferring to disable unused stock TV bloatware
  packages for performance.

- Prefers running parallel subagent/workflow extraction workers on `flash`
rather than `flash_lite` (the local model).
- Stores EPUB books on the Unraid NAS under the `media/Books` share, accessed
via SSH for ingestion.
