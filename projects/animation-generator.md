---
topic: animation-generator
category: project
tags: [project, animation-generator]
updated_at: 2026-12-10T07:33:13.008248+00:00
compacted_at: 2026-12-10T07:33:13.008248+00:00
compacted_bullets: 40
confidence: 0.95
---

# Project: Animation-Generator

## Architecture & Active Projects

- Stored on `unraid-nas` at `/mnt/user/ai/animation-generator`, bind-mounted via
  `stacks/unraid-nas/ai/compose.yaml` to `/workspace/animation-generator`.
- Pluggable multi-style layout: style-agnostic pipeline (rendering, audio,
  subtitles, stitching, kinematics, auditing) lives at repo root; art-style
  primitives/rules live in `.agents/skills/`. Register new styles in
  `.agents/skills/scene-audit/SKILL.md`, `AGENTS.md`, and `README.md`.
- Assets are programmatic TypeScript SVG modules rasterized via
  `@resvg/resvg-js` (no image models). Static TTFs in `resources/fonts/` replace
  variable fonts for popups, HUDs, and `title-card-stage.ts`: `Cinzel.ttf`,
  `Cinzel-Bold.ttf` (400/700), `Outfit.ttf`, `Outfit-SemiBold.ttf`,
  `Outfit-Bold.ttf`, `Outfit-ExtraBold.ttf` (400/600/700/800).
- Project layout under `projects/<slug>/`: `project.json`, `chapters/` or
  `parts.json` + `parts/<NN>-<slug>.md`, `voices.json`, `soundtrack.json`
  (ambience + Lyria cues), `assets/{characters,props,sets}/*.ts`,
  `scenes/<slug>/` (`script.json`, `scene.ts`, `timeline.json`,
  `audio/sound_manifest.json`, `qa_sheet.png`, `qa_proxy.mp4`, `scene.mkv`),
  and stitched `output/movie.mkv` masters (stem-mixed audio, embedded `.srt`;
  `.mkv` gitignored).
- Completed movies symlink into `movies/` (`movies/.gitkeep` tracked; `*.mkv`
  gitignored) as relative `../projects/<slug>/output/movie.mkv` with sanitized
  titles (`:` -> ` - `, e.g., `Harry Potter and the Philosopher's Stone.mkv`,
  `Dungeon Crawler Carl - Floor 1.mkv`). `bun scripts/link_movies.ts`
  (`tests/link-movies.test.ts`) verifies all parts/chapters are `completed` with
  non-empty `scenes` and updates links.
