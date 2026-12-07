---
topic: gemini-text-generation
category: knowledge
tags: [knowledge, gemini-text-generation]
updated_at: 2026-12-07T07:02:32.416365+00:00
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

- When enabling Google Search grounding via tools: [{ google_search: {} }], omit
thinkingConfig and responseMimeType for compatibility, and fall back to an
ungrounded call with responseMimeType: 'application/json' if an HTTP 400 is
returned.
- Search-grounded responses expose webSearchQueries and groundingChunks[].web
metadata and may inject numeric citations ([1]) or markdown links that should be
sanitized when patching dialogue while preserving inline bracketed cues like
[laughs].
