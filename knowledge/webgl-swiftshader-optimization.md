---
topic: webgl-swiftshader-optimization
category: knowledge
tags: [knowledge, webgl-swiftshader-optimization]
updated_at: 2026-12-20T07:01:22.286122+00:00
confidence: 0.95
---

# Knowledge: Webgl-Swiftshader-Optimization

- For WebGL2 software rendering on CPU SwiftShader in headless Chromium, major
speedups (>2x, ~5 fps at 720p/1080p) come from skipping redundant
`gl.texImage2D` uploads on unchanged planes via a `dirty` flag, caching
`gl.getUniformLocation()` lookups, running soft atmospheric passes (FBM sky,
volumetric god-rays) at half-resolution with linear upscaling, using an 8-tap
early-out bokeh DOF kernel (discarding pixels where `maxA < 0.004`), and
batching CDP calls with double-buffered HTTP frame streaming.
- When running multiple concurrent headless Chromium render workers, serialize
one-time browser binary extraction to avoid race conditions.

- Avoid running parallel headless Chromium SwiftShader workers
(`--concurrency > 1`) during 1080p video rendering because it causes excessive
CPU heat; use sequential rendering (`--concurrency 1`).
- After cancelling a parallel SwiftShader render, terminate any orphaned
headless Chromium workers and clear the stale render lock file before resuming
with `--concurrency 1 --skip-existing`.

- In CPU-only Chromium containers using SwiftShader, omitting
--disable-accelerated-2d-canvas and { willReadFrequently: true } on 2D canvases
causes implicit SwiftShader CPU Vulkan readbacks, burning ~4.6x more CPU across
all cores (99.9 ms/f vs 38.5 ms/f at 1080p).
- Replacing per-pixel procedural fragment shader loops (e.g., paper stain
calculations) with a pre-baked low-res texture (512x288) keyed by full geometry
signature (coordinates + radii) and adding a fast interior path eliminates heavy
SwiftShader shader cost (~24.3 ms/frame saved).
- When computing per-worker taskset CPU ranges dynamically, guard totalCpus > 1
and wrap/clamp start and end (start = (workerIdx * perWorker) % totalCpus; end =
Math.min(totalCpus - 1, start + perWorker - 1)) to prevent inverted ranges.
