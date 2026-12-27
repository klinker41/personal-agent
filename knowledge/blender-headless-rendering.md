---
topic: blender-headless-rendering
category: knowledge
tags: [knowledge, blender-headless-rendering]
updated_at: 2026-12-27T07:32:29.832361+00:00
compacted_at: 2026-12-27T07:32:29.832361+00:00
compacted_bullets: 15
compacted_chars: 3013
confidence: 0.95
---

# Knowledge: Blender-Headless-Rendering

## Scene Authoring & Rigging

- Replace slow `bpy.ops` loops with direct `bmesh` geometry and mesh
  instancing; drops headless `bpy` 5.x scene setup from >2 min to ~2 s.
- Import `bpy` before `bmesh` in modules optionally importable outside
  Blender; importing `bmesh` first breaks standalone imports.
- Never call `bk.reset_scene()` inside character or prop builders (e.g.,
  `make_carl()`), as it wipes existing scene lights and stage setup.
- On MPFB2 rigs, elbow rotations bend on `±Z` rather than `X` so arms wrap
  inward across the chest instead of flaring out; verify bone axes in Blender
  when keying poses.
- Prefer continuous MPFB2 manifold garments over discontinuous layered meshes
  to avoid shoulder seams, angular shoulder cones, and bust clipping.
- `Outfit-Bold.ttf` lacks Unicode alien glyphs and renders tofu boxes; draw
  custom geometric glyphs for stylized alien/runic HUD overlays.

## Container & Runtime Setup

- For Dockerized headless `bpy` 5.x with NVIDIA GPU Cycles, use
  `python:3.13-slim-bookworm` with the 18 X11/OpenGL runtime libs, set
  `NVIDIA_DRIVER_CAPABILITIES=compute,utility,graphics`, and mount a persistent
  `/cache/optix` (`optix7cache.db`) volume to skip kernel recompilation (cold
  1.1 s vs warm ~0.56–0.62 s at 1280×720 14 spp on RTX PRO 4000 Blackwell).
- If Blender's Python build lacks X11 libs in a container with an empty package
  index, build a private index in an isolated scratch dir and unpack official
  Ubuntu `.deb` packages there to avoid system-wide changes.

## Hardware & Cycles Performance

- RTX PRO 4000 Blackwell OptiX Cycles benchmarks: ~2.38 s/frame (1080p 24 spp),
  ~0.95 s/frame (1080p 18 spp), and ~0.60 s/frame (720p 16 spp, upscaled to
  1080p via Lanczos + UnsharpMask).
- On Intel Core Ultra 7 265K, the 4-Xe-core iGPU is slower than the 20 CPU
  cores for Cycles path tracing; `/dev/dri` (EGL/Vulkan) only helps EEVEE Next
  rasterization or QSV/VAAPI encoding.
- Combine `FAST` OpenImageDenoise (OIDN) prefiltering with adaptive Cycles
  sampling and tuned volume stepping for large speedups with minimal quality
  loss.
- For thermal-constrained full animation renders, run one `nice -n 15` worker
  capped at 6 threads (~30% CPU) at `960×540` / 9 spp with adaptive sampling
  and OIDN, then upscale/sharpen to `1920×1080` with native 1080p titles and
  grain during final encoding to preserve smooth 24 fps motion.

## Pipelines, Caching & Testing

- Never buffer large remote render tarballs (e.g., 2,720-frame 1080p
  `result.tar`) via `tarRes.arrayBuffer()`, which throws
  `RangeError: Out of memory`; stream `tarRes.body` directly to disk with
  `pipeline(Readable.fromWeb(...))` for O(1) memory usage.
- Re-running a Blender scene render without clearing `frames/` reuses cached
  frames; delete `scenes/<scene>/frames` to force a fresh render.
- `blender-3d.test.ts` e2e tests block on the active render lock during a
  remote GPU render; re-run them once the render finishes.
