---
topic: matter-radon
category: project
tags: [project, matter-radon]
updated_at: 2027-01-02T07:01:14.566396+00:00
confidence: 0.95
---

# Project: Matter-Radon

- Matter switch service for the Estes basement, stored locally at
/workspace/matter-radon with remote origin
git@github.com:klinker41/matter-radon.git.
- Configured as a Jenkins job running on unraid-server-docker-agent using the
klinker41 GitHub credential.

- Configured for deployment on `unraid-nas` within the `nas-dashboard` stack of
`klinker41/homelab-stacks` using Docker image `jklinker/matter-radon:latest`.

- Node.js 24 LTS + TypeScript ESM service (repo `klinker41/matter-radon`, Docker
image `jklinker/matter-radon:latest`) using only `@matter/main` (`^0.18.2`) at
runtime with built-in `fetch`, `node:http`, and `node:test`.
- Exposes a single standalone `OnOffPlugInUnitDevice` endpoint
(`id: "radon-switch"`, name `"Estes Basement High Radon"`, no temp/humidity or
bridge tile) backed by a persistent `ServerNode` storing state at `/app/data`
(host mount `/mnt/user/docker/matter-radon`).
- Key config defaults: Estes Airthings device `2989027325`, poll `300s`, Bq/m³
to pCi/L conversion (`/ 37.0`), hysteresis ON `>= 4.0 pCi/L` and OFF
`<= 2.5 pCi/L`, `MATTER_VENDOR_ID=0xfff1`, `MATTER_PRODUCT_ID=0x8000`,
`MATTER_PORT=5540`, `HEALTH_PORT=5541`.
- Airthings client uses OAuth client credentials with cached tokens refreshed
60s early, `redirect: "manual"`, single retry on HTTP `401`, and
`radonShortTermAvg` validation.
- Built and deployed by the `matter-radon` Jenkins job on `unraid-nas`, which
pushes `jklinker/matter-radon:latest` and triggers Komodo `DeployStack` for
`nas-dashboard` / `matter-radon`; runs on `br0` (`192.168.1.95` + IPv6)
advertising `_matterc._udp.local`.

- Local repository at /workspace/matter-radon (Matter switch service for Estes
basement) uses remote git@github.com:klinker41/matter-radon.git.
- Jenkins job is configured at
/mnt/user/docker/jenkins/home/jobs/matter-radon/config.xml to build
https://github.com/klinker41/matter-radon.git (branch */main) on assignedNode
docker with credential klinker41 and SCMTrigger H/15 * * * *.
