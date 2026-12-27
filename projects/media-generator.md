---
topic: media-generator
category: projects
tags: [project, media-generator, movie-generator, podcast-generator, bun, hono]
updated_at: 2026-12-27T07:32:20.181850+00:00
compacted_at: 2026-12-27T07:32:20.181850+00:00
compacted_bullets: 21
compacted_chars: 10926
confidence: 0.95
---

# Project: Media-Generator (Media Studio)

## Model Configuration & Selection
- **Centralized IDs:** Exported in `shared/models.ts` and
  `backend/src/config/models.ts` (mirrored in `.env.example`,
  `docker-compose.yml`, `README.md`) without `models/` prefixes:
  `DEFAULT_TEXT_MODEL` (`gemini-4-neon`, overridable via `TEXT_MODEL`; base ID
  without thinking suffix per Gemini REST API), `DEFAULT_IMAGE_MODEL`
  (`gemini-nano-banana-3`), `DEFAULT_AUDIO_MODEL` (`gemini-3.8-flash-tts`),
  `DEFAULT_VIDEO_MODEL` (`gemini-omni-1.1-flash`), `DEFAULT_DECISION_MODEL`
  (`gemini-decision-2`), and `DEFAULT_MUSIC_MODEL` (`lyria-3-clip-preview`).
- **Music Constraint:** Stays on `lyria-3-clip-preview` (not `lyria-4`) because
  `backend/src/utils/ffmpeg.ts` hard-trims podcast intros/outros to 15s/30s and
  `createAudiobookIntro` uses `Math.max(3.0, musicDur - speechDur)` without
  capping `musicDur`.
- **Thinking & JSON:** Text calls (`GeminiService.generateText` in
  `backend/src/services/gemini.ts`, `audiobookGenerator.ts`, `bookGenerator.ts`,
  `movieGemini.ts`) omit `thinkingConfig` for `gemini-4-neon`'s default `'high'`
  level. JSON calls (speaker profiles, book bibles/outlines, screenplays) set
  `responseMimeType: 'application/json'` without `responseJsonSchema`.
- **Policy:** Allow stable/preview `gemini-*` and `lyria-*`; strictly exclude
  `exp`/`experimental` and `latest` aliases.

## Architecture, Deployment & Storage
- **Runtime & Routing:** Deployed in `nas-ai` Komodo stack on `unraid-nas`
  (`192.168.1.95`) as `jklinker/media-generator:latest` on port `4401`, served
  at `https://media-generator.klinker-cabin.computer`, and monitored by Uptime
  Kuma (`Media Generator`). Jenkins polls `main` on `H/15 * * * *`.
  `https://podcast.klinker.media` routes `/health`,
  `/api/v1/podcasts/:id/feed.xml`, `/api/v1/podcasts/:id/cover/public`,
  `/api/v1/episodes/:id/audio/public`, and `/api/v1/episodes/:id/cover/public`.
  Runs on `oven/bun:alpine` (Bun, Hono, CLI `ffmpeg`), serving a React SPA, REST
  APIs, audio streaming, and movie pipelines (`movieGemini.ts`,
  `moviePipeline.ts`, `MovieStore`). Minimal deps (`jsonwebtoken`,
  `cron-parser@4.9.0`), `hono/cors`, `Bun.password`, and `bun test`
  (`app.request()`). `/assets/*` prevents traversal, serving
  `generated_assets/` then `frontend/dist/assets/`.
- **Output Paths:** On `unraid-nas`, internal
  `/app/data/podcasts/outputs/<podcast_slug>/<date - title>/<title>.mp3` maps to
  external `/mnt/user/media/Podcasts/<Podcast Name>/<title>.mp3`.
- **Queues & Recovery:** `JobQueue`, `AudiobookQueue`, and `BookQueue` extend
  `BaseTaskQueue` (FIFO re-entrancy guards) alongside `PodcastScheduler`.
  Startup runs `BookStore.recoverStuckM4bBuilds()` (`m4b_status: building`) and
  `JobQueue.recoverJobs()` (`PENDING`). Episode state lives in two manifests
  that must stay in sync during manual recovery: store `<episode_id>.json`
  (`/mnt/user/ai/media-generator/podcasts/episodes/<episode-id>.json`) and
  folder `episode.json` (status, part counts, `error_message`, and
  `dialogue`/`master` logs). Full retries reset `FAILED` to `PENDING`, clear
  failed step state, and restart the container. Mid-run TTS failures can resume
  by keeping existing WAV chunks in `audio_outputs/`, generating only missing
  chunks with `gemini-3.8-flash-tts`, uploading to `unraid-nas`, running FFmpeg
  in `media-generator` (15s intro, 30s outro, `loudnorm=I=-16:LRA=11:TP=-1.5`,
  embedded cover art, ID3 `disc`/`track`/`genre=podcast`), and updating both
  manifests.
