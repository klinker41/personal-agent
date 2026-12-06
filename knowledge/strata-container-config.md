---
topic: strata-container-config
category: knowledge
tags: [knowledge, strata-container-config]
updated_at: 2026-12-06T07:04:10.314766+00:00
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
