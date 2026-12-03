---
topic: animation-generator
category: project
tags: [project, animation-generator]
updated_at: 2026-12-03T07:34:10.251786+00:00
compacted_at: 2026-12-03T07:34:10.251786+00:00
confidence: 0.95
---

# Project: Animation-Generator

## Storage & Architecture

- Stored on `unraid-nas` at `/mnt/user/ai/animation-generator` and bind-mounted
  into the Antigravity container (`stacks/unraid-nas/ai/compose.yaml`) at
  `/workspace/animation-generator`.
- Pluggable multi-style architecture: style-agnostic pipeline logic (rendering,
  audio, subtitles, stitching, kinematics, auditing) lives at the repo root,
  and style-specific primitives/visual rules live under `.agents/skills/`.
- Assets are programmatic TypeScript SVG modules rasterized via
  `@resvg/resvg-js` (not image models), bundling static TTF weights under
  `resources/fonts/`: `Cinzel.ttf`, `Cinzel-Bold.ttf` (400/700), `Outfit.ttf`,
  `Outfit-SemiBold.ttf`, `Outfit-Bold.ttf`, and `Outfit-ExtraBold.ttf`
  (400/600/700/800), replacing variable fonts for readable popups, HUDs, and
  title-card rendering in `title-card-stage.ts`.
- Projects under `projects/<slug>/` organize multi-scene adaptations with
  `project.json`, `chapters/` (chapter-based) or `parts.json` and
  `parts/<NN>-<slug>.md` (part-based), `voices.json`, `soundtrack.json`
  (ambience and Lyria cues), `assets/{characters,props,sets}/*.ts`, per-scene
  `scenes/<slug>/` (`script.json`, `scene.ts`, `timeline.json`,
  `audio/sound_manifest.json`, `qa_sheet.png`, `qa_proxy.mp4`, `scene.mkv`),
  and stitched `output/movie.mkv` masters with stem-mixed audio and embedded
  `.srt` subtitles (rendered `.mkv` files are gitignored).
- Active 4K movie projects: `dcc-floor-1` (60 scenes, 11 1080p parts, 4K
  `output/movie.mkv`), `philosophers-stone` (79 scenes, 17 chapters, 4K
  `output/movie.mkv`), `chamber-of-secrets` (Chapters 1–3, 4K
  `output/movie.mkv`), and `harry-potter-test`.

## Rendering, Iteration & Stitching

- **720p-first workflow**: iterate scenes and run Gate 2 QA, `bun test`, and
  `self-review-commit` at `720p` (`1280x720`), deferring native `4K`
  (`3840x2160` HEVC) promotion until all gates and code review pass. `1280x720`
  matches native SVG stage coordinates (`DEFAULT_STAGE_WIDTH=1280`,
  `DEFAULT_STAGE_HEIGHT=720`), cuts pixel count 9x vs. 4K, keeps
  `SvgWorkerPool` active (`width > 640`), produces identical `640x360`
  `qa_sheet.png` and `640x360 @ 12fps` `qa_proxy.mp4` audit outputs, and
  improves throughput (~9.07s wall time per video-second vs. ~10.67s–18.47s in
  4K-iterated runs) without quality regressions.
- **Resolution-aware rendering**: `scripts/render_scene.ts --skip-existing`
  uses `probeMedia()` to skip existing renders only when dimensions match the
  target resolution, so `720p` drafts automatically re-render on
  `--resolution 4k`.
- **Stitching (`scripts/stitch_movie.ts`)**: builds cumulative 4K HEVC
  `output/movie.mkv` and supports `--scenes <glob>`, `--chapter <N|all>`,
  `--part <N|all>`, and `--skip-existing` (via `filterSceneFoldersByGlob`,
  `resolveManifestSubsetTargets`, and `stitchSingleTarget`).
  - Reuses cached smart-stitch video segments in `.stitch-cache/movie` to
    stream-copy video when re-mixing audio for 4K `output/movie.mkv` masters
    without re-rendering frames; verify final masters with
    `audit_project.ts --check-movie --resolution 4k`.
  - `--chapter` and `--part` default to `1080p` (`1920x1080` HEVC) written to
    `output/chapters/<NN>-<slug>-1080p.mkv` and
    `output/parts/<NN>-<slug>-1080p.mkv` using a temp cache directory cleaned
    up in `finally` and 4 decode threads for `norm_*`.

