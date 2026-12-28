---
topic: basalt-container-config
category: knowledge
tags: [knowledge, basalt-container-config]
updated_at: 2026-12-28T07:01:11.401872+00:00
compacted_at: 2026-12-26T07:36:03.857900+00:00
compacted_bullets: 40
compacted_chars: 8213
confidence: 0.95
---

# Knowledge: Basalt-Container-Config

## Image, Runtime & Host

- Basalt (`jesdga95/basalt` `v0.11.0`, commit `238c36651b`, image
  `jklinker/basalt:latest`) supports `--build-arg BASALT_MODELS=qwen4exp` to
  target specific model families.
- Requires CUDA 13.4.3+; NVIDIA driver `620.85.02` / CUDA 13.5 satisfies this
  and avoids the 615.x looping bug.
- Host `unraid-aibox` (`192.168.1.57`): i5-14500 (65 W), RTX PRO 4000 Blackwell
  SFF (24 GiB VRAM @ 70 W), 94 GiB DDR5 @ 5600 MT/s, 0 B swap, no container
  memory limit.
- Mounts: `/mnt/u2-pool/ai/basalt/data/basalt_config.json` ->
  `/data/basalt_config.json`, and `/mnt/u2-pool/ai/basalt/models`.

## Config, Multi-Model & Endpoints

- Single-GPU v2 `basalt_config.json` supports automatic on-demand switching
  across `models` entries (one model loaded at a time; `max-loaded-models > 1`
  applies only across multiple GPUs). Dense models (e.g., `museglimmer`) skip
  `resident-experts` cleanly alongside MoE models.
- Startup validates all models (`python3 -m serve.config_check
  /data/basalt_config.json`), advertises them on `/v1/models`, and preloads
  `models[0]` (or none with `server.lazy: true`). During swaps, in-flight turns
  finish, RAM caches flush to disk (if `conversation-cache-disk-mib` is set),
  SSE sends 10s keep-alive comments (no 503), and `/health` stays 200 OK.
- Per-model isolation: give each model its own `conversation-cache-dir` (owned
  by `1000:1000`) and `expert-profile-save` (e.g.,
  `/data/conversation-cache-qwen4-35b`, `/data/learned-qwen4-35b.prof`), keep
  rollback configs (e.g.,
  `/mnt/u2-pool/ai/basalt/data/basalt_config_qwen3_8_flash_next.json`), and
  restart `basalt` via Komodo after validating.
- Vision has no compile-time disable flag; defaults to `"vision": "off"` (0
  VRAM/RAM). `"vision": "dynamic"` keeps weights in pinned RAM and borrows
  expert-cache slots only during encoding.
- `--api-key` is CLI-only (via `${BASALT_API_KEY}` in compose) and locks the
  web console (Console, Requests, Chat drawer with Thinking toggle and Salty
  assistant, Benchmark, Share card, detail tabs).
- Endpoints:
  - `GET /health` (unauthenticated): `status`, `max_context`, `model`,
    `images`, `api_key`, `loaded`, `loading`, `service`.
  - `GET /props`: `n_ctx: 262144`, `n_predict: -1` (no fixed output cap;
    bounded by remaining context, `max_tokens`, or `--fit-max-tokens`).
  - `GET /v1/models`: omits max output tokens; emits `id`, `context_length`,
    `reasoning` (`supported_efforts`, `default_effort`), and `parent` on
    adapters for client-side folding.
- Requests route strictly by `model` name (`serve/router.py`). Per-model
  `"alias"` enables A/B tests against `TIER_MODEL_FLASH_LITE` without
  restarting `antigravity`. Child subagents spawned via `ConversationService`
  inherit the exact custom model ID (e.g., `custom-openai-Qwen4-35B-A3B-xhigh`).

## LoRA & Adapters

- Adapters share the loaded engine with zero swaps and no compute penalty on
  plain requests if they fit in VRAM without spilling experts; mixed traffic
  alternates batches.
