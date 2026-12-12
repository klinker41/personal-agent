---
topic: rsync-ssh-backups
category: knowledge
tags: [knowledge, rsync-ssh-backups]
updated_at: 2026-12-12T07:01:05.444672+00:00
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
