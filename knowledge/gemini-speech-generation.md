---
topic: gemini-speech-generation
category: knowledge
tags: [knowledge, gemini-speech-generation]
updated_at: 2026-12-05T07:55:17.917527+00:00
compacted_at: 2026-12-05T07:55:17.917527+00:00
compacted_bullets: 11
confidence: 0.95
---

# Knowledge: Gemini Speech Generation

## Endpoints & Audio Format

- **Interactions API (`/v1beta/interactions`)**: Supports speech generation via
  `response_format: { type: 'audio' }` with optional `speech_metadata` style
  annotations. Audio returns base64-encoded in the last model output step
  content as 24kHz 16-bit mono WAV or headerless little-endian L16 PCM
  (`audio/l16`).
- **Browser Playback**: Wrap raw PCM in-memory with standard RIFF/WAVE headers
  for direct HTML5 `<audio>` playback without spawning FFmpeg.
- **Prompted Voice Design (`POST /v1beta/voices`)**: Creates custom synthetic
  voices from descriptions using `{ store: true, voice: { model, type:
  'prompted', prompted: { input: description } } }`, returning a `voice_id` and
  base64 sample audio.

## Voices & Casting

- **Prebuilt Voices**: Provides 30 official voices (e.g., Aoede, Umbriel, Puck,
  Charon, Kore, Fenrir, Zephyr), referenced directly by voice name.
- **Multi-Speaker Casting**: Track existing speaker profiles and prioritize
  unused prebuilt voices to preserve vocal diversity across casts.

## Style Prompting & Voice Consistency

- **Concise `speech_metadata.style` (`gemini-3.8-flash-tts`)**: Long
  director-note style strings are the primary cause of voice drift—even with a
  fixed designed `voice_id`—because excess text pulls the model away from its
  voice-ID audio reference. Keep style prompts to 0–5 words of pure
  vocal-delivery cues to preserve voice identity across lines, omitting visual
  stage blocking, character names, and trait overrides. Dramatic or intense
  acting cues work fine without toning down if kept short and delivery-focused.
- **No Persona Prepending**: Do not prepend a `default_style` persona onto
  designed voices; repeating persona or voice traits across turns increases
  voice drift.
- **Accent Anchoring**: Explicitly anchor non-US accents (e.g.,
  `"British, ..."` for `en-GB` voices) on quiet, frightened, emotional, or
  urgent lines to prevent drift back to General American.
- **Deep/Baritone Register**: Avoid high-pitch trigger words (`shouting`,
  `yell`, `roaring`, `startled`) on deep/baritone voices, as they cause
  octave-jumping; substitute low-register intensity cues such as
  `fierce, urgent`, `desperate, urgent`, or `furious, gravelly`.

## Safety & Audio Artifacts

- **No Selective Censoring (`gemini-3.8-flash-tts`)**: Never blanks, bleeps, or
  selectively mutes profanity in generated audio; hitting a safety boundary
  rejects the entire request outright.
- **Prosody Artifacts**: Intense acting or prosody directions can cause long
  dramatic pauses or heavily aspirated/swallowed initial consonants that sound
  like dropped or censored words on playback.
