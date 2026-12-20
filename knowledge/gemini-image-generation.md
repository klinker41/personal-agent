---
topic: gemini-image-generation
category: knowledge
tags: [knowledge, gemini-image-generation]
updated_at: 2026-12-20T07:01:26.813695+00:00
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
