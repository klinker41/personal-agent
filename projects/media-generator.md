---
topic: media-generator
category: projects
tags: [project, media-generator, movie-generator, podcast-generator, bun, hono]
updated_at: 2026-12-17T07:01:38.633665+00:00
compacted_at: 2026-12-16T07:37:02.060529+00:00
compacted_bullets: 19
compacted_chars: 10108
confidence: 0.95
---

# Project: Media-Generator (Media Studio)

## Model Configuration & Selection
- **Centralized Model IDs:** Default generative model IDs are exported
  constants in `shared/models.ts` and `backend/src/config/models.ts` (mirrored
  in `.env.example`, `docker-compose.yml`, and `README.md`) without `models/`
  prefixes: `DEFAULT_TEXT_MODEL` (`gemini-4-neon`, overridable via
  `TEXT_MODEL`; base ID without a thinking-level suffix per Gemini REST API),
  `DEFAULT_IMAGE_MODEL` (`gemini-nano-banana-3`, from the
  `gemini-nano-banana-*` family), `DEFAULT_AUDIO_MODEL`
  (`gemini-3.8-flash-tts`), `DEFAULT_VIDEO_MODEL` (`gemini-omni-1.1-flash`),
  `DEFAULT_DECISION_MODEL` (`gemini-decision-2`), and `DEFAULT_MUSIC_MODEL`
  (`lyria-3-clip-preview`).
- **Music Model Constraint:** `DEFAULT_MUSIC_MODEL` stays on
  `lyria-3-clip-preview` rather than `lyria-4` because
  `backend/src/utils/ffmpeg.ts` hard-trims podcast intros/outros to 15s/30s and
  `createAudiobookIntro` computes `Math.max(3.0, musicDur - speechDur)` without
  capping `musicDur`, making full-length tracks incompatible without code
  changes.
- **Thinking & Output Formats:** Text generation (`GeminiService.generateText`
  in `backend/src/services/gemini.ts`, `audiobookGenerator.ts`,
  `bookGenerator.ts`, `movieGemini.ts`) omits `thinkingConfig` to use
  `gemini-4-neon`'s default `'high'` thinking level. JSON calls (speaker
  profiles in `gemini.ts`, book bibles/outlines in `bookGenerator.ts`,
  screenplays in `movieGemini.ts`) set `responseMimeType: 'application/json'`
  without `responseJsonSchema`.
- **Selection Policy:** Permits stable or preview `gemini-*` and `lyria-*`
  releases; strictly excludes experimental (`exp`, `experimental`) and alias
  (`latest`) models.

## Architecture, Deployment & Storage
- **Runtime Stack & Deployment:** Deployed in the `nas-ai` Komodo stack on
  `unraid-nas` (`192.168.1.95`) as `jklinker/media-generator:latest` on port
  `4401`, served at `https://media-generator.klinker-cabin.computer` and
  tracked by Uptime Kuma's `Media Generator` monitor. Runs on `oven/bun:alpine`
  (Bun, Hono, CLI `ffmpeg`), serving a React SPA, REST APIs, audio streaming,
  and movie pipelines (`movieGemini.ts`, `moviePipeline.ts`, `MovieStore`).
  Minimizes dependencies (`jsonwebtoken`, `cron-parser@4.9.0`), using
  `hono/cors`, `Bun.password`, and `bun test` (`app.request()`). `/assets/*`
  guards against directory traversal, serving `generated_assets/` with fallback
  to `frontend/dist/assets/`.
- **Task Queues & Crash Recovery:** `JobQueue`, `AudiobookQueue`, and
  `BookQueue` extend `BaseTaskQueue` with FIFO re-entrancy guards alongside
  `PodcastScheduler`. Startup runs `BookStore.recoverStuckM4bBuilds()` for
  builds stuck in `m4b_status: building` and `JobQueue.recoverJobs()` for
  `PENDING` jobs. Failed podcast episodes on `unraid-nas` at
  `/mnt/user/ai/media-generator/podcasts/episodes/<episode-id>.json` can be
  retried by resetting status from `FAILED` to `PENDING`, clearing failed step
  state, and restarting the `media-generator` container.
