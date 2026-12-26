---
topic: nvidia-gpu-thermals
category: knowledge
tags: [knowledge, nvidia-gpu-thermals]
updated_at: 2026-12-26T07:00:45.558114+00:00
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

- NVIDIA RTX PRO 4000 Blackwell SFF Edition (`unraid-aibox`) has a VBIOS minimum
power limit of `60.00 W` (`max/default = 70.00 W`); `nvidia-smi -pl 50` is not
supported.
- Under 40.8 min of `97.7%` avg GPU load (`91.4%` power-capped at `70 W`), the
card plateaued at `75.95 °C` median (idle `34.8 °C`, `T.Limit` headroom `61 °C`,
fan `30%`), so keeping it at `70 W` is safe.
- On `unraid-aibox`, `PCIe 4.0 x8` is expected for the RTX PRO 4000 Blackwell
SFF: the GPU supports PCIe 5.0 (`32 GT/s`) and is electrically wired for `x8`
lanes on a physical x16 connector, while the ASUS PRIME B760M-A AX primary CPU
slot (`0000:00:01.0`) caps at PCIe 4.0 (`hostmax = 4`, `16 GT/s`).

- All sequential Basalt LLM evaluations on `aibox` stayed safe at 70 W with zero
thermal slowdowns; `Muse Glimmer 1.5 30B NVFP4-high` ran hottest at an 80.51 °C
peak.
