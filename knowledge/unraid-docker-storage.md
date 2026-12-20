---
topic: unraid-docker-storage
category: knowledge
tags: [knowledge, unraid-docker-storage]
updated_at: 2026-12-20T07:01:33.166627+00:00
confidence: 0.95
---

# Knowledge: Unraid-Docker-Storage

- Unmounted container paths and anonymous Docker volumes (such as CI agent
`~/.gradle`, `~/.m2`, and workspace directories) reside inside Unraid's
`/mnt/user/system/docker/docker.img` writable layers and persist until container
recreation; bind-mounting heavy build caches onto a cache-pool share prevents
`docker.img` utilization alerts while preserving caches across recreates.

- On `unraid-nas`, `/mnt/user/system/docker/docker.img` is 150 GiB Btrfs with
~38 GiB (~26%) steady-state utilization; unmounted container paths like `/tmp`
write directly into `docker.img` writable layers and can trigger Unraid's >70%
disk utilization warning during heavy temporary I/O unless bind-mounted to an
Unraid host share.

- Stale Docker build cache can accumulate heavily inside Unraid's fixed-size
/var/lib/docker image and cause large container pulls (such as
ollama/ollama:latest) to fail with 'no space left on device' even when dangling
images are small; pruning Docker build cache in addition to dangling images
reclaims space and resolves resulting transient Docker image disk utilization
alerts.

- Unraid's 'Docker high image disk utilization' warning triggers at 70% usage of
/mnt/user/system/docker/docker.img; on GPU hosts, multiple CUDA/ML/gaming images
(~3-7 GB each) combined with named volumes stored in /var/lib/docker/volumes
inside the vdisk (rather than host bind mounts) can fill a 50 GB vdisk even when
container logs and writable layers are minimal.

- Replacing Syncthing between Unraid hosts with a private NFSv4 export mounted
via Unassigned Devices (nfs4, matching UID/GID, automount=yes) eliminates double
writes and SSD wear for *arr media pickup; when exposing remote mounts in
filebrowser-quantum, disable indexing on remote mounts.

- When a container uses a nested bind mount (e.g.,
`/workspace/animation-generator` inside `/workspace`), removing or missing the
corresponding host mountpoint directory under the parent bind mount (e.g.,
`/mnt/user/home/jklinker/Coding/animation-generator`) causes the kernel to
detach the nested mount from `/proc/self/mountinfo` while `docker inspect` still
lists it; restarting the container externally (via Komodo or `docker restart`)
recreates the mountpoint and restores the mount.
