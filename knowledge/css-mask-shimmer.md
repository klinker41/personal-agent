---
topic: css-mask-shimmer
category: knowledge
tags: [knowledge, css-mask-shimmer]
updated_at: 2026-12-05T07:01:47.396668+00:00
confidence: 0.95
---

# Knowledge: Css-Mask-Shimmer

- Counter-translating shimmer mask animations (e.g., translating a 400%-wide
masked parent by `-50%` while counter-translating child text by `+50%`) can
desync in browser compositors and cause visible text sliding; flattening nested
wrappers with `display: contents !important`, `animation: none !important`, and
`transform: none !important` and animating `-webkit-mask-position` /
`mask-position` directly on the root element avoids the drift.
- Keep base `mask-position` / `-webkit-mask-position` declarations
non-`!important` when animating them with `@keyframes`, since `!important` base
declarations override keyframe animations in the CSS cascade.
