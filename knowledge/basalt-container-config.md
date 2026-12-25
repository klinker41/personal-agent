---
topic: basalt-container-config
category: knowledge
tags: [knowledge, basalt-container-config]
updated_at: 2026-12-25T07:33:49.785738+00:00
compacted_at: 2026-12-25T07:33:49.785738+00:00
compacted_bullets: 27
compacted_chars: 5785
confidence: 0.95
---

# Knowledge: Basalt-Container-Config

## Image, Runtime & Host

- Basalt (`jesdga95/basalt` `v0.11.0`, commit `238c36651b`; image
  `jklinker/basalt:latest`) supports `--build-arg BASALT_MODELS=qwen4exp` to
  target specific model families.
- Requires CUDA 13.4.3+; NVIDIA driver `620.85.02` / CUDA 13.5 satisfies this
  and avoids the 615.x looping bug.
- Runs on `unraid-aibox` (`192.168.1.57`): 65 W hybrid i5-14500, RTX PRO 4000
  Blackwell SFF 24 GiB VRAM @ 70 W, 94 GiB DDR5 @ 5600 MT/s, 0 B swap, no
  container memory limit.
- Host mounts: `/mnt/u2-pool/ai/basalt/data/basalt_config.json` ->
  `/data/basalt_config.json`, and `/mnt/u2-pool/ai/basalt/models`.

## Config, Auth & Endpoints

- Vision has no compile-time disable flag. Runtime defaults to
  `"vision": "off"` (0 VRAM / 0 RAM); `"vision": "dynamic"` keeps weights in
  pinned RAM and borrows expert-cache slots only during image encoding.
- `--api-key` is CLI-only (via `${BASALT_API_KEY}` in compose). When enabled,
  the web console (Console, Requests, Chat drawer with Thinking toggle and
  Salty assistant, Benchmark, Share card, detail tabs) sits behind a lock
  screen.
- `GET /health` is unauthenticated; returns JSON (`status`, `max_context`,
  `model`, `images`, `api_key`, `loaded`, `loading`, `service`).
- `GET /props` reports `n_ctx: 262144` and `n_predict: -1` (no fixed output
  cap; bounded only by remaining context and per-request `max_tokens` /
  `--fit-max-tokens`). `/v1/models` omits a max output token field.
- Per-model `"alias"` in `basalt_config.json` enables A/B tests against
  `TIER_MODEL_FLASH_LITE` (e.g., aliasing Qwen 4 35B as
  `"Qwen3.8-Flash-Next NVIDIA-NVFP4"`) without restarting `antigravity`.
- When switching models, isolate `conversation-cache-dir` (owned by `1000:1000`)
  and `expert-profile-save` per model (e.g.,
  `/data/conversation-cache-qwen4-35b`, `/data/learned-qwen4-35b.prof`), keep
  rollback configs (e.g.,
  `/mnt/u2-pool/ai/basalt/data/basalt_config_qwen3_8_flash_next.json`), and
  validate changes with `serve.config_check` before restarting `basalt` via
  Komodo.

## Models & Resource Footprint

- **Qwen3.8-Flash-Next (`Qwen3.8-FN-NVFP4-DQ6_K.basalt`)**:
  - ~122-123 GiB on disk; Q8_0 n-gram/PLE tables stream from NVMe
    (`ple-io: direct`), while 63.3 GiB of routed experts span VRAM + DDR5.
  - 36 linear-state + 12 attention layers. `--kv int8` + indexer keys use
    ~13.9 KiB/tok (~3.5 GiB @ 256K, ~6.9 GiB @ 512K); elastic KV allocates the
    first 32K tokens (~444 MiB) at startup before borrowing from VRAM cache.
  - At `--resident-experts`, `--max-context 262144`, `--kv int8`,
    `--max-running 2`: places 85.0 GiB (`cuda0=21.1 GiB`, `ram=63.9 GiB`,
    `0.0 GiB` SSD) with a 7.5 GiB elastic KV pool (2 slots, ceiling 524288).
    GPU holds 6,454 / 24,576 experts (~67-86% hit rate), remaining 63.64 GiB
    pinned in DDR5 (`pcie=0.0%`); decode is CPU/DDR5-bandwidth-bound
    (60.4-67.0% of window in CPU expert execution).
  - Extending 256K -> 512K requires `"rope-scaling": "yarn"` +
    `"rope-scale": 2` on all prompts (~0.4% top-1 / +0.002 KLD trade-off).