- Each adapter needs its own `"alias"` referencing an explicit base `"alias"`
  via `"base"` (`adapters.base_of_entry()`). Startup strictly validates every
  tensor (on Qwen 4: attention/DeltaNet, shared expert, routed `down_proj`,
  head, embeddings) and halts on unsupported tensors.
- Live setup: `OpenUncensored/Qwen4-35B-A3B-Uncensored-LoRA` (rank 2, FP32, 132
  MiB, Apache 2.0, layers 8-33) at
  `/mnt/u2-pool/ai/basalt/models/Qwen4-35B-A3B-Uncensored-LoRA/` registered as
  `Qwen4-35B-A3B-abliterated` on `Qwen4-35B-A3B` (`reasoning-effort: "xhigh"`,
  `thinking-max-codeblocks: 6`, `answer-room: 4096`). Loads in 9.5 s (36.5 GiB:
  `cuda0=19.1 GiB`, `ram=17.4 GiB`, `kv=0.1/11.9 GiB elastic`, `slots=4`), no
  VRAM spill.

## Models & Resource Footprint

- **Qwen 4 35B (`jesdga/Qwen4-35B-A3B-Basalt`)**:
  - Native since `v0.10.0` (`BASALT_MODELS=qwen4exp`). `NVFP4.basalt` is 34.4
    GB (`MXFP8` is 61.9 GB with more RAM spill).
  - `supported_efforts`: `["xhigh", "high", "low", "none"]` (no `medium`);
    `Qwen4ChatEncoder` (`serve/models/qwen4_encoding.py`) rejects values
    outside `("xhigh", "high", "low", "off")`.
  - At `ctx=262144`, `kv=int8`, `slots=2`: loads in 10.2 s (~33.8-36.5 GiB:
    `cuda0=19.1 GiB`, `ram=14.7-17.4 GiB`); all 10,240 experts fit in VRAM at
    idle (~238.5 t/s smoke, 178 t/s @ 100k ctx).
  - Tuned parallel-subagent config: `max-context: 262144`, `vision: off`,
    `kv: int8`, `vram-reserve-mib: 1024`, `max-running: 4` (elastic KV pool
    ceiling 1048576, 11.9 GiB max), `conversation-cache-mib: 32768`,
    `conversation-cache-disk-mib: 32768`, `conversation-cache-slots: 24`,
    `conversation-idle-seconds: 60`, `thinking-max-codeblocks: 6`,
    `answer-room: 4096`.
- **Qwen3.8-Flash-Next (`Qwen3.8-FN-NVFP4-DQ6_K.basalt`)**:
  - ~122-123 GiB on disk; Q8_0 n-gram/PLE tables stream from NVMe (`ple-io:
    direct`), 63.3 GiB routed experts span VRAM + DDR5; 36 linear-state + 12
    attention layers.
  - `--kv int8` + indexer keys use ~13.9 KiB/tok (~3.5 GiB @ 256K, ~6.9 GiB @
    512K); elastic KV allocates first 32K (~444 MiB) before borrowing from VRAM
    cache.
  - At `--resident-experts`, `--max-context 262144`, `--kv int8`,
    `--max-running 2`: places 85.0 GiB (`cuda0=21.1 GiB`, `ram=63.9 GiB`,
    `0.0 GiB` SSD), 7.5 GiB elastic KV pool (ceiling 524288). GPU holds 6,454 /
    24,576 experts (~67-86% hit rate), rest pinned in DDR5 (`pcie=0.0%`);
    decode is CPU/DDR5-bandwidth-bound (60.4-67.0% in CPU expert exec).
  - 512K context requires `"rope-scaling": "yarn"` + `"rope-scale": 2` (~0.4%
    top-1 / +0.002 KLD trade-off).
