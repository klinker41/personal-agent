---
topic: lyria-music-generation
category: knowledge
tags: [knowledge, lyria-music-generation]
updated_at: 2026-12-16T07:01:41.241872+00:00
confidence: 0.95
---

# Knowledge: Lyria-Music-Generation

- Google Lyria 3 Clip (`lyria-3-clip-preview`) produces 30-second 44.1 kHz
  stereo MP3 audio clips via the Google GenAI Interactions API
  (`https://generativelanguage.googleapis.com/v1beta/interactions` or
  `@google/genai`) using the standard `generateContent` method.
- Lyria music models are cataloged alongside Gemini models under the
  `models/lyria-*` prefix in the Google Generative Language / Gemini v1beta
  API catalog (`GET /v1beta/models?pageSize=200`) with specific
  `supportedGenerationMethods`.
- Directional prompt tailoring allows generating cohesive paired tracks
  (e.g., an intro motif with energetic lead-in vs. an outro with reflective
  resolution fading into silence) from a single thematic description.
- When assembling Lyria-generated music with FFmpeg, trimming outro clips
  prematurely cuts off natural resolving chords and musical codas; preserving
  the full 30-second duration with a tail safety fade
  (`atrim=0:30,afade=t=in:ss=0:d=1,afade=t=out:st=27:d=3`) maintains
  musicality while preventing waveform pops or clicks.

- Lyria music models (e.g., `models/lyria-3-clip-preview`) are cataloged under
the Gemini REST API `v1beta/models` endpoint alongside Gemini models.

- lyria-4 is API-compatible with the Gemini Interactions API
(client.interactions.create) and returns 48 kHz 192 kbps stereo MP3 by default
(up from 44.1 kHz on lyria-3-clip-preview).
- Unlike lyria-3-clip-preview (fixed 30-second clips), lyria-4 has no short-clip
mode; it generates full-length tracks (~45 seconds up to 5 minutes) using a
compositional song plan ("thinking": true) and costs ~2.5x more for short
intro/outro bumper use cases.
