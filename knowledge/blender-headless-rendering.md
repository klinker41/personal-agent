---
topic: blender-headless-rendering
category: knowledge
tags: [knowledge, blender-headless-rendering]
updated_at: 2026-12-25T07:33:57.108034+00:00
compacted_at: 2026-12-25T07:33:57.108034+00:00
compacted_bullets: 11
compacted_chars: 2560
confidence: 0.95
---

# Knowledge: Blender-Headless-Rendering

## Scene Authoring & Imports

- Replace slow `bpy.ops` loops with direct `bmesh` geometry and mesh
  instancing; in headless `bpy` 5.x scripts this drops scene setup time from
  >2 minutes to ~2 seconds.
- Import `bpy` before `bmesh` in modules meant to be optionally importable
  outside Blender; importing `bmesh` first breaks standalone imports.
- Never call `bk.reset_scene()` inside character or prop builder functions
  (e.g., `make_carl()`), as it wipes existing scene lights and stage setup.

## Container & Runtime Setup

- For Dockerized headless `bpy` 5.x with NVIDIA GPU Cycles rendering, use
  `python:3.13-slim-bookworm` with the 18 X11/OpenGL runtime libs, set
  `NVIDIA_DRIVER_CAPABILITIES=compute,utility,graphics`, and mount a persistent
  cache volume at `/cache/optix` (`optix7cache.db`) to avoid kernel
  recompilation (cold 1.1s vs warm ~0.56-0.62s at 1280x720 14 spp on RTX PRO
  4000 Blackwell).
- If Blender's Python build lacks X11 libs in a container with an empty package
  index, build a private index in an isolated scratch directory and unpack
  official Ubuntu `.deb` packages there to avoid system-wide changes.

## Hardware & Cycles Performance

- Remote RTX PRO 4000 Blackwell OptiX Cycles benchmarks: ~2.38s/frame at native
  1080p 24 spp, ~0.95s/frame at native 1080p 18 spp, and ~0.60s/frame at 720p
  16 spp (upscaled to 1080p via Lanczos + UnsharpMask).
- On Intel Core Ultra 7 265K, the 4-Xe-core iGPU is slower than the 20 CPU
  cores for Cycles path tracing; `/dev/dri` (EGL/Vulkan) acceleration only
  helps EEVEE Next rasterization or QSV/VAAPI encoding.
- Combine `FAST` OpenImageDenoise (OIDN) prefiltering with adaptive Cycles
  sampling and tuned volume stepping for a large render speedup with minimal
  visible quality loss.
- For thermal-constrained full animation renders, run one `nice -n 15` worker
  capped at 6 threads (~30% CPU) at `960×540` / 9 spp with adaptive sampling
  and OIDN, then upscale/sharpen to `1920×1080` with native 1080p titles and
  grain during final encoding to keep smooth 24 fps motion and low thermals.

## Remote Tarballs & Testing

- Never buffer large remote render tarballs (e.g., 2,720-frame 1080p
  `result.tar`) via `tarRes.arrayBuffer()`, which throws
  `RangeError: Out of memory`; stream `tarRes.body` directly to disk using
  `pipeline(Readable.fromWeb(...))` for O(1) memory usage.
- `blender-3d.test.ts` end-to-end tests block on the active render lock while a
  remote GPU render runs; re-run them once the render finishes.
