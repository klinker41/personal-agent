---
topic: basalt-container-config
category: knowledge
tags: [knowledge, basalt-container-config]
updated_at: 2026-12-23T07:33:31.962248+00:00
compacted_at: 2026-12-23T07:33:31.962248+00:00
compacted_bullets: 19
compacted_chars: 3297
confidence: 0.95
---

# Knowledge: Basalt-Container-Config

## Image, Runtime & Host

- Basalt (`jesdga95/basalt` v0.10.0; image `jklinker/basalt:latest`) requires
  CUDA 13.4.3+ runtime. NVIDIA driver 620.85.02 / CUDA 13.5 satisfies this and
  avoids the 615.x looping bug.
- Build with `--build-arg BASALT_MODELS=qwen4exp` to target specific model
  families.
- Runs on `unraid-aibox` (RTX PRO 4000 Blackwell SFF 24 GiB VRAM @ 70W, 94 GiB
  DDR5 @ 5600 MT/s, 0 B swap, no container memory limit).
- Config path: `/mnt/u2-pool/ai/basalt/data/basalt_config.json` (mounted at
  `/data/basalt_config.json`).

## Config, Auth & Endpoints

- No compile-time flag disables vision. Runtime defaults to `"vision": "off"`
  (0 VRAM / 0 RAM); `"vision": "dynamic"` keeps weights in pinned RAM and
  borrows expert-cache slots only during image encoding.
- `--api-key` is CLI-only (mapped via `${BASALT_API_KEY}` in compose).
- `GET /health` is unauthenticated for healthchecks and returns JSON (`status`,
  `max_context`, `model`, `images`, `api_key`, `loaded`, `loading`, `service`).
- Ships a web console (Console, Requests, Chat drawer with Thinking toggle and
  Salty assistant, Benchmark, Share card, detail tabs) behind an API-key lock
  screen when `--api-key` is enabled.
- `basalt_config.json` supports a per-model `"alias"` field for A/B tests
  against `TIER_MODEL_FLASH_LITE` (e.g., aliasing Qwen 4 35B as
  `"Qwen3.8-Flash-Next NVIDIA-NVFP4"`) without restarting `antigravity`.

## Models & Resource Footprint

- **Qwen3.8-Flash-Next (`Qwen3.8-FN-NVFP4-DQ6_K.basalt`)**:
  - ~122–123 GiB on disk; 63.3 GiB of routed experts fit across VRAM + DDR5
    while streaming Q8_0 n-gram/PLE tables from NVMe (`ple-io: direct`).
  - 36 linear-state + 12 attention layers. `--kv int8` plus indexer keys uses
    ~13.9 KiB/token (~3.5 GiB at 256K, ~6.9 GiB at 512K). Elastic KV allocates
    the first 32K tokens (~444 MiB) at startup before borrowing from VRAM
    expert cache.
  - With `--resident-experts`, `--max-context 262144`, `--kv int8`, and
    `--max-running 2`, loads in ~44.6s with 85.0 GiB placed (`cuda0=21.1 GiB`,
    `ram=63.9 GiB`, `0.0 GiB` on SSD) and a 7.5 GiB elastic KV pool (2 slots,
    ceiling 524288).
  - Extending beyond native 262,144 (256K) to 524,288 (512K) requires
    `"rope-scaling": "yarn"` + `"rope-scale": 2`, which applies to all prompts
    including short ones (~0.4% top-1 / +0.002 KLD trade-off).
- **Qwen 4 35B (`jesdga/Qwen4-35B-A3B-Basalt`)**:
  - Supported natively in v0.10.0 (`BASALT_MODELS=qwen4exp`).
  - `Qwen4-35B-A3B-NVFP4.basalt` is 34.4 GB (`MXFP8` is 61.9 GB with more RAM
    spill). At `ctx=262144`, `kv=int8`, `slots=2`, NVFP4 loads in 10.2s using
    19.1 GiB VRAM + 14.7 GiB RAM (~238.5 t/s smoke, 178 t/s at 100k ctx).

## Memory & Conversation Cache Tuning

- With Qwen3.8-Flash-Next at `max-context 262144` / `max-running 2`,
  `conversation-cache-mib: 16384` pushed RSS to 84+ GiB (95.2% host RAM);
  lowering it to `8192` leaves ~8 GiB of OS headroom against OOM kills.
- Cache hits log as `pp=<total>/<cached>c` (e.g., `pp=110831/110153c` gave
  ~1.5s TTFT vs. ~10.1s on a partial miss `pp=111687/89100c`). Lowering
  `conversation-cache-mib` evicts idle long threads sooner (higher TTFT on
  switches) without affecting generation speed or output quality.
