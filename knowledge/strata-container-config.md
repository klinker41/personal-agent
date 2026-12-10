---
topic: strata-container-config
category: knowledge
tags: [knowledge, strata-container-config]
updated_at: 2026-12-10T07:02:33.740940+00:00
confidence: 0.95
---

# Knowledge: Strata-Container-Config

- Setting REINSTALL=1 on the Strata container forces docker-entrypoint.sh to
regenerate /data/config/strata-<family>-<model>.json on startup so updated
environment variables (such as CONTEXT and KV) overwrite stale persisted config
files without re-downloading cached models or packs.
- Running Qwen3.8-Flash-Next Coder in Strata with FAMILY=coder, MODEL=IQ1_M,
CONTEXT=131072, and KV=k8v4 operates in low-RAM hybrid mode (~13 GB system RAM
with ~43% of experts offloaded to GPU), fitting comfortably on a 32 GB RAM host.

- Upstream Niko1221/Strata moved its source-build Dockerfile to
tools/docker/Dockerfile.src and requires --build-arg STRATA_COMMIT=$(git
rev-parse HEAD) because .git is excluded from the build context; the
jklinker/strata-no-vision-ada image builds with --build-arg
CUDA_ARCHITECTURES=89 (Ada/RTX 40) and --build-arg BUILD_VISION=0.

- ghcr.io/niko1221/strata:latest-cuda13 (0.2.27+) natively bundles the Qwen4
engine (FAMILY=qwen4-35b-a3b) and deprecates REINSTALL=1; use stop_grace_period:
120s for clean shutdowns.
- On 16 GB NVIDIA GPUs where Qwen4-35B-A3B experts spill to host RAM, Strata's
.strata Balanced build (strata-q4-lite binary) lacks adaptive VRAM expert
caching (Niko1221/Strata#7953) and drops to ~10–18 tok/s. Selecting Unsloth's
GGUF build (MODEL=UD-IQ4_XS) in the same image routes through the strata binary
with adaptive VRAM expert caching and MTP, maintaining high decode speed and
quality (97.05% BF16 top-1) within 16 GB VRAM + 32 GB RAM at 128K context
(KV=int8).

- Qwen4-35B-A3B (UD-IQ4_XS) in Strata has a total GPU footprint of ~20.5-21.5
GiB (16.25 GiB experts + dense + MTP + 128K int8 KV).
- On a 16 GB RTX 2000 Ada (50 W), Strata holds ~64.1% of Qwen4-35B-A3B experts
(6,565 / 10,240) in VRAM via adaptive cache, reaching 82-88 tok/s decode with
MTP spec=3 while consuming ~21.9 GiB system RAM RSS.
- A 24 GB GPU such as the RTX PRO 4000 SFF Blackwell (70 W, 432 GB/s GDDR7,
sm_120) fits 100% of Qwen4-35B-A3B UD-IQ4_XS experts in VRAM with zero PCIe
spilling, lowering Strata system RAM RSS to ~2-4 GiB and yielding an estimated
~135-165 tok/s decode (MTP spec=3) and ~2,000-3,500 tok/s prefill.

- Serving qwen4-35b-a3b/UD-IQ4_XS in strata (latest-cuda13) with --expert-cache
auto --max-context 131072 --kv-resident 32768 uses ~22.85 GiB system RAM and
~15.4 GiB VRAM at steady state.

- When the Linux OOM killer terminates the strata-host process, the strata
Docker container remains running while /health reports "loaded": false and GPU
VRAM drops; restarting the container reloads the model cleanly.
