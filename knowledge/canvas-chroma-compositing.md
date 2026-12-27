---
topic: canvas-chroma-compositing
category: knowledge
tags: [knowledge, canvas-chroma-compositing]
updated_at: 2026-12-27T07:01:51.638664+00:00
confidence: 0.95
---

# Knowledge: Canvas-Chroma-Compositing

- Pass fixed design-space dimensions (`DESIGN_W`, `DESIGN_H`) rather than raw
canvas dimensions (`w`, `h`) to VFX and snow/debris draw helpers to prevent
double-scaling when rendering non-1080p previews.
- Implement true chromatic aberration red/cyan ghost tinting via multiplied
tinting on a reusable scratch canvas (`getScratchCanvas`) rather than allocating
per-frame canvases.
- When delegating visual rendering implementation to `flash_lite` subagents,
keep visual inspection of contact sheets and frames on the parent agent because
`flash_lite` subagents do not support vision.

- Avoid redundant in-scene opening `fadeBlack` when stitching already applies
`transition_in`, because `render_canvas_scene.ts` requires frame 0 to be
non-uniform.
