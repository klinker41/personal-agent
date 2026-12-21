---
topic: pi-lab
category: project
tags: [project, pi-lab]
updated_at: 2026-12-21T07:01:31.539677+00:00
confidence: 0.95
---

# Project: Pi-Lab

- Cluster configuration is maintained across both
`/mnt/user/docker/ansible-estes` and `/mnt/user/docker/ansible-boulder`
(`setup-nas.yml` and `setup-docker.yml`).
- `pi-lab-nas` bridges cluster nodes over `br0` using `systemd-networkd`
(`ForwardDelaySec=0`, `STP=no`, `RequiredFamilyForOnline=ipv4`) and drives a DSI
status screen via `pilab-monitor.service` (`/opt/pilab_monitor/monitor.py`),
which polls every 5s until all 9 nodes respond and every 300s thereafter.

- `pi-studio` (in Boulder) has a 13.8 GiB root filesystem with Komodo Periphery
at `/home/jklinker/komodo/periphery`, connects outbound via WebSocket (no direct
SSH route from the Antigravity container), and runs stacks including
`nginx-proxy-manager` and `crowdsec-web-ui`.

- pi-lab-node (pi-lab-nas-1, 192.168.1.113) and pi-swarm-node (pi-rack-1,
192.168.1.78) run komodo_periphery as the sole Docker Swarm service and are
updated to ghcr.io/moghtech/komodo-periphery:2 via the Ansible update-periphery
play in semaphore-estes rather than Watchtower.
