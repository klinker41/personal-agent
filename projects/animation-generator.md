---
topic: animation-generator
category: project
tags: [project, animation-generator]
updated_at: 2026-12-04T16:15:00+00:00
compacted_at: 2026-12-04T16:15:00+00:00
compacted_bullets: 49
confidence: 0.95
---

# Project: Animation-Generator

## Storage & Architecture

- Stored on `unraid-nas` at `/mnt/user/ai/animation-generator` and bind-mounted
  into the Antigravity container (`stacks/unraid-nas/ai/compose.yaml`) at
  `/workspace/animation-generator`.
- Pluggable multi-style architecture: style-agnostic pipeline logic (rendering,
  audio, subtitles, stitching, kinematics, auditing) lives at the repo root;
  style-specific primitives and visual rules live under `.agents/skills/`.
- Assets are programmatic TypeScript SVG modules rasterized via
  `@resvg/resvg-js` (not image models), bundling static TTF weights under
  `resources/fonts/`: `Cinzel.ttf`, `Cinzel-Bold.ttf` (400/700), `Outfit.ttf`,
  `Outfit-SemiBold.ttf`, `Outfit-Bold.ttf`, and `Outfit-ExtraBold.ttf`
  (400/600/700/800) for readable popups, HUDs, and `title-card-stage.ts` title
  cards (replacing variable fonts).
- Multi-scene projects under `projects/<slug>/` contain `project.json`,
  `chapters/` (chapter-based) or `parts.json` + `parts/<NN>-<slug>.md`
  (part-based), `voices.json`, `soundtrack.json` (ambience and Lyria cues),
  `assets/{characters,props,sets}/*.ts`, `scenes/<slug>/` (`script.json`,
  `scene.ts`, `timeline.json`, `audio/sound_manifest.json`, `qa_sheet.png`,
  `qa_proxy.mp4`, `scene.mkv`), and stitched `output/movie.mkv` masters with
  stem-mixed audio and embedded `.srt` subtitles (`.mkv` files are gitignored).
- Completed movies are symlinked in `movies/` (tracked via `movies/.gitkeep`,
  `movies/*.mkv` gitignored) as relative links
  (`../projects/<slug>/output/movie.mkv`) with sanitized titles (`:` -> ` - `,
  e.g., `Harry Potter and the Philosopher's Stone.mkv`,
  `Dungeon Crawler Carl - Floor 1.mkv`). `scripts/link_movies.ts`
  (`bun scripts/link_movies.ts`, tested in `tests/link-movies.test.ts`)
  verifies all parts/chapters are `completed` with non-empty `scenes` and
  maintains these symlinks.
- Active 4K projects: `dcc-floor-1` (11/11 parts, 60 scenes, complete),
  `dcc-floor-2` (11 parts, Book 1 Ch. 28+), `philosophers-stone` (17/17
  chapters, 103 scenes, complete), `chamber-of-secrets` (18 UK chapters,
  advancing across the ordered 7-book Harry Potter lineup via git-committed
  `chapters.json` manifests, with `auditBackgroundContinuity` checks in
  `tests/<movie-slug>.test.ts`), and `harry-potter-test`. Scheduled headless
  sidecar runs skip `update_steps`/`update_focus` for efficiency.

## Rendering, Iteration & Stitching

- **720p-first workflow**: iterate scenes and run Gate 2 QA, `bun test`, and
  `self-review-commit` at `720p` (`1280x720`), deferring native `4K`
  (`3840x2160` HEVC) promotion until all gates and code review pass. `1280x720`
  matches native SVG stage coordinates (`DEFAULT_STAGE_WIDTH=1280`,
  `DEFAULT_STAGE_HEIGHT=720`), cuts pixel count 9x vs. 4K, keeps
  `SvgWorkerPool` active (`width > 640`), produces identical `640x360`
  `qa_sheet.png` and `640x360 @ 12fps` `qa_proxy.mp4` audit outputs, and
  improves throughput (~9.07s vs. ~10.67s–18.47s wall time per video-second)
  without quality regressions.
