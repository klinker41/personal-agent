---
topic: ffmpeg-audio-mixing
category: knowledge
tags: [knowledge, ffmpeg-audio-mixing]
updated_at: 2026-12-03T07:03:36.961508+00:00
confidence: 0.95
---

# Knowledge: Ffmpeg-Audio-Mixing

- Pre-padding individual audio span WAVs on disk to full timeline duration
causes `O(spans * timeline_duration)` uncompressed disk bloat (e.g., ~68 GiB for
a 78-minute multi-scene movie); render spans at their natural duration instead
and apply `adelay` plus bus-level `apad`/`atrim` in-memory within FFmpeg's
filtergraph.

- Padding individual per-span temporary WAVs to the full timeline duration
causes quadratic O(N^2) temporary disk usage across long multi-scene mixes;
keeping per-span temp WAVs unpadded until stem combination and deleting them per
stem preserves bit-for-bit identical PCM output while reducing peak temp disk
usage to linear O(N) (e.g., 66.74 GiB down to 3.07 GiB across 73 scenes).

- FFmpeg's `volumedetect` filter can be parsed programmatically across rendered
scene and stitched movie streams to automatically catch silent audio tracks,
clipping, and cross-scene loudness jumps (e.g., >6 dB scene-to-scene deltas)
before publishing.

- Feeding branches of FFmpeg's `asplit` into chained `acrossfade` filters does
not concatenate copies—it crossfades the same upstream stream against itself and
subtracts `xfade` seconds per iteration, collapsing multi-copy loops (e.g., 8+
copies) to 0 samples so downstream `apad` fills the span with `-91 dB` digital
silence.
- Looping short ambience or music stems over long spans reliably in FFmpeg
requires an O(1) equal-power (`qsin`) crossfade tile loop, with a direct `aloop`
fallback for ultra-short inputs too brief for a crossfade window.
- FFmpeg `silencedetect` and `volumedetect` reliably surface collapsed ambience
beds and dead-silence dropouts in rendered audio mixes.

- Large FFmpeg `-filter_complex` graphs (such as mixing hundreds of audio SFX
cues into a master bus) can exceed Linux process argument limits and fail with
`E2BIG`; spill `-filter_complex` strings over ~32 KiB into a temporary file
passed via `-filter_complex_script` and clean up the file afterward.
