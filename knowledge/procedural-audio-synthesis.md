---
topic: procedural-audio-synthesis
category: knowledge
tags: [knowledge, procedural-audio-synthesis]
updated_at: 2026-12-19T07:01:22.299353+00:00
confidence: 0.95
---

# Knowledge: Procedural-Audio-Synthesis

- Adding isolated single-sample white-noise impulses (~35/s) to a procedural
fire/hearth ambience bed produces continuous raw digital clicks (~36 clicks/sec)
most audible during dialogue pauses; use a low rate (~3/s) of short, smoothed
envelopes instead.
- To isolate crackle/clicks in a multi-stage audio pipeline, run a click
detector across each stage separately (raw TTS, dialogue track, individual
ambience beds through the real loop/loudness/gain chain, scene mixes, and
decoded final mux).
