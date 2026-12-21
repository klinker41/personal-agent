---
topic: gemini-image-generation
category: knowledge
tags: [knowledge, gemini-image-generation]
updated_at: 2026-12-21T07:02:36.692465+00:00
confidence: 0.95
---

# Knowledge: Gemini-Image-Generation

- Newer Gemini image generation models moved from the older gemini-*-pro-image
naming scheme (e.g., gemini-3-pro-image / 'Nano Banana Pro') to
gemini-nano-banana-* IDs (e.g., gemini-nano-banana-2.1, gemini-nano-banana-3),
exposed via generateContent, countTokens, and batchGenerateContent in the Gemini
REST API and Antigravity catalogs.

- Passing unlabeled reference images alongside a style reference causes Nano
Banana to treat preceding-panel images as an image-to-image edit base,
preserving room layout, camera angle, and pose while only tweaking minor
details.

- When passing character-continuity reference images or turnaround sheets
(*_sheet.png) to image generation, append an explicit continuity clause
instructing the model to keep character likeness only and avoid reproducing
turnaround grids, labels, or near-duplicate compositions.
