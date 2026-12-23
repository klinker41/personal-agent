---
topic: unraid-nvidia-driver
category: knowledge
tags: [knowledge, unraid-nvidia-driver]
updated_at: 2026-12-23T07:01:14.032049+00:00
confidence: 0.95
---

# Knowledge: Unraid-Nvidia-Driver

- NVIDIA Blackwell GPUs (e.g., RTX PRO 4000 Blackwell, PCI ID 10de:2c33) fail to
initialize with Unraid's proprietary driver branch (driver_version=latest),
logging 'requires use of the NVIDIA open kernel modules' and 'RmInitAdapter
failed!' in dmesg while nvidia-smi reports 'No devices were found'.
- Switching /boot/config/plugins/nvidia-driver/settings.cfg to
driver_version=latest_nos (Open Source branch, nvos-*.txz package) and rebooting
resolves Blackwell GPU detection on Unraid.

- Blackwell GPUs (e.g., RTX PRO 4000 Blackwell SFF Edition, PCI ID 10de:2c33)
require NVIDIA Open Kernel Modules (latest_nos / Open Source Driver branch in
/boot/config/plugins/nvidia-driver/settings.cfg). Using the proprietary
driver_version=latest branch fails probe-time init (ret=-5), causing nvidia-smi
'No devices were found' and the Unraid GPU Statistics error 'vendor command
returned unparcelable data'.