- **Mistral-5-Nano-Preview (`Mistral-5-Nano-Preview-MXFP4.basalt`)**:
  - 95B / 7B active, 55.15 GiB (`59214119810` B, incl. 3.1 GiB vision tower;
    ~52 GiB text).
  - Optimal config: `max-context: 262144` (1.6 GiB KV; 1M native without
    YaRN), `kv: "fp8"` (~6.4 KB/pos + 201 MiB DeltaProduct state/slot),
    `vision: "off"`, `max-running: 2`, `conversation-cache-mib: 24576`,
    `conversation-cache-slots: 16`, `conversation-cache-disk-mib: 32768`.
- **Muse Glimmer 1.5 30B (`Muse-Glimmer-1.5-30B-NVFP4.basalt`)**:
  - From `jesdga/Muse-Glimmer-1.5-Basalt`; `19307681408` B (SHA-256
    `81e22de281e86879333edc91f5a0b1c9e0bbd98c58f9a6da013921260cab385e`).
- **Observed agentic eval throughput**: `Qwen4-35B-A3B-xhigh` 371.5 t/s @ 177k
  ctx; `Muse Glimmer 1.5 30B NVFP4-high` 215 t/s @ 91k ctx;
  `Mistral-5-Nano-Preview MXFP4-high` 178.3 t/s @ 178k ctx (tight 24,008 MiB
  VRAM).

## Memory, Cache & Tuning

- `conversation-cache-mib`: with Qwen3.8-FN @ 262K / 2 slots, `16384` pushed
  RSS to 84+ GiB (95.2% RAM); `8192` leaves ~8 GiB OS headroom against OOM
  (earlier idle eviction, higher switch TTFT, no decode/quality impact).
- Cache hits log as `pp=<total>/<cached>c` (e.g., `110831/110153c` ~1.5 s TTFT
  vs `111687/89100c` ~10.1 s).
- `--conversation-cache-disk-mib` requires explicit `--conversation-cache-dir`
  when running `basalt-bench` outside the Python server. Disk spill survives
  restarts (`pp16384`: 190 ms vs 6,507 ms cold; `pp65536`: 462 ms vs 23,803 ms
  cold).
- `v0.10.0` -> `v0.11.0 (238c36651b)`: load 42 s -> 32 s (-24%), `pp16384`
  +2.9% (2,490.8 -> 2,562.8 t/s), `pp65536` +2.8% (2,721.9 -> 2,798.7 t/s),
  `tg struct` +4.9% (166.3 -> 174.4 t/s); `conv`/`prose` flat.
- Keep stock i5-14500 power/governor (`powersave` / `balance_performance` /
  `hwp_dynamic_boost=0` / `PL1=65 W`). Raising `intel-rapl:0` `PL1` to 125 W
  regressed (-0.7% to -2.5% cold, -1.1% to -1.4% warm A/B); `performance`
  governor/EPP + `hwp_dynamic_boost=1` regressed sharply (`pp16384` -6.5%,
  `pp65536` -4.6%, `tg struct` -11.6%, `tg prose` -12.4%).
- No `basalt-bench` gain over defaults: `vram-reserve-mib` < 1024 (700, 384),
  `prefill-cpu-share` < 0.6 (0.5, 0.4, 0.3), `ple-row-cache` 8388608.
- Benchmarking caveats: stop `basalt` (`aibox-ai`) before ephemeral
  `/opt/basalt/bin/basalt-bench` runs (shared mounts/VRAM cause `no device
  memory` / `no VRAM for an 8-bit copy`). Back-to-back runs on the 70 W SFF GPU
  show ~3-5.5% heat-soak drift (~35 C -> ~62.7-66 C); use thermally matched A/B
  runs.

- On `unraid-aibox`, Basalt configs and state (`basalt_config*.json`, totals
JSONs, `learned*.prof`, ~248 KB) live under `/mnt/u2-pool/ai/basalt/data/`;
exclude `conversation-cache*`, `.cache/`, and `.nv/` when backing up, and keep
`/mnt/u2-pool/ai/basalt/models` out of config backups.
