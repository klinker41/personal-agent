---
topic: strata-container-config
category: knowledge
tags: [knowledge, strata-container-config]
updated_at: 2026-12-23T07:01:03.986781+00:00
compacted_at: 2026-12-17T07:34:00.160216+00:00
compacted_bullets: 13
compacted_chars: 3020
confidence: 0.95
---

# Knowledge: Strata-Container-Config

## Image, Lifecycle, and Source Builds

- `ghcr.io/niko1221/strata:latest-cuda13` (0.2.27+) natively bundles the Qwen4
  engine (`FAMILY=qwen4-35b-a3b`), deprecates `REINSTALL=1`, and should use
  `stop_grace_period: 120s` for clean shutdowns.
- In pre-0.2.27 images, `REINSTALL=1` forces `docker-entrypoint.sh` to
  regenerate `/data/config/strata-<family>-<model>.json` on startup so updated
  env vars (`CONTEXT`, `KV`) overwrite stale persisted configs without
  re-downloading models or packs.
- Source builds (`Niko1221/Strata`) moved their Dockerfile to
  `tools/docker/Dockerfile.src` and require
  `--build-arg STRATA_COMMIT=$(git rev-parse HEAD)` because `.git` is excluded
  from the build context.
- Custom `jklinker/strata-no-vision-ada` builds pass
  `--build-arg CUDA_ARCHITECTURES=89` (Ada/RTX 40) and
  `--build-arg BUILD_VISION=0`.

## Model Selection

- **Qwen4-35B-A3B on 16 GB GPUs**: The `.strata` Balanced build
  (`strata-q4-lite`) lacks adaptive VRAM expert caching
  (`Niko1221/Strata#7953`) and drops to ~10-18 tok/s when experts spill to RAM.
  Use Unsloth's GGUF (`MODEL=UD-IQ4_XS`) with `KV=int8` instead; it routes
  through the `strata` binary with adaptive caching and MTP, preserving high
  decode speed and quality (97.05% BF16 top-1) within 16 GB VRAM + 32 GB RAM at
  128K context.
- **Qwen3.8-Flash-Next Coder**: `FAMILY=coder`, `MODEL=IQ1_M`,
  `CONTEXT=131072`, `KV=k8v4` runs in low-RAM hybrid mode (~13 GB system RAM,
  ~43% of experts offloaded to GPU) on a 32 GB RAM host.

## Footprint and Hardware Performance (`UD-IQ4_XS`, 128K `int8` KV)

- **Total GPU footprint**: ~20.5-21.5 GiB (16.25 GiB experts + dense + MTP +
  128K `int8` KV).
- **16 GB RTX 2000 Ada (50 W)**: Adaptive cache holds ~64.1% of experts
  (6,565 / 10,240) in VRAM, reaching 82-88 tok/s decode (MTP `spec=3`) at
  ~21.9 GiB system RAM RSS.
- **Steady-state flags**: Serving with `--expert-cache auto`
  `--max-context 131072 --kv-resident 32768` uses ~22.85 GiB system RAM and
  ~15.4 GiB VRAM.
- **24 GB GPU (e.g., RTX PRO 4000 SFF Blackwell, 70 W, 432 GB/s GDDR7,
  `sm_120`)**: Fits 100% of experts in VRAM with zero PCIe spilling, cutting
  system RAM RSS to ~2-4 GiB and yielding an estimated ~135-165 tok/s decode
  (MTP `spec=3`) and ~2,000-3,500 tok/s prefill.

## Runtime Behavior and Failure Modes

- **Host OOM kills**: If the Linux OOM killer terminates `strata-host`, the
  container stays running while `/health` reports `"loaded": false` and VRAM
  drops; restarting the container reloads the model cleanly.
- **Context truncation and KV thrashing**: With a 128K window (while
  Antigravity expects 256K), KV cache hits drop to zero past ~58k tokens;
  Strata accepts prompts up to at least 91k tokens without failing, silently
  truncating/rotating and forcing full re-prefill every turn.
- **Concurrent subagents**: Spawning a subagent while continuing parent work
  interleaves prefill requests on Strata's shared cache, causing cache
  thrashing.

- When no GPU is visible to the host (e.g., after loading an incompatible NVIDIA
driver), the strata container (ghcr.io/niko1221/strata:latest-cuda13)
crash-loops with exit code 3 (Restarting (3)).
