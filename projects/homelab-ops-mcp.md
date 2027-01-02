---
topic: homelab-ops-mcp
category: project
tags: [project, homelab-ops-mcp]
updated_at: 2027-01-02T07:01:25.374689+00:00
compacted_at: 2026-12-22T07:32:27.241540+00:00
compacted_bullets: 10
compacted_chars: 2243
confidence: 0.95
---

# Project: Homelab-Ops-Mcp

## Overview & Deployment

- Standalone project at `/workspace/homelab-ops`
  (`git@github.com:klinker41/homelab-ops-mcp.git`), decoupled from Antigravity.
- Deployed to `unraid-nas` (`homelab-ops:5005`) as
  `jklinker/homelab-ops-mcp:latest` with explicit environment config and
  registered into the Antigravity plugin via root `mcp_config.json`.

## Unraid & Monitoring

- Provides Unraid server health checks and GraphQL notification retrieval and
  dismissal; `unraid_dismiss_notification` accepts `server` (e.g., `'seedbox'`)
  and `dismiss_all=True` to archive all unread notifications on a host at once.
- Uptime Kuma's `'AIbox Notifications'` monitor tracks unread Unraid
  notifications; transient alerts (e.g., temporary Docker disk spikes) keep it
  `DOWN` until cleared via `unraid_dismiss_notification`.

## Media Stack (Jellyfin & Arr)

- Supports media searching, watch-status marking, and podcast management:
  `jellyfin_get_podcast_episodes` (accepts comma-separated `podcast_names`,
  `unformatted_only`, and `name_regex`) and `jellyfin_update_podcast_episode`
  (updates titles, disc numbers, and track numbers).
- Shared Arr v3 queue logic lives in `homelab_ops/providers/arr_queue.py`
  (inspection, qBittorrent tracker classification, and safe removal) for both
  `sonarr.py` and `radarr.py` (including `radarr_get_queue` and
  `radarr_remove_queue_item`).
- `jellyfin_check_logs` caps `other_errors` at 25 entries; inspect the full
  Jellyfin log file directly for high-volume recurring errors.
- `jellyfin_search_items` does not surface TV season `Featurettes` directly;
  verify `Probe Provider` errors on featurettes read-only on `unraid-nas`
  (`192.168.1.95`) using `ffprobe` inside the `jellyfin` container.

## Komodo & Containers

- `komodo_list_environments` only maps the three Unraid servers, so Komodo MCP
  container queries for Raspberry Pi hosts (e.g., `pi-studio`) return empty;
  verify them via direct endpoint probes or Uptime Kuma monitors.
- `ToolSpec.normalize_args` (`homelab_ops/registry.py`) and
  `komodo_get_container_logs` (`homelab_ops/providers/containers.py`) alias
  `lines`, `limit`, `num_lines`, and `line_count` to `tail` and handle boolean
  `tail` values.

- In `homelab_ops/providers/jellyfin/diagnostics.py`,
`LimitedConcurrencyLibraryScheduler: Error while performing a library
operation` entries are skipped when the next line is `OperationCanceledException` or `TaskCanceledException
`, while real scheduler errors remain reported.
