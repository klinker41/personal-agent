---
topic: unraid-docker-storage
category: knowledge
tags: [knowledge, unraid-docker-storage]
updated_at: 2026-11-29T07:00:55.844961+00:00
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
