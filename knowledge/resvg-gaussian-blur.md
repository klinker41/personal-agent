---
topic: resvg-gaussian-blur
category: knowledge
tags: [knowledge, resvg-gaussian-blur]
updated_at: 2026-12-29T07:01:24.812401+00:00
confidence: 0.95
---

# Knowledge: Resvg-Gaussian-Blur

- Applying <feGaussianBlur> to a full-canvas background in @resvg/resvg-js takes
~1.4-1.5s/frame regardless of blur radius, compared to ~25ms/frame at 720p and
~47ms/frame at 1080p without it. Prefer an atmospheric veil overlay or
cached/composited DOF plate instead of per-frame full-canvas SVG blur.
