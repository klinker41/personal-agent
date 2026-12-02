---
topic: gemini-text-generation
category: knowledge
tags: [knowledge, gemini-text-generation]
updated_at: 2026-12-02T07:02:14.125288+00:00
confidence: 0.95
---

# Knowledge: Gemini-Text-Generation

- For gemini-4-neon (v1beta generateContent), omitting
thinkingConfig.thinkingLevel defaults to 'high'. Supported thinking levels are
'low', 'medium', 'high' (default), and 'xhigh'; 'minimal' is not supported and
thinking cannot be fully disabled.
- Pairing responseMimeType: 'application/json' with responseJsonSchema enforces
structured output keys and field enum constraints, preventing key-renaming and
missing-field failures compared to setting responseMimeType alone.