- **Tenancy, Persistence & Safe Writes:** Tenant data is isolated in
  `data/users.json`, `data/podcasts/`, and `data/outputs/` (`GET /api/podcasts`
  scopes via `PodcastStore.list(user.id)`). File stores (`EpisodeStore`,
  `UserStore`, `fileStore.ts`) and audiobook routes validate ID path segments,
  enforce `path.sep` containment, and use atomic writes (`writeText`,
  `writeJson`). `EpisodeStore.autoDiscoverEpisodes` lazily backfills missing
  `episode.json` on `GET /api/podcasts/:id` (omitted from listings to prevent
  latency).

## Video Generation & Continuity
- **Pipeline & Tiers:** Orchestrated by `gemini-3.7-flash` with video via
  `gemini-omni-1.1-flash`. Stitches chunks into `scene.mp4` and `movie.mp4`
  across 4 tiers (360p Draft, 720p HD, 1080p FHD, 4K UHD), skipping existing
  or upscaled chunks.
- **Shot Continuity & Plates:** Stage 4.8A creates concept plates via
  `generateCameraSetupImagePrompt`. `generateSceneChunks`
  (`backend/src/services/gemini.ts`) branches on `camera_continuity`
  (`continuous` vs `new_shot`), attaching prior `video.mp4` with temporal cues
  as multimodal references for continuous shots.
- **Safety, Diagnostics & Serialization:** `DEFAULT_SAFETY_SETTINGS` sets
  `BLOCK_ONLY_HIGH` across all categories (including
  `HARM_CATEGORY_CIVIC_INTEGRITY`). Blocked prompts or `PROHIBITED_CONTENT`
  trigger Flash sanitization (`sanitizeSceneContent` / `sanitizeAndFixPrompt`),
  saving updated `setting` and `action_summary` to `prompt.txt` and
  `chunk_manifest.json`. `extractGeminiResponseText`
  (`backend/src/utils/jsonParser.ts`) checks `finishReason`, `safetyRatings`,
  and `blockReason` on empty outputs; `formatTimelineBeat` and
  `formatTimelineAndAudio` explicitly format timeline beats to prevent
  `[object Object]` serialization.

## Podcast Pipeline & Integrations
- **Generation, Prompts & Ad Insertion:** Gemini (`TEXT_MODEL`, `IMAGE_MODEL`,
  `AUDIO_MODEL`) produces scripts, 1:1 cover art, and multi-speaker TTS with
  FFmpeg ID3v2 tags. Script parsing expects 3 raw text sections delimited by
  `'---'`; missing-delimiter errors are isolated LLM formatting glitches (not
  outages when health checks pass) resolved by retrying the episode.
  `formatAdReads()` (`generator.ts`) evenly spaces
  `ad_reads?: string[] | null` (`PodcastForm.tsx` / `podcasts.ts`) at
  `k / (N + 1)` intervals. In `PodcastPipelineFlowchart.tsx`, `PENDING`
  episodes display raw `podcast.base_prompt` until script generation starts and
  `generator.ts` persists the assembled `episode.prompt_used` via
  `buildPrompt`.
- **Debut Episode Banter:** In `backend/src/services/generator.ts`,
  `hasPreviousEpisodes` checks `EpisodeStore.list` for other `COMPLETED`
  episodes and falls back to date-prefixed subdirectories in `outputDir`
  containing an `.mp3` (ignoring `PENDING`, `GENERATING`, `FAILED`, or partial
  folders without audio). On a debut multi-speaker episode (`isFirstEpisode`)
  with friendly banter enabled, `formatSpeakerGuidelines` and `buildPrompt`
  instruct hosts to introduce the podcast and each other (weaving in
  personas/backstories, skipping `previousBanterSummary` and prior-episode
  references) and emit a host intro & banter summary in the 4th section for
  Episode 2 continuity.
- **Custom OpenAI-Compatible Script Provider:**
  `backend/src/services/openaiScriptClient.ts` delegates script generation to
  custom OpenAI-compatible endpoints (used by *Notes from the Cookbook* and
  *The Pensieve Perspective* via Antigravity's `/v1/chat/completions` instead
  of one-shotting with an internal LLM) with SSE streaming, keepalive handling,
  JSON fallback, fence stripping, and masked API key storage.
  `DEFAULT_OPENAI_SCRIPT_TIMEOUT_MS` is `2,400,000` ms (2400s), leaving
  Gemini's `DEFAULT_TEXT_TIMEOUT_MS` unchanged.
