---
topic: gow-nvidia-driver
category: knowledge
tags: [knowledge, gow-nvidia-driver]
updated_at: 2026-12-09T07:01:47.159217+00:00
confidence: 0.95
---

# Knowledge: Gow-Nvidia-Driver

- After upgrading the Unraid host Nvidia driver, the server must reboot to load
the new kernel module before rebuilding gow/nvidia-driver:latest and recreating
nvidia-driver-vol so Games on Whales user-space libraries match the active host
driver.

- When removing Games on Whales / Wolf from an Unraid host that still runs other
CUDA containers (such as strata or immich-machine-learning) or uses nvidia-smi
in /boot/config/go, remove only the Wolf-specific external nvidia-driver-vol
Docker volume and gow/nvidia-driver:latest image while keeping the host Unraid
Nvidia Driver plugin installed.