## Art-Style Skills & Rigging Primitives

- **`cel-animation`** (`.agents/skills/cel-animation/`, preserved with shims
  and tests for Harry Potter movies such as `philosophers-stone` and
  `chamber-of-secrets`): enforces bold ink outlines, flat fills, stepped cel
  shadows, two-pass `<rect>` capsule limbs, and standardized model sheets
  (`front`/`three_quarter`/`side` views, 5 visemes, blink states) via
  `AGENTS.md` and `.agents/skills/cel-animation/SKILL.md`. Provides concentric
  two-pass rigging primitives (`renderTaperedCapsulePath`, `renderCelArm`,
  `renderCelLeg`, `renderCelNeck`, `renderCharacterModelSheet`) in
  `scripts/rigging.ts` (re-exported via `scripts/common.ts`) alongside shims in
  `.agents/skills/cel-animation/scripts/` (`render_asset.ts`,
  `render_scene.ts`, `common.ts`).
- **`graphic-novel-animation`** (`.agents/skills/graphic-novel-animation/`):
  full-color, scene-driven adult comic style with sculpted cubic-Bézier anatomy
  in `primitives.ts`, 2-point perspective staging, ink hatching, and
  scene-specific color scripts (not noir-only). Includes `buildBarefootPath`
  merged into `renderGraphicLeg` (no ankle seam lines on barefoot rigs),
  `frontBarefootBounds`, and enlarged `renderSystemHudPanel` panels/typography.
- **Graphic-novel narrative & staging defaults** (`SKILL.md`): slower-paced
  60–110s scenes (~120–220 spoken words, 6–12+ beats including
  reaction/breathing beats), 5–10s multi-shot cuts (no static wide shots >10s),
  dense foreground/midground/background set detail, `angle: 'side'` rigs for
  horizontal walks, signed `worldX` stride calculation, and locomotion
  telemetry (`worldX`, `facing`, `walkPhase`, `walkAmount`, `stepSpanPx`) in
  `FrameOutput.actors`.
- **Shared humanoid arm/hand primitives** (verified via `bun test`, including
  `tests/graphic-novel.test.ts`): implemented in
  `.agents/skills/graphic-novel-animation/primitives.ts` (`renderGraphicArm`,
  `renderSculptedForearmPath`, `buildGraphicHand`) and
  `.agents/skills/cel-animation/primitives.ts` (`renderCelArm`,
  `renderCelForearmPath`, `buildCelHand`). Both use flush forearm wrist
  terminations with anatomical bare-forearm tapering (`bareForearm` flag on cel
  arms), open-top Pass 1 ink contours with tucked stroke-free Pass 2 fills,
  wrist-coupled hand sizing (`wWrist`, `palmScale`), front-view right-arm thumb
  mirroring (`thumbDir`), bare-wrist shadow continuity on graphic-novel rigs,
  and sculpted Bézier silhouettes for all five `HandPose` states (`relaxed`,
  `fist`, `point`, `open_palm`, `cup`).

## Audio Mixing & Kinematics

- **Audio mixing** (`scripts/audio_mix.ts` and
  `.agents/skills/cel-animation/scripts/audio_mix.ts`: `renderSpanWav`,
  `combineWavTracks`, `mixSceneAudio`, `mixMovieAudio`; unit, end-to-end, and
  regression tests in `tests/pipeline.test.ts` via `bun test`):
  - `mixMovieAudio` renders audio spans at natural duration instead of
    pre-padding temp WAVs to full movie length, positions tracks in-memory via
    `combineWavTracks` (`PositionedWavTrack` with FFmpeg `adelay` +
    `apad`/`atrim`) across dialogue, ambience, music, and SFX buses, and
    deletes per-span temp files after each stem master (`master_dialogue.wav`,
    `master_ambience.wav`, `master_music.wav`, `master_sfx.wav`) completes,
    preventing quadratic `O(N^2)` temp disk growth on multi-scene renders.
  - `renderSpanWav` loops short synthetic ambience and music stems via
    `buildLoopedConformFilter`, an `O(1)` equal-power (`qsin`) crossfade tile
    loop with an `aloop` fallback for ultra-short sources.
  - `runFfmpeg` (`scripts/common.ts`) spills `-filter_complex` arguments over
    32 KiB into temporary `-filter_complex_script` files (cleaned up after
    execution) to prevent Linux `E2BIG` errors when `stitch_movie.ts` mixes
    high-cue-count audio buses (e.g., 364 SFX cues).