- **Resolution-aware rendering**: `scripts/render_scene.ts --skip-existing`
  uses `probeMedia()` to skip renders only when dimensions match the target
  resolution, so `720p` drafts re-render automatically on `--resolution 4k`.
- **Shared render lock**: concurrent project render/export jobs (e.g.,
  `dcc-floor-2` and `chamber-of-secrets`) serialize via a shared render lock,
  running sequential 4K render batches, 4K master and 1080p chapter/part
  stitching, and Gate 3 audits alongside `tests/pipeline.test.ts` and
  per-project `tests/<project>.test.ts` suites.
- **Stitching (`scripts/stitch_movie.ts`)**: builds cumulative 4K HEVC
  `output/movie.mkv` and supports `--scenes <glob>`, `--chapter <N|all>`,
  `--part <N|all>`, and `--skip-existing` (via `filterSceneFoldersByGlob`,
  `resolveManifestSubsetTargets`, and `stitchSingleTarget`).
  - Reuses cached smart-stitch video segments in `.stitch-cache/movie` to
    stream-copy video when re-mixing audio for 4K `output/movie.mkv` masters
    without re-rendering frames; verify final masters with
    `audit_project.ts --check-movie --resolution 4k`.
  - `--chapter` and `--part` default to `1080p` (`1920x1080` HEVC) at
    `output/chapters/<NN>-<slug>-1080p.mkv` and
    `output/parts/<NN>-<slug>-1080p.mkv`, using a temp cache directory cleaned
    up in `finally` and 4 decode threads for `norm_*`.

## Art-Style Skills, Rigging & Scene APIs

- **`cel-animation`** (`.agents/skills/cel-animation/`, preserved with shims
  and tests for Harry Potter movies like `philosophers-stone` and
  `chamber-of-secrets`): enforces bold ink outlines, flat fills, stepped cel
  shadows, two-pass `<rect>` capsule limbs, and standardized model sheets
  (`front`/`three_quarter`/`side` views, 5 visemes, blink states) via
  `AGENTS.md` and `.agents/skills/cel-animation/SKILL.md`. Concentric two-pass
  rigging primitives (`renderTaperedCapsulePath`, `renderCelArm`,
  `renderCelLeg`, `renderCelNeck`, `renderCharacterModelSheet`) live in
  `scripts/rigging.ts` (re-exported via `scripts/common.ts`) with shims in
  `.agents/skills/cel-animation/scripts/` (`render_asset.ts`,
  `render_scene.ts`, `common.ts`).
- **`graphic-novel-animation`** (`.agents/skills/graphic-novel-animation/`):
  full-color, scene-driven adult comic style with sculpted cubic-Bézier anatomy
  in `primitives.ts`, 2-point perspective staging, ink hatching, and
  scene-specific color scripts (not noir-only). Includes `buildBarefootPath`
  merged into `renderGraphicLeg` (no ankle seam lines on barefoot rigs),
  `frontBarefootBounds`, and enlarged `renderSystemHudPanel` panels/typography
  (requires an explicit `height` parameter).
  - Narrative & staging defaults (`SKILL.md`): slower-paced 60–110s scenes
    (~120–220 spoken words, 6–12+ beats including reaction/breathing beats),
    5–10s multi-shot cuts (no static wide shots >10s), dense
    foreground/midground/background set detail, `angle: 'side'` rigs for
    horizontal walks, and signed `worldX` stride calculation.
- **Shared humanoid arm/hand primitives** (verified via `bun test`, including
  `tests/graphic-novel.test.ts`): implemented in
  `.agents/skills/graphic-novel-animation/primitives.ts` (`renderGraphicArm`,
  `renderSculptedForearmPath`, `buildGraphicHand`) and
  `.agents/skills/cel-animation/primitives.ts` (`renderCelArm`,
  `renderCelForearmPath`, `buildCelHand`). Both use flush forearm wrist
  terminations with anatomical bare-forearm tapering (`bareForearm` on cel
  arms), open-top Pass 1 ink contours with tucked stroke-free Pass 2 fills,
  wrist-coupled hand sizing (`wWrist`, `palmScale`), front-view right-arm thumb
  mirroring (`thumbDir`), bare-wrist shadow continuity on graphic-novel rigs,
  and sculpted Bézier silhouettes for all five `HandPose` states (`relaxed`,
  `fist`, `point`, `open_palm`, `cup`).