- **Tenancy & Persistence:** Isolated in `data/users.json`, `data/podcasts/`,
  and `data/outputs/` (`GET /api/podcasts` scopes via `PodcastStore.list`).
  `EpisodeStore`, `UserStore`, `fileStore.ts`, and audiobook routes validate ID
  segments, enforce `path.sep` containment, and write atomically (`writeText`,
  `writeJson`). `EpisodeStore.autoDiscoverEpisodes` lazily backfills missing
  `episode.json` on `GET /api/podcasts/:id` (omitted from listings).

## Video Generation & Continuity
- **Pipeline & Tiers:** Orchestrated by `gemini-3.7-flash` with video via
  `gemini-omni-1.1-flash`, stitching chunks into `scene.mp4`/`movie.mp4` across
  4 tiers (360p Draft, 720p HD, 1080p FHD, 4K UHD) while skipping
  existing/upscaled chunks.
- **Continuity:** Stage 4.8A creates concept plates via
  `generateCameraSetupImagePrompt`. `generateSceneChunks` (`gemini.ts`)
  branches on `camera_continuity` (`continuous` vs `new_shot`), attaching prior
  `video.mp4` with temporal cues as multimodal references for continuous shots.
- **Safety & Diagnostics:** `DEFAULT_SAFETY_SETTINGS` sets `BLOCK_ONLY_HIGH` on
  all categories (including `HARM_CATEGORY_CIVIC_INTEGRITY`). Blocked or
  `PROHIBITED_CONTENT` prompts trigger Flash sanitization
  (`sanitizeSceneContent` / `sanitizeAndFixPrompt`), saving updated `setting`
  and `action_summary` to `prompt.txt` and `chunk_manifest.json`.
  `extractGeminiResponseText` (`backend/src/utils/jsonParser.ts`) checks
  `finishReason`, `safetyRatings`, and `blockReason` on empty outputs;
  `formatTimelineBeat` and `formatTimelineAndAudio` prevent `[object Object]`
  serialization.

## Podcast Pipeline & Integrations
- **Generation & Prompts:** Gemini (`TEXT_MODEL`, `IMAGE_MODEL`, `AUDIO_MODEL`)
  generates scripts, 1:1 cover art, and multi-speaker TTS with FFmpeg ID3v2
  tags. Script parsing expects 3 raw `'---'`-delimited sections (missing
  delimiters are LLM glitches fixed by retry when health checks pass).
  `formatAdReads()` (`generator.ts`) spaces `ad_reads?: string[] | null`
  (`PodcastForm.tsx`, `podcasts.ts`) at `k / (N + 1)` intervals.
  `PodcastPipelineFlowchart.tsx` shows raw `podcast.base_prompt` for `PENDING`
  episodes until `generator.ts` saves assembled `episode.prompt_used`.
- **Voice Lifecycle:** `podcast.json` tracks `voice_id`, `voice_id_created_at`,
  `voice_id_expires_at`, and `preview_audio_path`. `VoiceNotFoundError` /
  `isVoiceNotFoundError()` (`gemini.ts`, `23c8112`) fail on attempt 1 without
  retry when a designed `voice_...` ID returns HTTP 404 with `"voice"` in body.
  `backend/src/services/voiceLifecycle.ts` auto-regenerates missing designed
  voices from their base prompt on HTTP 404; `collectAllSpeakerProfiles()` uses
  `SpeakerProfileLike` (`shared/speakers.ts`, optional `name`) instead of
  `SpeakerProfile` (`fileStore.ts`, required `name`) to match
  `book.speaker_profile`.
- **Debut Banter:** `hasPreviousEpisodes` (`generator.ts`) checks
  `EpisodeStore.list` for other `COMPLETED` episodes, falling back to
  date-prefixed `outputDir` subdirs with `.mp3` (ignoring `PENDING`,
  `GENERATING`, `FAILED`, or audio-less folders). Debut multi-speaker episodes
  (`isFirstEpisode`) with banter enabled introduce the show and hosts (skipping
  `previousBanterSummary`/prior-episode refs) and emit a host intro and banter
  summary in section 4 for Episode 2 continuity.