- **Walk-cycle kinematics** (`scripts/kinematics.ts`, `scripts/audit.ts`,
  `scripts/audit_project.ts`): `computeStepSpanPx` and signed `worldX` in
  `computeStridePhase` drive toe-off knee flex and heel-strike cushioning,
  while `auditSceneWalkCycles` automatically flags moonwalking, rigid sliding
  (`isGroundedNonWalk`), `walkPhase` speed snaps, and walk-in-place before
  visual QA.

## QA Gates & Programmatic Auditing

- Shared `scene-audit` skill (`.agents/skills/scene-audit/SKILL.md`, used by
  both art styles) structures QA into three gates with exhaustive media
  coverage (every target asset/scene and checklist item requires an explicit
  `PASS`/`FAIL` verdict with no `N/A` skips or subset sampling):
  - **Gate 1 (Assets)**: visual asset and stride-cycle checks on every target
    asset's `*_sheet.png`, plus `auditPoseConnectivity` in
    `scripts/render_asset.ts` (pixel flood-fill + `1px` erosion) enforcing
    single-component silhouettes and rejecting detached limbs, floating
    hands/heads, or `<3px` pinched joints across all poses.
  - **Gate 2 (Scenes)**: `qa_sheet.png` and `qa_proxy.mp4` visual/audio audit
    on every new or edited scene (including stationary dialogue scenes),
    checking moonwalking, backward sliding, stiff-leg skating, facing-vs-travel
    consistency, `>12s` static holds (DCC runs enforce shot durations `<= 8s`,
    HUD/sign clearance, occlusion, and cut-masked character transfers),
    lip-sync, audio quality, and downscaled HUD legibility.
  - **Gate 3 (Publish)**: stitched master `output/movie.mkv` (and standalone
    1080p part/chapter export) audit.
- Visual/audio inspection delegates to a fresh read-only `research` subagent on
  `flash` given only rendered outputs (`*_sheet.png`, `qa_sheet.png`,
  `qa_proxy.mp4`) and `script.json`/`soundtrack.json`, enforcing a
  `PASS`/`FAIL` fix-and-re-render loop (complementary to `self-review-commit`,
  which audits git diffs via a `self` subagent).
- Programmatic pre-review CLI/library `scripts/audit_project.ts` (tested in
  `tests/audit-project.test.ts`):
  - Validates `script.json` references against `voices.json`,
    `soundtrack.json`, beat IDs, `dissolve` lead-in/lead-out overlaps, and
    `audio_synth.py`-compatible audio specs (`music: false`, inline music
    `prompt`, stinger SFX `{ type: "stinger", prompt }`,
    `ambience: "synth:<name>"`, library paths, and object ambience forms).
  - Probes `scene.mkv` and `output/movie.mkv` streams, subtitles, and
    durations; verifies `qa_sheet.png`, `qa_proxy.mp4`, and
    `sound_manifest.json` stem paths on disk; uses FFmpeg `volumedetect`
    (`parseVolumedetect`, `measureAudioVolume`) to flag silent tracks,
    clipping, resolution mismatches, stale `movie.mkv`, and `>6 dB`
    scene-to-scene loudness jumps.
- **After rigging or primitive changes**: refresh character turnaround sheets,
  re-render all scenes, stitch `output/movie.mkv`, and verify with
  `audit_project.ts --check-movie --resolution 4k` plus `qa_sheet.png` spot
  checks.

## Dungeon Crawler Carl (DCC) Series

