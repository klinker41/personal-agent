---
topic: gemini-speech-generation
category: knowledge
tags: [knowledge, gemini-speech-generation]
updated_at: 2026-12-04T07:00:38.969528+00:00
confidence: 0.95
---

# Knowledge: Gemini-Speech-Generation

- The Gemini API speech generation service provides 30 prebuilt voice models
(e.g., Aoede, Umbriel, Puck, Charon, Kore, Fenrir, Zephyr) referenced directly
by voice name.

- Gemini TTS outputs raw 24kHz 16-bit mono PCM audio; packaging it in-memory
with standard RIFF/WAVE headers allows direct HTML5 `<audio>` playback in
browsers without spawning external FFmpeg processes.

- Gemini TTS voice assignment across multi-speaker casts can be automated by
tracking existing speaker profiles and filtering/prioritizing unused voices from
the 30 official Gemini TTS voices to ensure vocal diversity.

- Gemini Interactions API (`/v1beta/interactions`) supports speech generation
via `response_format: { type: 'audio' }` with optional `speech_metadata` style
annotations; audio data is returned base64-encoded in the last model output step
content as either 16-bit 24kHz mono WAV or headerless little-endian L16 PCM
(`audio/l16`).
- Gemini prompted voice design endpoint (`POST /v1beta/voices`) creates custom
synthetic voices from descriptions using `{ store: true, voice: { model, type:
'prompted', prompted: { input: description } } }`, returning a voice ID and
base64 sample audio.

- `gemini-3.8-flash-tts` does not blank out, bleep, or selectively mute swear
words inside generated audio; when a safety boundary is hit, the API rejects the
entire request outright.
- Intense acting or prosody style directions can cause long dramatic pauses or
heavily aspirated/swallowed initial consonants that sound like dropped or
censored words on playback.

- On `gemini-3.8-flash-tts` (via `/v1beta/interactions`), long director-note
`speech_metadata.style` strings are the primary cause of voice drift even with a
fixed designed `voice_id`, because excess text pulls the model away from its
voice-ID audio reference.
- Keep `speech_metadata.style` to 2-5 words of pure vocal-delivery cues and omit
visual stage blocking, character names, and trait overrides; dramatic or intense
acting cues do not need to be toned down if kept short and delivery-focused.
- Do not prepend a `default_style` persona onto designed voices; repeating
persona or voice traits across turns increases voice drift.
