---
topic: basalt-container-config
category: knowledge
tags: [knowledge, basalt-container-config]
updated_at: 2026-12-24T07:31:02.898231+00:00
compacted_at: 2026-12-24T07:31:02.898231+00:00
compacted_bullets: 25
compacted_chars: 4830
confidence: 0.95
---

# Knowledge: Basalt-Container-Config

## Image, Runtime & Host

- Basalt (`jesdga95/basalt` `v0.11.0`, commit `238c36651b`; image
  `jklinker/basalt:latest`) requires CUDA 13.4.3+. NVIDIA driver 620.85.02 /
  CUDA 13.5 satisfies this and avoids the 615.x looping bug.
- Build with `--build-arg BASALT_MODELS=qwen4exp` to target specific model
  families.
- Runs on `unraid-aibox` (`192.168.1.57`): 65 W hybrid i5-14500, RTX PRO 4000
  Blackwell SFF 24 GiB VRAM @ 70 W, 94 GiB DDR5 @ 5600 MT/s, 0 B swap, no
  container memory limit.
- Host mounts: `/mnt/u2-pool/ai/basalt/data/basalt_config.json` (mounted at
  `/data/basalt_config.json`) and `/mnt/u2-pool/ai/basalt/models`.

## Config, Auth & Endpoints

- No compile-time flag disables vision. Runtime defaults to `"vision": "off"`
  (0 VRAM / 0 RAM); `"vision": "dynamic"` keeps weights in pinned RAM and
  borrows expert-cache slots only during image encoding.
- `--api-key` is CLI-only (mapped via `${BASALT_API_KEY}` in compose).
- `GET /health` is unauthenticated for healthchecks and returns JSON (`status`,
  `max_context`, `model`, `images`, `api_key`, `loaded`, `loading`, `service`).
- Web console (Console, Requests, Chat drawer with Thinking toggle and Salty
  assistant, Benchmark, Share card, detail tabs) sits behind an API-key lock
  screen when `--api-key` is enabled.
- `basalt_config.json` supports per-model `"alias"` for A/B tests against
  `TIER_MODEL_FLASH_LITE` (e.g., aliasing Qwen 4 35B as
  `"Qwen3.8-Flash-Next NVIDIA-NVFP4"`) without restarting `antigravity`.

## Models & Resource Footprint

- **Qwen3.8-Flash-Next (`Qwen3.8-FN-NVFP4-DQ6_K.basalt`)**:
  - ~122-123 GiB on disk; Q8_0 n-gram/PLE tables stream from NVMe
    (`ple-io: direct`), while 63.3 GiB of routed experts fit across VRAM + DDR5.
  - 36 linear-state + 12 attention layers. `--kv int8` + indexer keys use
    ~13.9 KiB/tok (~3.5 GiB @ 256K, ~6.9 GiB @ 512K). Elastic KV allocates the
    first 32K tokens (~444 MiB) at startup before borrowing from VRAM cache.
  - At `--resident-experts`, `--max-context 262144`, `--kv int8`,
    `--max-running 2`: places 85.0 GiB (`cuda0=21.1 GiB`, `ram=63.9 GiB`,
    `0.0 GiB` SSD) with a 7.5 GiB elastic KV pool (2 slots, ceiling 524288).
    GPU holds 6,454 / 24,576 experts (~67-86% hit rate), remaining 63.64 GiB
    pinned in DDR5 (`pcie=0.0%`); decode is CPU/DDR5-bandwidth-bound
    (60.4-67.0% of each window in CPU expert execution).
  - Extending 256K -> 512K requires `"rope-scaling": "yarn"` +
    `"rope-scale": 2`, applied to all prompts (~0.4% top-1 / +0.002 KLD
    trade-off).
- **Qwen 4 35B (`jesdga/Qwen4-35B-A3B-Basalt`)**:
  - Natively supported since `v0.10.0` (`BASALT_MODELS=qwen4exp`).
  - `Qwen4-35B-A3B-NVFP4.basalt` is 34.4 GB (`MXFP8` is 61.9 GB with more RAM
    spill). At `ctx=262144`, `kv=int8`, `slots=2`, NVFP4 loads in 10.2 s using
    19.1 GiB VRAM + 14.7 GiB RAM (~238.5 t/s smoke, 178 t/s @ 100k ctx).

## Memory, Cache & Performance Tuning

- `conversation-cache-mib`: with Qwen3.8-FN @ 262K / 2 slots, `16384` pushed
  RSS to 84+ GiB (95.2% RAM); `8192` leaves ~8 GiB OS headroom against OOM.
  Evicts idle long threads sooner (higher TTFT on switches) with no impact on
  decode speed or quality.
- Cache hits log as `pp=<total>/<cached>c` (e.g., `pp=110831/110153c` ~1.5 s
  TTFT vs `pp=111687/89100c` ~10.1 s).
- `--conversation-cache-disk-mib` requires explicit `--conversation-cache-dir`
  (e.g., `/data/conversation-cache`) when invoking `basalt-bench` outside the
  Python server. Disk spill survives restarts (`pp16384`: 190 ms vs 6,507 ms
  cold; `pp65536`: 462 ms vs 23,803 ms cold).
- `v0.10.0` -> `v0.11.0 (238c36651b)`: load 42 s -> 32 s (-24%), `pp16384` +2.9%
  (2,490.8 -> 2,562.8 t/s), `pp65536` +2.8% (2,721.9 -> 2,798.7 t/s),
  `tg struct` +4.9% (166.3 -> 174.4 t/s); `conv`/`prose` window times flat.
- Keep stock i5-14500 power/governor (`powersave` / `balance_performance` /
  `hwp_dynamic_boost=0` / `PL1=65 W`). Raising `intel-rapl:0` `PL1` to 125 W
  regressed (-0.7% to -2.5% cold; -1.1% to -1.4% warm A/B); `performance`
  governor/EPP + `hwp_dynamic_boost=1` regressed sharply (`pp16384` -6.5%,
  `pp65536` -4.6%, `tg struct` -11.6%, `tg prose` -12.4%).
- Did not improve over defaults in `basalt-bench`: `vram-reserve-mib` below
  1024 (700, 384), `prefill-cpu-share` below 0.6 (0.5, 0.4, 0.3), and
  `ple-row-cache` 8388608.

## Benchmarking Caveats

- Ephemeral `/opt/basalt/bin/basalt-bench` runs share `data`/`models` mounts
  and hold GPU VRAM (e.g., 85.0 GiB); keep the main `basalt` (`aibox-ai`)
  container stopped until finished to avoid crash-loops with `no device memory`
  / `no VRAM for an 8-bit copy`.
- Back-to-back runs on the 70 W SFF GPU show ~3-5.5% heat-soak drift (idle
  climbs ~35 C -> ~62.7-66 C); validate tuning with thermally matched A/B
  runs.
