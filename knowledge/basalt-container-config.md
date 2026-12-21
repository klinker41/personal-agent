---
topic: basalt-container-config
category: knowledge
tags: [knowledge, basalt-container-config]
updated_at: 2026-12-21T07:02:11.013356+00:00
confidence: 0.95
---

# Knowledge: Basalt-Container-Config

- Basalt (`jesdga95/basalt` v0.10.0) has no compile-time flag to disable vision;
runtime vision defaults to `"vision": "off"` (0 VRAM / 0 RAM), and
`"vision": "dynamic"` keeps weights in pinned RAM and temporarily borrows
expert-cache slots only during image encoding.
- Basalt's Docker image requires CUDA 13.4.3+ runtime (NVIDIA driver 620.85.02 /
CUDA 13.5 satisfies this and avoids the 615.x looping bug) and accepts
`--build-arg BASALT_MODELS=qwen4exp` to target specific model families.
- `Qwen3.8-FN-NVFP4-DQ6_K.basalt` is 122.0 GiB on disk, with 63.3 GiB of routed
experts fitting across 24 GB VRAM + 96 GB DDR5 while streaming Q8_0 n-gram/PLE
tables directly from NVMe (`ple-io: direct`).
- With Qwen3.8-Flash-Next (36 linear-state + 12 attention layers), `--kv int8`
plus indexer keys uses ~13.9 KiB/token (~3.5 GiB at 256K, ~6.9 GiB at 512K), and
elastic KV allocates only the first 32K tokens (~444 MiB) at startup before
borrowing from VRAM expert cache.
- Extending Qwen3.8-Flash-Next beyond native 262,144 (256K) context to 524,288
(512K) requires `"rope-scaling": "yarn"` + `"rope-scale": 2`, which applies to
all prompts including short ones (~0.4% top-1 / +0.002 KLD trade-off).
- Basalt's `--api-key` flag is CLI-only (mapped via `${BASALT_API_KEY}` in
compose), and `/health` is unauthenticated for container healthchecks.
