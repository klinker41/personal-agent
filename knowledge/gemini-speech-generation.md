---
topic: gemini-speech-generation
category: knowledge
tags: [knowledge, gemini-speech-generation]
updated_at: 2026-12-27T07:01:30.791442+00:00
compacted_at: 2026-12-26T07:36:13.021541+00:00
compacted_bullets: 14
compacted_chars: 3546
confidence: 0.95
---

# Knowledge: Gemini Speech Generation

## Endpoints & Audio Format

- **Interactions API (`POST /v1beta/interactions`)**: Supports speech generation
  via `response_format: { type: 'audio' }` with optional `speech_metadata` style
  annotations. Audio returns base64-encoded in the last model output step
  content as 24kHz 16-bit mono WAV or headerless little-endian L16 PCM
  (`audio/l16`).
- **Browser Playback**: Wrap raw PCM in-memory with standard RIFF/WAVE headers
  for direct HTML5 `<audio>` playback without spawning FFmpeg.
- **Voice Design (`POST /v1beta/voices`)**: Creates custom synthetic voices via
  `{ store: true, voice: { model, type: 'prompted', prompted: { input:
  description } } }`, returning a `voice_id` and base64 sample audio.
- **Voice Listing (`GET /v1beta/voices`)**: Lists available voices (including
  custom `prompted` voices) and supports offline cataloging via `page_size=100`
  with `page_token`/`next_page_token` (or `nextPageToken`) pagination.

## Voices, Quota & Casting

- **Prebuilt Catalog**: ~2,150 voices—30 classic names (e.g., Aoede, Umbriel,
  Puck, Charon, Kore, Fenrir, Zephyr) plus ~2,120 extended IDs matching
  `^[a-z0-9]+(?:-[a-z0-9]+)+$` (e.g., `en-gb-advisor-10`, `en-us-arlo`). They
  consume 0 quota slots and never expire.
- **Custom Voice Quota & Cleanup**: Enforces a hard cap of 200 custom designed
  voices per GCP project. Creating beyond the cap returns HTTP 429
  `RESOURCE_EXHAUSTED` (`'Project has reached the maximum number of voices
  (200)'`) until unused voices are deleted via `VoicesService.DeleteVoice`
  (`DELETE`, returns HTTP 200).
- **Missing Voices**: Deleted or inaccessible `voice_...` IDs return HTTP 404
  (`not_found`: `"The voice was not found or the caller does not have
  permission to access it."`). Fail fast instead of retrying the missing
  `voice_id`, and trigger regeneration from the base prompt.
- **Multi-Speaker Casting & Fallback**: Track speaker profiles and prioritize
  unused prebuilt voices for vocal diversity. When falling back to prebuilt
  voices on quota exhaustion, verify gender/character fit (e.g., `Charon` over
  `Zephyr` for male speakers).

## Style Prompting & Voice Consistency

- **Concise `speech_metadata.style` (`gemini-3.8-flash-tts`)**: Long
  director-note strings are the primary cause of voice drift, even with a fixed
  designed `voice_id`. Keep style prompts to 0–5 words of pure vocal-delivery
  cues (omit visual blocking, character names, and trait overrides). Dramatic
  cues work fine if kept short and delivery-focused.
- **No Persona Prepending**: Do not prepend a `default_style` persona onto
  designed voices; repeating persona or voice traits across turns increases
  drift.
- **Accent Anchoring**: Explicitly anchor non-US accents (e.g.,
  `"British, ..."` for `en-GB` voices) on quiet, frightened, emotional, or
  urgent lines to prevent drift back to General American.
- **Deep/Baritone Register**: Avoid high-pitch trigger words (`shouting`,
  `yell`, `roaring`, `startled`) that cause octave-jumping; substitute
  low-register cues such as `fierce, urgent`, `desperate, urgent`, or
  `furious, gravelly`.

## Safety & Audio Artifacts

- **No Selective Censoring (`gemini-3.8-flash-tts`)**: Never blanks, bleeps, or
  mutes profanity; hitting a safety boundary rejects the entire request
  outright.
- **Prosody Artifacts**: Intense acting or prosody directions can cause long
  dramatic pauses or heavily aspirated/swallowed initial consonants that sound
  like dropped or censored words on playback.

- Gemini API HTTP `429` (`too_many_requests`) with "temporarily rate-limited to
prevent exceeding its monthly spending cap" indicates an upstream project
spending cap rather than a transient RPM limit; restarting service containers
will not clear it.
- During long batch TTS runs, voice lookup can return HTTP `404` (`not_found`:
"The voice was not found or the caller does not have permission to access it."),
and audio QA can reject attempts as unintelligible or truncated and trigger a
retry.