- **Script Accuracy Audit:** Google Search-grounded audit pass
  (`backend/src/services/scriptAuditor.ts`) runs by default in
  `PodcastGenerator.run()` after `generateText()` and before
  `generateCoverImage()`/`generateAudio()`, unless disabled via the per-podcast
  `disable_script_audit` toggle. Targets book/chapter boundary bleed,
  canon/character attribution, factual accuracy, and summary consistency
  (ignoring host banter, fictional host introductions/personas, opinions,
  `Music:` cues, and ad reads; the >5 consecutive verbatim words rule was
  removed from `generator.ts` and `scriptAuditor.ts` in favor of natural
  paraphrasing). Applies surgical patches only for high/medium issues with an
  80% word-count truncation guard, preserving `script_draft.txt` /
  `summary_draft.txt` when revised. Logs `step_id: 'audit'`, emits
  `audit_completed` SSE events, and renders as `podcast_audit` in
  `PodcastPipelineFlowchart.tsx`, `StepInspector.tsx`, and
  `EpisodePipelinePage.tsx`.
- **Deduplication & Matching:** `EpisodeStore.deduplicate()`
  (`backend/src/index.ts`) drops duplicate paths and titles, favoring longer
  scripts and records with `prompt_used`. `buildTitlePatterns` compiles exact,
  Unicode NFC (`[\p{L}\p{N}\p{M}]`), and stripped ASCII regexes while guarding
  against empty strings.
- **Jellyfin Sync:** Copies MP3s to `EXTERNAL_OUTPUTS_DIR`, maps disc numbers
  via `TITLE_TO_DISC_MAPPING`, and appends `<track>` entries to `album.nfo`.
  `JellyfinService` (`backend/src/services/jellyfin.ts`) syncs scanned
  episodes (`POST /Items/{itemId}`), updating `ParentIndexNumber`/`IndexNumber`
  and uploading base64 cover art. `getUserId()` (`GET /Users`) prioritizes an
  admin with `EnableAllFolders: true` (falling back to any admin, any user with
  `EnableAllFolders: true`, then `users[0]`) so HTTP 404 lookups do not abort
  metadata or cover art updates.

## Security, Reliability & Testing
- **Auth & RBAC:** Startup halts if `JWT_SECRET` is unset or default
  (`authMiddleware.ts`). Auth redirects to `/` instead of `/login`, managing
  first-time admin setup in `App.tsx` state with one internal `AuthProvider`.
  `ALLOW_REGISTRATION` governs signups (`GET /api/v1/auth/config`); boundary
  checks enforce `created_by === user.id`, and admin rights strictly require
  both `"role": "admin"` and `"is_admin": true` in `data/users.json`. Streaming
  validates `path.sep` boundaries via non-blocking `Bun.file(path).exists()`.
- **Retries & Error Handling:** `postWithRetry` (`gemini.ts`) applies
  exponential backoff; queue failures invoke `failJob` (`queue.ts`). In
  `extractResponseText` (`backend/src/services/gemini.ts`),
  `finishReason: "RECITATION"` throws a non-retryable error that immediately
  fails `PodcastGenerator.run`. `GeminiService.generateAudioPart` retries up to
  3 times on non-200 responses or content filtering (returning `false` without
  throwing), aborting if `failedParts >= 5`.
- **Alerts & Test Isolation:** Slack alerts (`SLACK_WEBHOOK` or
  `SLACK_WEBHOOK_URL`, sender `podcast-generator`) build canonical RSS URLs
  from `BASE_URL` or fallback port. Notification and generation tests must mock
  `NotificationManager.prototype.notify` to prevent live dispatches.

- Both Slack notification RSS links (backend/src/services/generator.ts,
backend/src/services/rss.ts) and URLs embedded in generated feed.xml feeds
(backend/src/routes/podcasts.ts, backend/src/services/rss.ts) read
process.env.BASE_URL.
- https://podcast.klinker.media routes /health, /api/v1/podcasts/:id/feed.xml,
/api/v1/podcasts/:id/cover/public, /api/v1/episodes/:id/audio/public, and
/api/v1/episodes/:id/cover/public to media-generator.
