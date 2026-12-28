---
topic: rsync-ssh-backups
category: knowledge
tags: [knowledge, rsync-ssh-backups]
updated_at: 2026-12-28T07:01:11.403076+00:00
confidence: 0.95
---

# Knowledge: Rsync-Ssh-Backups

- Avoid consolidating rsync --delete backups over SMB/NFS mounts: a dropped
mount creates a catastrophic wipe hazard, and SMB/NFS cannot read /boot or
root-owned container files (e.g., qui.db); use passwordless SSH-pull into local
staging instead.
- Write a UTC .last_pull timestamp marker only when rsync exits with 0 or 24
(vanished source files) so backup verifiers can confirm end-to-end pull and push
freshness even when static directories like /boot have no file changes.

- Boulder pi-studio offsite backups are stored at
192.168.1.72:/mnt/external_hdd/backup/; never run sudo on 192.168.1.72 during
automated diagnostics.
- If gluetun-home-backup recreates its container ID, recreate rsync-backup via
Komodo DeployStack (nas-files) rather than restarting so it rebinds to the new
WireGuard network namespace.

- Migrated rsync-backup from sshpass with StrictHostKeyChecking=no to Ed25519
keys (/tmp/ssh/id_ed25519) with BatchMode=yes, StrictHostKeyChecking=yes, and
UserKnownHostsFile=/tmp/ssh/known_hosts.

- In Docker Compose shell scripts, forward optional trailing `rsync` flags
through a 3-arg helper function using `shift 3` and `"$$@"` (escaping `$` for
Compose variable interpolation).
- Gate host `.last_pull` sentinel writes on an `OK=1` flag spanning all
sub-targets and add matching source-directory guards on the push side so partial
pulls fail loudly rather than pushing incomplete snapshots.