- **Scene, set & math API conventions** (enforced by `audit_project.ts` and
  unit tests): `FrameInput` provides `activeSpeaker`, `beatId`, and `viseme`;
  `FrameOutput.actors` tracks locomotion telemetry (`worldX`, `facing`,
  `walkPhase`, `walkAmount`, `stepSpanPx`) and cutaway metadata;
  `parabolicArc(...)` returns `{ x, y, tangentDeg }` (read fields explicitly
  rather than as a scalar or tuple to avoid `NaN` in projectile transforms);
  `visibleWorldIndexRange` returns `{ firstIndex, lastIndex }`; and
  `GraphicShaft` volumetric light beams take `xTop`, `widthTop`, `xBot`, and
  `widthBot`.

## Audio, Voices & Kinematics

- **Voices & TTS style**:
  - Cross-part and sequel voice consistency relies on reusing Gemini designed
    `voice_id` entries in each project's `voices.json` (e.g., `dcc-floor-1` and
    `dcc-floor-2` share Carl `voice_8urr55rgh9zf` and Princess Donut
    `voice_zs11a9t2v6o6`; `chamber-of-secrets` intentionally created new IDs
    from `philosophers-stone` to age up child characters).
  - Per-line TTS `style` prompts across scripts and the TTS pipeline
    (`scripts/tts_synth.py`, `scripts/audio_synth.py`, `scripts/subtitles.ts`)
    must stay concise (2–5 word pure vocal-delivery cues without visual stage
    blocking, trait overrides, or prepended `default_style` personas) to
    preserve accent and timbre consistency on `gemini-3.8-flash-tts`.
- **Audio mixing** (`scripts/audio_mix.ts` and
  `.agents/skills/cel-animation/scripts/audio_mix.ts`: `renderSpanWav`,
  `combineWavTracks`, `mixSceneAudio`, `mixMovieAudio`; unit, end-to-end, and
  regression tests in `tests/pipeline.test.ts` via `bun test`):
  - `mixMovieAudio` renders spans at natural duration instead of pre-padding
    temp WAVs to full movie length, positions tracks in-memory via
    `combineWavTracks` (`PositionedWavTrack` with FFmpeg `adelay` +
    `apad`/`atrim`) across dialogue, ambience, music, and SFX buses, and
    deletes per-span temp files after each stem master (`master_dialogue.wav`,
    `master_ambience.wav`, `master_music.wav`, `master_sfx.wav`) completes,
    preventing `O(N^2)` temp disk growth on multi-scene renders.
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
  coverage (explicit `PASS`/`FAIL` verdict per target asset/scene and checklist
  item; no `N/A` skips or subset sampling):
  - **Gate 1 (Assets)**: visual asset and stride-cycle checks on every target
    asset's `*_sheet.png`, plus `auditPoseConnectivity` in
    `scripts/render_asset.ts` (pixel flood-fill + `1px` erosion) enforcing
    single-component silhouettes and rejecting detached limbs, floating
    hands/heads, or `<3px` pinched joints across all poses.
  - **Gate 2 (Scenes)**: `qa_sheet.png` and `qa_proxy.mp4` visual/audio audit
    on every new or edited scene (including stationary dialogue), checking
    moonwalking, backward sliding, stiff-leg skating, facing-vs-travel
    consistency, `>12s` static holds (DCC runs enforce shot durations `<= 8s`,
    HUD/sign clearance, occlusion, and cut-masked character transfers),
    lip-sync, audio quality, and downscaled HUD legibility.
  - **Gate 3 (Publish)**: stitched master `output/movie.mkv` and standalone
    1080p part/chapter export audit.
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
  non-DCC projects like `philosophers-stone` and `chamber-of-secrets`),
  covering Floors 1–9 through *This Inevitable Ruin*: `dcc-floor-1` (renamed
  from `projects/dungeon-crawler-carl/`), `dcc-floor-2`, `dcc-floor-3`,
  `dcc-floor-4`, `dcc-floor-5`, `dcc-floor-6-7` (combining short Floors 6–7;
  other short floors may group, e.g., `dcc-floor-4-5`), `dcc-floor-8`, and
  `dcc-floor-9`.
