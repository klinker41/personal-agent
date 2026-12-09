---
topic: nvidia-gpu-thermals
category: knowledge
tags: [knowledge, nvidia-gpu-thermals]
updated_at: 2026-12-09T07:01:04.942545+00:00
confidence: 0.95
---

# Knowledge: Nvidia-Gpu-Thermals

- Switching to a smaller LLM does not reduce peak GPU temperatures during
sustained generation (it only shortens burst heat soak); capping GPU wattage via
nvidia-smi -pl <watts> lowers temperatures significantly with minimal impact on
memory-bandwidth-bound LLM decode performance.
- On Unraid hosts with NVIDIA GPUs (such as an RTX 2000 Ada supporting 30–70 W),
enable persistence mode (nvidia-smi -pm 1) and set the power limit (nvidia-smi
-pl 50) in /boot/config/go so thermal caps persist across reboots.

- On `unraid-aibox` (`192.168.1.57`), CPU and GPU thermals during local LLM runs
can be monitored remotely over SSH by polling `nvidia-smi` (GPU temperature,
wattage, utilization) alongside `x86_pkg_temp` for CPU package temperature.
