---
topic: qbittorrent-config-migration
category: knowledge
tags: [knowledge, qbittorrent-config-migration]
updated_at: 2026-12-27T07:01:16.048322+00:00
confidence: 0.95
---

# Knowledge: Qbittorrent-Config-Migration

- qBittorrent 5.3.0 runs a config migration (MigrationVersion 8 -> 12,
specifically Migration 11 `migrateWebUISettings`) on `qBittorrent.conf` that
moves all `WebUI\*` settings out of `[Preferences]` into a top-level `[WebUI]`
section (stripping the `WebUI\` prefix). Downgrading to 5.2.x without reverting
`qBittorrent.conf` causes 5.2.x to miss `WebUI\Password_PBKDF2` and fall back to
generating a random temporary password.
- When downgrading qBittorrent from 5.3.0 to 5.2.4, only `qBittorrent.conf`
needs to be restored from backup (while the container is stopped so in-memory
config isn't flushed on shutdown); `BT_backup/` (`.torrent` and `.fastresume`
files) and `qBittorrent-data.conf` (all-time stats) remain backward-compatible.
- After repeated failed login attempts against qBittorrent, the `qui` companion
service enters a 40-minute in-memory backoff timer (`backoffDuration: 2400000`
on IP ban detection); restarting `qui` or re-saving the instance settings clears
the backoff immediately.

- Qui's "transfer torrent" feature uses qBittorrent's Web API (`torrents/add`),
which resets ratio because historical stats (`total_uploaded`,
`total_downloaded`, ratio, `seeding_time`, `added_time`) only live in
`.fastresume` files.
- To migrate a torrent between qBittorrent instances while preserving
ratio/stats when both use file-based `BT_backup`, matching UID:GID, and
identical volume mounts/category paths: stop the torrent on the source to flush
`.fastresume`, copy `.torrent` and `.fastresume` to the destination's
`BT_backup`, restart the destination instance, verify 100% state and stats
without recheck, remove from source with `deleteFiles=false`, and change
category on the destination to let AutoTMM atomically relocate files.
- libtorrent 2.1.2 (qBittorrent v5.3.1, `file-version: 2`) natively upgrades
`.fastresume` files from libtorrent 2.0.15 (qBittorrent v5.2.4,
`file-version: 1`) on load with no manual editing.