- **Uniform floor layout** (60–120 min movies): machine-readable `parts.json`
  manifest for incremental part-by-part generation (conserving quota vs. the
  1-chapter-per-part Harry Potter pattern), screenplays in
  `parts/<NN>-<slug>.md`, LLM-ingestible blueprints (`proposal/overview.md`,
  `proposal/part-XX.md`), procedural assets in
  `assets/{characters,props,sets}/*.ts`, and scenes in
  `scenes/<NN>-<slug>/scene.ts` + `script.json`.
- **`dcc-floor-1` specifics**:
  - Covers Book 1 Ch. 1–27 across 11 sequential multi-scene parts; initial
    assets (`carl.ts`, `princess-donut.ts`, `seattle-collapse.ts`,
    `title-card-stage.ts`) and opening scenes (`01-the-collapse`,
    `02-title-card`).
  - `proposal/` blueprints (`overview.md`, `part-01.md`–`part-11.md`) specify
    show-don't-tell visuals, selective Carl V.O., comedic System AI/HUD panels,
    Floor 1 vs. Floor 2 canon boundaries, biome/gear/voice/soundtrack
    continuity registries, and paraphrased R-rated dialogue to avoid LLM
    copyright recitation blocks.
  - `dungeon-corridor.ts` renders fixed flagstone perspective, so corridor
    locomotion scenes must use grounded horizontal floor translation rather
    than in-place walk cycles to avoid visible treadmilling.
  - `princess-donut.ts` supports `variant: 'sapient'` with talking visemes,
    Enchanted Tiara continuity, and `shoulder_perch` placement on Carl's outer
    left leather shoulder to avoid overlapping his face.
- **Daily `dcc-movie-generator` sidecar pipeline**: advances the active floor
  by one part per scheduled run via `parts.json` (auto-advancing floors upon
  completion), configures `voices.json` and `soundtrack.json`, validates new
  scenes at `720p` through Gate 1 asset audits, `audit_project.ts`, Gate 2
  visual/audio QA (`flash` subagents), `bun test`, and `self-review-commit`,
  promotes to native `4K`, runs `stitch_movie.ts` for cumulative 4K
  `output/movie.mkv` plus standalone `output/parts/<NN>-<slug>-1080p.mkv`, runs
  Gate 3 publish audits, pushes to `main`, and notifies Slack.
- **DCC tests**: `tests/dcc-floor-1.test.ts` (renamed from
  `tests/dungeon-crawler-carl.test.ts`; includes `renderPreview()` smoke tests;
  full-project suites with 32+ scenes need extended timeouts),
  `tests/dcc-proposals.test.ts` (Floors 2–9 structure/continuity/formatting via
  `bun test`), and `test_dcc_movie_generator.py`.
- **User visual & canon preferences (`dcc-floor-*`)**:
  - Omit artificial neon blue rim stripes on Carl and Princess Donut.
  - Carl: worn dark leather jacket bare-chested, heart boxers, and toggleable
    `pink_crocs` / `left_croc_only` / `barefoot` footwear (carrying forward
    barefoot desperado Carl with `sylph_buffed` variant, `armored_skirt`
    Princess Donut, Bugaboo Mordecai, juvenile Mongo with `mongoStepSpanPx`,
    and Floor 1 `voice_id` continuity into `dcc-floor-2`).
  - Princess Donut: plush tortoiseshell Persian fur silhouette.
  - Seattle collapse: depict all buildings destroyed (no standing buildings).
  - DCC scene conventions: use valid character mood literals (`'smirk'`, not
    `'smug'`; `'grim'` to seal Carl's mouth on V.O. beats) and unique
    `idPrefix`-scoped SVG IDs (`${idPrefix}_vignette`,
    `${idPrefix}_hatch_light`) in `renderGraphicAtmosphere` helpers.
