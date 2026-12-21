---
topic: homelab-ops-mcp
category: project
tags: [project, homelab-ops-mcp]
updated_at: 2026-12-21T07:01:52.268031+00:00
confidence: 0.95
---

# Project: Homelab-Ops-Mcp

- Decoupled from Antigravity as a standalone project (`/workspace/homelab-ops`)
backed by `git@github.com:klinker41/homelab-ops-mcp.git`.
- Runs as a dedicated Docker container on the host with explicit environment
variables/config and registers into the Antigravity plugin via root
`mcp_config.json`.
- Includes tools for Unraid GraphQL notification retrieval and dismissal, server
health checks, and media stack searching and watch-status marking.

- Uptime Kuma's 'AIbox Notifications' monitor tracks unread notification counts
on Unraid; transient alerts (such as temporary Docker disk utilization spikes)
keep the monitor in a DOWN state until unread notifications are cleared via
unraid_dismiss_notification.

- Provides 'jellyfin_get_podcast_episodes' and 'jellyfin_update_podcast_episode'
tools to query unformatted podcast episodes and update their titles, disc
numbers, and track numbers.

- komodo_list_environments only maps the three Unraid servers, so
container-level Komodo MCP queries for Raspberry Pi hosts (such as pi-studio)
return empty and must be verified via direct endpoint probes or Uptime Kuma
monitors.

- Shared Arr v3 queue logic lives in `homelab_ops/providers/arr_queue.py` to
handle queue inspection, qBittorrent tracker classification, and safe item
removal across both `sonarr.py` and `radarr.py` (providing `radarr_get_queue`
and `radarr_remove_queue_item`), deployed to `unraid-nas` (`homelab-ops:5005`)
as `jklinker/homelab-ops-mcp:latest`.

- `ToolSpec.normalize_args` (`homelab_ops/registry.py`) and
`komodo_get_container_logs` (`homelab_ops/providers/containers.py`) alias
`lines`, `limit`, `num_lines`, and `line_count` to `tail` and handle boolean
`tail` values.

- jellyfin_check_logs caps other_errors at 25 entries in its summary output;
inspect the full Jellyfin log file directly when diagnosing high-volume
recurring errors.

- `jellyfin_get_podcast_episodes` accepts `podcast_names` (comma-separated),
`unformatted_only`, and `name_regex` to filter unformatted Jellyfin podcast
episodes.

- `unraid_dismiss_notification` accepts `server` (e.g., `'seedbox'`) and
`dismiss_all=True` to archive all unread notifications on an Unraid host at
once.
