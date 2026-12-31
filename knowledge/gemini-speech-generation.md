---
topic: gemini-speech-generation
category: knowledge
tags: [knowledge, gemini-speech-generation]
updated_at: 2026-12-31T07:01:20.512014+00:00
compacted_at: 2026-12-29T07:32:25.319808+00:00
compacted_bullets: 17
compacted_chars: 4731
confidence: 0.95
---

# Knowledge: Gemini Speech Generation

## Endpoints & Audio Format

- **Interactions API (`POST /v1beta/interactions`)**: Generates speech via
  `response_format: { type: 'audio' }` with optional `speech_metadata` style
  annotations. Returns base64 audio in the last model output step as 24kHz
  16-bit mono WAV or headerless little-endian L16 PCM (`audio/l16`).
- **No Chaining**: `previous_interaction_id` chaining is unsupported for
  audio-out turns on `gemini-3.8-flash-tts` (returns HTTP 400: "Audio input
  modality is not enabled for this model").
- **Browser Playback**: Wrap raw PCM in-memory with standard RIFF/WAVE headers
  for direct HTML5 `<audio>` playback without spawning FFmpeg.
- **Voice Design (`POST /v1beta/voices`)**: Creates custom voices via
  `{ store: true, voice: { model, type: 'prompted', prompted: { input:
  description } } }`, returning a `voice_id` and base64 `sample_audio`.
- **Voice Listing (`GET /v1beta/voices`)**: Lists available voices (including
  custom `prompted` ones); supports offline cataloging via `page_size=100` with
  `page_token`/`next_page_token` (or `nextPageToken`) pagination.

## Voices, Quotas & Errors

- **Prebuilt Catalog**: ~2,150 voices—30 classic names (e.g., Aoede, Umbriel,
  Puck, Charon, Kore, Fenrir, Zephyr) plus ~2,120 extended IDs matching
  `^[a-z0-9]+(?:-[a-z0-9]+)+$` (e.g., `en-gb-advisor-10`, `en-us-arlo`). Use 0
  quota slots and never expire.
- **Custom Voice Quota (HTTP 429)**: Hard cap of 200 designed voices per GCP
  project. Exceeding it returns `RESOURCE_EXHAUSTED` (`'Project has reached the
  maximum number of voices (200)'`) until unused voices are deleted via
  `VoicesService.DeleteVoice` (`DELETE`, HTTP 200).
- **Spending Cap (HTTP 429)**: `too_many_requests` mentioning "temporarily
  rate-limited to prevent exceeding its monthly spending cap" is an upstream
  project cap, not a transient RPM limit; container restarts will not clear it.
- **Missing Voices (HTTP 404)**: Deleted, inaccessible, or intermittently
  missing `voice_...` IDs (including during long batch runs) return `not_found`
  (`"The voice was not found or the caller does not have permission to access
  it."`). Fail fast instead of retrying the `voice_id`, and regenerate from the
  base prompt.
- **Multi-Speaker Casting & Fallback**: Track speaker profiles and prioritize
  unused prebuilt voices for diversity. On quota-exhaustion fallback, verify
  gender/character fit (e.g., `Charon` over `Zephyr` for male speakers).

## Style Prompting & Voice Consistency

- **Concise Delivery Cues (`gemini-3.8-flash-tts`)**: Long director-note strings
  are the primary cause of voice drift, even with a fixed `voice_id`. Keep
  `speech_metadata.style` to 0–5 words of pure vocal-delivery cues; omit visual
  blocking, character names, trait overrides, and full `default_style` persona
  prepends.
- **Pitch Breaks on Intense Lines**: Baseline voice stability is strong
  (100–121 Hz median, p90/p10 = 1.21x), but intense cues (`fierce`, `urgent`,
  `desperate`, `commanding`) plus `!` or ALL-CAPS push deep voices (70–95 Hz)
  an octave+ higher (>=150 Hz) on 24%–45% of lines vs 0%–1.1% calm. Avoid
  high-pitch triggers (`shouting`, `yell`, `roaring`, `startled`); substitute
  low-register cues (`fierce, urgent`, `desperate, urgent`, `furious,
  gravelly`).
- **Anchoring & Retry QA**: Prepend a brief per-speaker `style_anchor` (vocal
  register and/or accent, e.g., `"British, ..."` for `en-GB` on quiet,
  emotional, or urgent lines to prevent General American drift). Detect
  acoustic outliers against the voice's API `sample_audio` baseline and
  auto-retry (softening punctuation/ALL-CAPS on retry 2) to eliminate octave
  jumps and restore accents without altering subtitles.
- **Temperature**: Lowering temperature alone (e.g., 0.4) does not prevent
  voice breaks on unanchored intense styles and stretches audio duration by
  ~20%. Keep default temperature globally; allow per-profile overrides only as
  needed.

## Safety, Artifacts & Post-Processing

- **No Selective Censoring (`gemini-3.8-flash-tts`)**: Never blanks, bleeps, or
  mutes profanity; hitting a safety boundary rejects the entire request.
- **Prosody Artifacts & QA**: Intense acting directions can cause long dramatic
  pauses or aspirated/swallowed initial consonants that sound like dropped or
  censored words; audio QA may reject attempts as unintelligible or truncated
  and trigger a retry.
- **Offline Pacing Equalization**: Pitch-preserving `ffmpeg` `atempo`,
  non-destructive internal pause compression, and adaptive per-line
  `target_wps` equalization (e.g., `target_wps: 2.85`, cap `1.28`) align
  slower character voices with the cast without re-synthesizing TTS audio.

- For male villain voices (e.g., Voldemort), anchor gender and register
explicitly (e.g., `Charon` base voice with an explicitly male baritone prompt)
and verify fundamental frequency (`f0`, e.g. ~72–82 Hz) acoustically to prevent
feminine voice drift.