- Active 4K projects (headless sidecars skip `update_steps`/`update_focus`):
  - `dcc-floor-1`: complete (11/11 parts, 60 scenes; Book 1 Ch. 1–27).
  - `dcc-floor-2`: complete (11/11 parts; Book 1 Ch. 28–47 + Epilogue).
  - `dcc-floor-3`: 4/13 parts complete (through Part 04 "The Medium Skyfowl
    Murders", Book 2 Ch. 7–8; 22 scenes total, including Part 03 "Grimaldi's
    Traveling Circus", Ch. 5–6).
  - `philosophers-stone`: complete (17/17 chapters, 103 scenes).
  - `chamber-of-secrets`: 8/18 UK chapters complete (through Ch. 8 "The Deathday
    Party", scenes 43–48); advances the ordered 7-book Harry Potter lineup via
    committed `chapters.json` and `auditBackgroundContinuity` in
    `tests/<movie-slug>.test.ts`.
  - `neutron-star-demo`: 4K `kurzgesagt-animation` reference ("Inside a Neutron
    Star") defining `kurzgesagt-bird.ts` (`scientist`, `astronaut`, `citizen`)
    and `cosmic-stage.ts`.
  - `harry-potter-test`: test project.

## Rendering, Stitching & Verification

- **720p-first workflow**: iterate, run Gate 2 QA, `bun test`, and
  `self-review-commit` at `720p` (`1280x720`), deferring native `4K`
  (`3840x2160` HEVC) until gates and review pass. Matches SVG stage
  (`DEFAULT_STAGE_WIDTH=1280`, `DEFAULT_STAGE_HEIGHT=720`), cuts pixels 9x,
  keeps `SvgWorkerPool` active (`width > 640`), produces identical `640x360`
  `qa_sheet.png` and `640x360 @ 12fps` `qa_proxy.mp4`, and speeds renders
  (~9.07s vs. ~10.67s–18.47s wall time/video-sec).
- **Skipping & render lock**: `scripts/render_scene.ts --skip-existing` checks
  dimensions via `probeMedia()`, auto re-rendering `720p` drafts on
  `--resolution 4k`. Concurrent 4K render/export jobs serialize via a shared
  container render lock covering sequential 4K batches, 4K/1080p stitching, Gate
  3 audits, `tests/pipeline.test.ts`, and `tests/<project>.test.ts`.
- **Stitching (`scripts/stitch_movie.ts`)**: builds cumulative 4K HEVC
  `output/movie.mkv` with `--scenes <glob>`, `--chapter <N|all>`,
  `--part <N|all>`, and `--skip-existing` (`filterSceneFoldersByGlob`,
  `resolveManifestSubsetTargets`, `stitchSingleTarget`). Reuses
  `.stitch-cache/movie` to stream-copy video on 4K audio re-mixes;
  `--chapter`/`--part` default to `1080p` (`1920x1080` HEVC) at
  `output/{chapters,parts}/<NN>-<slug>-1080p.mkv` with a temp cache cleaned in
  `finally` and 4 decode threads for `norm_*`.
- **Rebuild & publish checks**: after rigging/primitive changes, refresh
  turnaround sheets, re-render all scenes, and re-stitch `output/movie.mkv`.
  Verify 4K masters and 1080p exports via
  `audit_project.ts --check-movie --resolution 4k`, spot-check `qa_sheet.png`,
  run `link_movies.ts`, and run `bun test`.

## Art Styles, Rigging & Scene APIs

- **`cel-animation`** (`.agents/skills/cel-animation/`, preserved with shims and
  tests for Harry Potter): bold ink outlines, flat fills, stepped cel shadows,
  two-pass `<rect>` capsule limbs, and model sheets
  (`front`/`three_quarter`/`side`, 5 visemes, blink states). Concentric two-pass
  rigging (`renderTaperedCapsulePath`, `renderCelArm`, `renderCelLeg`,
  `renderCelNeck`, `renderCharacterModelSheet`) lives in `scripts/rigging.ts`
  (re-exported in `scripts/common.ts`) with shims in
  `.agents/skills/cel-animation/scripts/` (`render_asset.ts`, `render_scene.ts`,
  `common.ts`).
- **`graphic-novel-animation`** (`.agents/skills/graphic-novel-animation/`):
  full-color, scene-driven adult comic style (not noir-only) with sculpted
  cubic-Bézier anatomy (`primitives.ts`), 2-point perspective, ink hatching, and
  scene-specific color scripts; includes `buildBarefootPath` merged into
  `renderGraphicLeg` (no barefoot ankle seam lines), `frontBarefootBounds`, and
  enlarged `renderSystemHudPanel` (explicit `height` required). Pacing/staging:
  60–110s scenes (~120–220 spoken words, 6–12+ beats incl. reaction/breathing),
  5–10s multi-shot cuts (no static wide shots >10s), dense FG/MG/BG sets,
  `angle: 'side'` rigs for horizontal walks, and signed `worldX` stride.
- **`kurzgesagt-animation`** (`.agents/skills/kurzgesagt-animation/SKILL.md`):
  lineless flat-vector SVG style; `primitives.ts` exports `KURZ_PALETTES`,
  `KURZ_BIRD_COLORWAYS`, and renderers (`renderKurzDefs`, `renderKurzBird`,
  `renderKurzSphere`, `renderKurzCloud`, `renderKurzStarfield`,
  `renderKurzCallout`, `renderKurzScaleBar`, `renderKurzRingChart`,
  `renderKurzBanner`, `renderKurzHuman`, `renderKurzModelSheet`).
- **Humanoid arm/hand primitives** (`tests/graphic-novel.test.ts`):
  graphic-novel (`renderGraphicArm`, `renderSculptedForearmPath`,
  `buildGraphicHand`) and cel (`renderCelArm`, `renderCelForearmPath`,
  `buildCelHand`) primitives share flush wrist terminations with bare-forearm
  taper (`bareForearm` on cel), open-top Pass 1 ink contours + tucked
  stroke-free Pass 2 fills, wrist-coupled hand sizing (`wWrist`, `palmScale`),
  front-view right-arm thumb mirroring (`thumbDir`), bare-wrist shadow
  continuity (graphic-novel), and sculpted Bézier silhouettes for all 5
  `HandPose` states (`relaxed`, `fist`, `point`, `open_palm`, `cup`).
- **Scene, set & math APIs** (enforced by `audit_project.ts` + unit tests):
  `FrameInput` (`activeSpeaker`, `beatId`, `viseme`); `FrameOutput.actors`
  locomotion telemetry (`worldX`, `facing`, `walkPhase`, `walkAmount`,
  `stepSpanPx`) and cutaway metadata; anchor shot cutoffs and cutaways in
  `scene.ts` to `beatStart`/`beatEnd` (not hardcoded timestamps) to stay synced
  across TTS re-synthesis; `parabolicArc(...)` returns `{ x, y, tangentDeg }`
  (read fields explicitly to avoid `NaN`); `visibleWorldIndexRange` returns
  `{ firstIndex, lastIndex }`; `GraphicShaft` takes `xTop`, `widthTop`, `xBot`,
  `widthBot`.

## Audio, Voices & Kinematics

- **Voices & TTS**: reuse Gemini `voice_id` entries in `voices.json` across
  parts/sequels (`dcc-floor-1`/`dcc-floor-2` share Carl `voice_8urr55rgh9zf` and
  Princess Donut `voice_zs11a9t2v6o6`; `chamber-of-secrets` created new IDs from
  `philosophers-stone` to age up child characters). Keep `script.json`
  `line.style` prompts (`tts_synth.py`, `audio_synth.py`, `subtitles.ts`) to
  0–5 word pure vocal-delivery cues—no visual blocking, trait overrides, or
  prepended `default_style` personas—for `gemini-3.8-flash-tts` accent/timbre
  stability; add accent anchors (`"British, ..."`) on emotional/quiet/urgent
  beats for non-US voices; use low-register cues instead of
  `shouting`/`yell`/`roaring`/`startled` on deep voices; leave `line.text`
  untouched where tests assert canonical chapter text.
- **Audio mixing** (`scripts/audio_mix.ts`, cel shim, `tests/pipeline.test.ts`):
  `mixMovieAudio` renders spans at natural duration, positions tracks in-memory
  via `combineWavTracks` (`PositionedWavTrack`: FFmpeg `adelay` +
`apad`/`atrim`)
  across dialogue, ambience, music, and SFX buses, and deletes per-span temps
  after each stem master (`master_{dialogue,ambience,music,sfx}.wav`) finishes
  to prevent `O(N^2)` temp disk growth. `renderSpanWav` loops short
  ambience/music via `buildLoopedConformFilter` (`O(1)` `qsin` equal-power
  crossfade tile; `aloop` fallback for ultra-short sources). `runFfmpeg`
  (`scripts/common.ts`) spills `-filter_complex` args >32 KiB into temp
  `-filter_complex_script` files (cleaned post-run) to prevent Linux `E2BIG` on
  high-cue mixes (e.g., 364 SFX cues).
- **Walk-cycle kinematics** (`scripts/{kinematics,audit,audit_project}.ts`):
  `computeStepSpanPx` and signed `worldX` in `computeStridePhase` drive toe-off
  knee flex and heel-strike cushioning; `auditSceneWalkCycles` flags
  moonwalking, rigid sliding (`isGroundedNonWalk`), `walkPhase` speed snaps, and
  walk-in-place before visual QA.

## QA Gates, Auditing & Source Material

- **Shared `scene-audit` skill** (`.agents/skills/scene-audit/SKILL.md`): 3
  exhaustive gates requiring explicit `PASS`/`FAIL` per target and checklist
  item (no `N/A` skips or subset sampling):
  - **Gate 1 (Assets)**: visual/stride checks on every `*_sheet.png`, plus
    `auditPoseConnectivity` (`scripts/render_asset.ts`, flood-fill + `1px`
    erosion) enforcing single-component silhouettes (rejects detached limbs,
    floating hands/heads, `<3px` pinched joints).
  - **Gate 2 (Scenes)**: `qa_sheet.png` and `qa_proxy.mp4` visual/audio audit on
    every new/edited scene (including stationary dialogue): moonwalking,
    backward sliding, stiff-leg skating, facing-vs-travel consistency, `>12s`
    static holds (DCC enforces shots `<= 8s`, HUD/sign clearance, occlusion,
    cut-masked character transfers), lip-sync, audio quality, and downscaled HUD
    legibility.
  - **Gate 3 (Publish)**: stitched 4K `output/movie.mkv` and standalone 1080p
    part/chapter exports.
- **Visual/audio QA delegation**: across `scene-audit`, `cel-animation`, and
  `graphic-novel-animation`, invoke each gate's read-only `research` subagent on
  `flash` once—passing only rendered outputs (`*_sheet.png`, `qa_sheet.png`,
  `qa_proxy.mp4`) and `script.json`/`soundtrack.json`—and reuse it via
  `send_message` with only updated paths during fix-and-re-audit loops
  (complementary to `self-review-commit`, which audits git diffs via a `self`
  subagent).
- **Pre-review audit (`scripts/audit_project.ts`,
`tests/audit-project.test.ts`)**:
  validates `script.json` against `voices.json`, `soundtrack.json`, beat IDs,
  `dissolve` overlaps, and `audio_synth.py`-compatible specs (`music: false`,
  inline music `prompt`, stinger SFX `{ type: "stinger", prompt }`,
  `ambience: "synth:<name>"`, library paths, object ambience forms); probes
  `scene.mkv`/`output/movie.mkv` streams, subtitles, durations, and on-disk
  `qa_sheet.png`/`qa_proxy.mp4`/`sound_manifest.json` stem paths; uses FFmpeg
  `volumedetect` (`parseVolumedetect`, `measureAudioVolume`) to flag silent
  tracks, clipping, resolution mismatches, stale `movie.mkv`, and `>6 dB`
  scene-to-scene loudness jumps.
- **Source EPUBs**: `scripts/extract_epub.py` splits EPUBs into gitignored
  per-chapter `projects/<slug>/source/` directories (`.gitignore` excludes
  `*.epub`, `source/`, and `projects/**/source/`). Passing book text into
  prompts is skipped for Harry Potter; DCC EPUBs (Books 1–8 by Matt Dinniman,
  copied from NAS `Books/Matt Dinniman` into gitignored `source/epubs/`) are
  used to regenerate scripts and audit/update parts.

## Dungeon Crawler Carl (DCC) Series

- **Scope, versioning & blueprints**: per-floor 4K `graphic-novel-animation`
  movies (60–120 min) under `projects/dcc-floor-*` (sorted numerically by start
  floor, separate from Harry Potter): `dcc-floor-1` (renamed from
  `projects/dungeon-crawler-carl/`), `dcc-floor-2`–`dcc-floor-5`,
  `dcc-floor-6-7`, `dcc-floor-8`, `dcc-floor-9` (through *This Inevitable
  Ruin*), and Book 8's `dcc-floor-10-11`. Short companion floors stay combined
  (`dcc-floor-6-7`, `dcc-floor-10-11`; potentially `dcc-floor-4-5`), and
  versioned remakes (`dcc-floor-1-v2`, `dcc-floor-2-v2`) live alongside
  untouched v1 projects. Uses incremental `parts.json` manifests (conserving
  quota vs. 1-chapter-per-part HP) and `proposal/{overview,part-XX}.md`
  blueprints (show-don't-tell visuals, selective Carl V.O., comedic System
  AI/HUD panels, floor canon boundaries, biome/gear/voice/soundtrack continuity,
  and paraphrased R-rated dialogue to avoid copyright recitation blocks).
- **Daily `dcc-movie-generator` sidecar**: advances the active floor one part
  per run via `parts.json` (auto-advancing floors on completion); configures
  `voices.json`/`soundtrack.json`, runs 720p-first Gate 1/2, `audit_project.ts`,
  `bun test`, and `self-review-commit`, promotes to 4K, stitches 4K
  `output/movie.mkv` + 1080p part export, runs Gate 3, pushes to `main`, and
  notifies Slack.
- **Tests**: `tests/dcc-floor-1.test.ts` (renamed from
  `tests/dungeon-crawler-carl.test.ts`; includes `renderPreview()` smoke tests;
  32+ scene suites need extended timeouts), `tests/dcc-proposals.test.ts`
  (Floors 2–9 structure/continuity/formatting), and
  `test_dcc_movie_generator.py`.
- **Assets, canon & scene conventions (`dcc-floor-*`)**:
  - `dcc-floor-1` opens with `carl.ts`, `princess-donut.ts`,
    `seattle-collapse.ts`, `title-card-stage.ts`, and scenes `01-the-collapse`,
    `02-title-card`; `dungeon-corridor.ts` renders fixed flagstone perspective,
    so corridor locomotion must use grounded horizontal floor translation
    instead of in-place walk cycles to avoid treadmilling.
  - Omit artificial neon blue rim stripes on Carl and Princess Donut; depict all
    Seattle collapse buildings destroyed (none standing). Carl wears a worn dark
    leather jacket bare-chested, heart boxers, and toggleable `pink_crocs` /
    `left_croc_only` / `barefoot` footwear; `princess-donut.ts` uses plush
    tortoiseshell Persian fur, `variant: 'sapient'` talking visemes, Enchanted
    Tiara continuity, and `shoulder_perch` on Carl's outer left leather shoulder
    (clear of his face).
  - `dcc-floor-2` carry-overs: barefoot desperado Carl (`sylph_buffed`),
    `armored_skirt` Princess Donut, Bugaboo Mordecai, and juvenile Mongo
    (`mongoStepSpanPx`).
  - Use valid mood literals (`'smirk'`, not `'smug'`; `'grim'` to seal Carl's
    mouth on V.O. beats) and unique `idPrefix`-scoped SVG IDs
    (`${idPrefix}_vignette`, `${idPrefix}_hatch_light`) in
    `renderGraphicAtmosphere` helpers.