- Per-floor 4K `graphic-novel-animation` movie series under
  `projects/dcc-floor-*` (sorted numerically by starting floor, separate from
  non-DCC projects such as `philosophers-stone` and `chamber-of-secrets`),
  covering Floors 1–9 through *This Inevitable Ruin*: `dcc-floor-1` (renamed
  from `projects/dungeon-crawler-carl/`), `dcc-floor-2`, `dcc-floor-3`,
  `dcc-floor-4`, `dcc-floor-5`, `dcc-floor-6-7` (combining short Floors 6–7;
  other short floors may also group, e.g., `dcc-floor-4-5`), `dcc-floor-8`, and
  `dcc-floor-9`.
- **Uniform floor layout** (targeting 60–120 min movies): machine-readable
  `parts.json` manifest for incremental part-by-part generation (conserving
  quota vs. the 1-chapter-per-part Harry Potter pattern), screenplays in
  `parts/<NN>-<slug>.md`, LLM-ingestible blueprints (`proposal/overview.md`,
  `proposal/part-XX.md`), procedural assets in
  `assets/{characters,props,sets}/*.ts`, and scenes in
  `scenes/<NN>-<slug>/scene.ts` + `script.json`.
- **`dcc-floor-1` specifics**:
  - 11 sequential multi-scene parts (60 scenes, Book 1 Ch. 1–27, 4K HEVC
    `output/movie.mkv` + 11 1080p parts), initial assets (`carl.ts`,
    `princess-donut.ts`, `seattle-collapse.ts`, `title-card-stage.ts`), and
    opening scenes (`01-the-collapse`, `02-title-card`).
  - `proposal/` blueprints (`overview.md`, `part-01.md`–`part-11.md`) specify
    show-don't-tell visuals, selective Carl V.O., comedic System AI/HUD panels,
    Floor 1 vs. Floor 2 canon boundaries, biome/gear/voice/soundtrack
    continuity registries, and paraphrased R-rated dialogue to avoid LLM
    copyright recitation blocks.
  - `dungeon-corridor.ts` renders fixed flagstone perspective, so corridor
    locomotion scenes must use grounded horizontal floor translation rather
    than in-place walk cycles to avoid visible treadmilling.
  - `princess_donut` uses designed TTS voice `voice_zs11a9t2v6o6`
    (`voices.json`), and `princess-donut.ts` supports `variant: 'sapient'` with
    talking visemes, Enchanted Tiara continuity, and `shoulder_perch` placement
    on Carl's outer left leather shoulder to avoid overlapping his face.
- **Daily `dcc-movie-generator` sidecar pipeline**: advances the active floor
  by one part per scheduled run via `parts.json` (auto-advancing floors upon
  completion), configures `voices.json` and `soundtrack.json`, validates new
  scenes at `720p` through Gate 1 asset audits, `audit_project.ts`, Gate 2
  visual/audio QA (`flash` subagents), `bun test`, and `self-review-commit`,
  then promotes to native `4K`, runs `stitch_movie.ts` for cumulative 4K
  `output/movie.mkv` plus standalone `output/parts/<NN>-<slug>-1080p.mkv`, runs
  Gate 3 publish audits, pushes to `main`, and notifies Slack.
- **DCC tests**: `tests/dcc-floor-1.test.ts` (renamed from
  `tests/dungeon-crawler-carl.test.ts`; includes `renderPreview()` smoke tests;
  full-project suites with 32+ scenes require extended test timeouts as scene
  counts grow), `tests/dcc-proposals.test.ts` (Floors 2–9
  structure/continuity/formatting via `bun test`), and
  `test_dcc_movie_generator.py`.
- **User visual & canon preferences (`dcc-floor-*`)**:
  - Omit artificial neon blue rim stripes on Carl and Princess Donut.
  - Carl: worn dark leather jacket bare-chested, heart boxers, and toggleable
    `pink_crocs` / `left_croc_only` / `barefoot` footwear.
  - Princess Donut: plush tortoiseshell Persian fur silhouette.
  - Seattle collapse: depict all buildings destroyed (no standing buildings).