- **OpenAI-Compatible Scripts:** `backend/src/services/openaiScriptClient.ts`
  (used by *Notes from the Cookbook* and *The Pensieve Perspective* via
  Antigravity's `/v1/chat/completions`) supports SSE streaming, keepalives, JSON
  fallback, fence stripping, and masked API key storage.
  `DEFAULT_OPENAI_SCRIPT_TIMEOUT_MS` is `2,400,000` ms (2400s); Gemini's
  `DEFAULT_TEXT_TIMEOUT_MS` is unchanged.
- **Script Accuracy Audit:** Google Search-grounded
  `backend/src/services/scriptAuditor.ts` runs in `PodcastGenerator.run()` after
  `generateText()` and before cover/audio (unless `disable_script_audit`).
  Checks boundary bleed, canon/character attribution, factual accuracy, and
  summary consistency (ignoring host banter, intros/personas, opinions, `Music:`
  cues, and ad reads; >5 verbatim words rule removed). Applies surgical patches
  for high/medium issues with an 80% word-count truncation guard, saving
  `script_draft.txt`/`summary_draft.txt` when revised. Logs `step_id: 'audit'`,
  emits `audit_completed` SSE, and renders as `podcast_audit` in
  `PodcastPipelineFlowchart.tsx`, `StepInspector.tsx`, and
  `EpisodePipelinePage.tsx`.
- **Deduplication & Track Numbering:** `EpisodeStore.deduplicate()`
  (`backend/src/index.ts`) drops duplicate paths/titles, favoring longer scripts
  and `prompt_used`. `buildTitlePatterns` compiles exact, Unicode NFC
  (`[\p{L}\p{N}\p{M}]`), and stripped ASCII regexes while guarding empty
  strings. `getTrackNumber()` (`generator.ts`) counts subdirs in
  `outputs/<output_folder_name>` for FFmpeg ID3 tags (`processFFmpeg()`) and
  Jellyfin (`updateMediaServer()`). With no `disc_mapping` and
  `isSharedOutputDir === false` (from `PodcastGenerator.isSharedOutputDir()`,
  or omitted with no `' - '` prefix), counts all `FOLDER_DATE_PATTERN` subdirs
  (avoiding stuck `track=1` for dedicated shows like *Notes from the
  Cookbook*); multi-disc/shared folders (e.g., *The Pensieve Perspective* in
  `hp_podcast`) keep `getBaseTitle()` filtering.
- **Jellyfin Sync:** Copies MP3s to `EXTERNAL_OUTPUTS_DIR`, maps discs via
  `TITLE_TO_DISC_MAPPING`, and appends `<track>` to `album.nfo`.
  `JellyfinService` (`backend/src/services/jellyfin.ts`) updates scanned items
  (`POST /Items/{itemId}`) with `ParentIndexNumber`/`IndexNumber` and base64
  cover art. `getUserId()` (`GET /Users`) prioritizes an admin with
  `EnableAllFolders: true` (fallback: any admin, any `EnableAllFolders: true`,
  then `users[0]`) to avoid HTTP 404 aborts.

## Security, Reliability & Testing
- **Auth & RBAC:** Startup halts if `JWT_SECRET` is unset/default
  (`authMiddleware.ts`). Redirects to `/` (not `/login`), handling first-time
  admin setup in `App.tsx` with one internal `AuthProvider`.
  `ALLOW_REGISTRATION` governs signups (`GET /api/v1/auth/config`); ownership
  checks enforce `created_by === user.id`; admin requires both `"role": "admin"`
  and `"is_admin": true` in `data/users.json`. Streaming checks `path.sep` via
  non-blocking `Bun.file(path).exists()`. `vite` upgraded to `7.3.8` (`8d05114`)
  for critical RCE CVE `GHSA-p4f5-76q4-ffq7`.
- **Retries & Errors:** `postWithRetry` (`gemini.ts`) uses exponential
  backoff; queue failures call `failJob` (`queue.ts`). `extractResponseText`
  (`gemini.ts`) throws a non-retryable error on `finishReason: "RECITATION"` to
  immediately fail `PodcastGenerator.run`. `generateAudioPart` retries up to 3
  times on non-200/content filtering (returning `false`), aborting if
  `failedParts >= 5`.
- **Alerts, RSS & Build Checks:** Slack alerts (`SLACK_WEBHOOK` or
  `SLACK_WEBHOOK_URL`, sender `podcast-generator`) and `feed.xml` URLs read
  `process.env.BASE_URL` (`generator.ts`, `rss.ts`, `routes/podcasts.ts`), with
  fallback port for Slack links. Tests must mock
  `NotificationManager.prototype.notify` to avoid live dispatches. Run
  `bun build --compile --aot --trim backend/src/index.ts --outfile /app/server`
  before pushing; Docker builds enforce TypeScript checks there that `bun test`
  alone can miss.
