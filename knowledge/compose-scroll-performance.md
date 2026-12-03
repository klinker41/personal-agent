---
topic: compose-scroll-performance
category: knowledge
tags: [knowledge, compose-scroll-performance]
updated_at: 2026-12-03T07:03:02.905560+00:00
confidence: 0.95
---

# Knowledge: Compose-Scroll-Performance

- Replacing Material 3 Card with a lightweight container using explicit Material
3 `ripple()` (`indication = ripple(), interactionSource =
null`) and `.background(containerColor, shape).clip(shape)` preserves phone
touch ripple and focus StateLayer behavior while removing extra
Surface/Column/elevation layers and redundant focus-scale indication wrappers.
- Replacing per-card Row/Text/Icon Compose subtrees with a single leaf `Layout`
+ `drawBehind` using a hoisted `TextMeasurer` (with a 256-entry cache), hoisted
vector painters, and a `SemanticsModifierNode` (to invalidate accessibility
descriptions without recomposing) significantly reduces recomposition,
applyChanges, and text measurement overhead during rapid grid scrolling.