- **Qwen 4 35B (`jesdga/Qwen4-35B-A3B-Basalt`)**:
  - Native since `v0.10.0` (`BASALT_MODELS=qwen4exp`). `NVFP4.basalt` is
    34.4 GB (`MXFP8` is 61.9 GB with more RAM spill).
  - At `ctx=262144`, `kv=int8`, `slots=2`: loads in 10.2 s using
    ~33.8-36.5 GiB total (`cuda0=19.1 GiB`, `ram=14.7-17.4 GiB`), fitting all
    10,240 experts in VRAM at idle (~238.5 t/s smoke, 178 t/s @ 100k ctx) with
    far more RAM headroom than Qwen3.8-FN (~63.9 GiB RAM).
  - Tuned parallel-subagent config keeps `max-context: 262144`, `vision: off`,
    `kv: int8`, `vram-reserve-mib: 1024`, `conversation-cache-disk-mib: 32768`;
    sets `max-running: 4` (elastic KV pool ceiling 1048576, 11.9 GiB max),
    `conversation-cache-mib: 32768`, `conversation-cache-slots: 24`,
    `conversation-idle-seconds: 60`, `thinking-max-codeblocks: 6`, and
    `answer-room: 4096`.

## Memory, Cache & Performance Tuning

- `conversation-cache-mib`: with Qwen3.8-FN @ 262K / 2 slots, `16384` pushed
  RSS to 84+ GiB (95.2% RAM); `8192` leaves ~8 GiB OS headroom against OOM
  (evicts idle long threads sooner for higher switch TTFT, no decode/quality
  impact).
- Cache hits log as `pp=<total>/<cached>c` (e.g., `110831/110153c` ~1.5 s TTFT
  vs `111687/89100c` ~10.1 s).
- `--conversation-cache-disk-mib` requires explicit `--conversation-cache-dir`
  (e.g., `/data/conversation-cache`) when running `basalt-bench` outside the
  Python server. Disk spill survives restarts (`pp16384`: 190 ms vs 6,507 ms
  cold; `pp65536`: 462 ms vs 23,803 ms cold).
- `v0.10.0` -> `v0.11.0 (238c36651b)`: load 42 s -> 32 s (-24%), `pp16384`
  +2.9% (2,490.8 -> 2,562.8 t/s), `pp65536` +2.8% (2,721.9 -> 2,798.7 t/s),
  `tg struct` +4.9% (166.3 -> 174.4 t/s); `conv`/`prose` flat.
- Keep stock i5-14500 power/governor (`powersave` / `balance_performance` /
  `hwp_dynamic_boost=0` / `PL1=65 W`). Raising `intel-rapl:0` `PL1` to 125 W
  regressed (-0.7% to -2.5% cold; -1.1% to -1.4% warm A/B); `performance`
  governor/EPP + `hwp_dynamic_boost=1` regressed sharply (`pp16384` -6.5%,
  `pp65536` -4.6%, `tg struct` -11.6%, `tg prose` -12.4%).
- No gain over defaults in `basalt-bench`: `vram-reserve-mib` < 1024 (700,
  384), `prefill-cpu-share` < 0.6 (0.5, 0.4, 0.3), and `ple-row-cache` 8388608.

## Benchmarking Caveats

- Ephemeral `/opt/basalt/bin/basalt-bench` runs share `data`/`models` mounts
  and hold GPU VRAM (e.g., 85.0 GiB); stop the main `basalt` (`aibox-ai`)
  container first to avoid crash-loops (`no device memory` /
  `no VRAM for an 8-bit copy`).
- Back-to-back runs on the 70 W SFF GPU show ~3-5.5% heat-soak drift (idle
  ~35 C -> ~62.7-66 C); validate tuning with thermally matched A/B runs.
