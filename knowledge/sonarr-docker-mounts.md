---
topic: sonarr-docker-mounts
category: knowledge
tags: [knowledge, sonarr-docker-mounts]
updated_at: 2026-12-23T07:00:21.744114+00:00
confidence: 0.95
---

# Knowledge: Sonarr-Docker-Mounts

- Mounting download and media directories as separate Docker bind mounts (e.g.,
`/data/completed` and `/data/TV`) prevents atomic hardlinks and forces Sonarr
to perform full file copies on import, which can trigger transient I/O and
SQLite lock contention that stalls HTTP health checks.

- In Linux mount propagation, :rslave only propagates mounts attached at or
beneath the bind-mounted host path—never mounts attached to a parent directory.
- On Unraid boot, Docker can start before Unassigned Devices finishes mounting
remote NFS shares (delayed by remote_share_wait=30, ~40s after rc.docker start).
If a container bind-mounts a subdirectory like
/mnt/remotes/seedbox_torrent/completed, Docker creates it in the empty tmpfs and
the later NFS mount on /mnt/remotes/seedbox_torrent will never propagate into
the container even with :rslave.
- Fix the boot race permanently by bind-mounting the parent directory
/mnt/remotes:/remotes:rslave (above the remote share mountpoint) and adding *arr
Remote Path Mappings (/data/completed/ -> /remotes/seedbox_torrent/completed/).
Mounting the exact mountpoint (/mnt/remotes/seedbox_torrent) also propagates
with :rslave.
- After restoring mount visibility on a running Sonarr container, triggering the
RefreshMonitoredDownloads command via the Sonarr API immediately clears/restarts
stalled pending imports.
