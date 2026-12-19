---
topic: animation-generator
category: project
tags: [project, animation-generator]
updated_at: 2026-12-19T07:31:37.753148+00:00
compacted_at: 2026-12-19T07:31:37.753148+00:00
compacted_bullets: 45
compacted_chars: 15354
confidence: 0.95
---

# Project: Animation-Generator

## Architecture & Repo Layout

- **Repo & mount**: `unraid-nas` (`/mnt/user/ai/animation-generator`), bound via
  `stacks/unraid-nas/ai/compose.yaml` to `/workspace/animation-generator`.
  Headless sidecars skip `update_steps`/`update_focus`.
- **Multi-style layout**: style-agnostic pipeline (rendering, audio, subtitles,
  stitching, kinematics, auditing) lives at repo root; art styles live in
  `.agents/skills/`. Register new styles in
  `.agents/skills/scene-audit/SKILL.md`, `AGENTS.md`, and `README.md`.
- **Assets & fonts**: TypeScript SVG modules rasterized via `@resvg/resvg-js`
  (no image models, except `ledger-sketch-animation`). Static TTFs in
  `resources/fonts/` (`Cinzel{,-Bold}.ttf` 400/700;
  `Outfit{,-SemiBold,-Bold,-ExtraBold}.ttf` 400/600/700/800) replace variable
  fonts for popups, HUDs, `title-card-stage.ts`, and Canvas 2D.
- **Project layout (`projects/<slug>/`)**: `project.json`, `chapters/` or
  `parts.json` + `parts/<NN>-<slug>.md`, `voices.json`, `soundtrack.json`
  (ambience + Lyria cues), `assets/{characters,props,sets}/*.ts`,
  `scenes/<slug>/` (`script.json`, `scene.ts`, `timeline.json`,
  `audio/sound_manifest.json`, `qa_sheet.png`, `qa_proxy.mp4`, `scene.mkv`),
  and gitignored `output/movie.mkv` (stem-mixed audio, embedded `.srt`).
- **Source EPUBs**: `scripts/extract_epub.py` splits EPUBs into gitignored
  `projects/<slug>/source/` (`*.epub`, `source/`, `projects/**/source/`).
  Skipped for HP; DCC Books 1-8 (NAS `Books/Matt Dinniman` -> `source/epubs/`)
  ground v2+ blueprints, script regen, and part audits.
- **Movie symlinks (`scripts/link_movies.ts`, `tests/link-movies.test.ts`)**:
  populates `movies/` (`.gitkeep`, Jellyfin import) with sanitized titles
  (`:` -> ` - `). In-progress projects link `output/{parts,chapters}/` MKVs to
  `movies/<Title>/{Part,Chapter} <NN> - <Title>.mkv` (highest res:
  `4k`>`1440p`>`1080p`>`720p`, pruning stale links). Completed projects link
  `../projects/<slug>/output/movie.mkv` to `movies/<Title>.mkv` and clean part
  links/empty dirs without overwriting non-symlinks, foreign links, or real
  `.mkv` files.

## Active Projects

- `philosophers-stone`: complete (17/17 chapters, 103 scenes).
- `chamber-of-secrets`: 15/18 UK chapters (through Ch. 15 *Aragog*, after
  Ch. 14 *Cornelius Fudge*); advances 7-book HP lineup via committed
  `chapters.json` and `auditBackgroundContinuity` in
  `tests/<movie-slug>.test.ts`.
- DCC v1: `dcc-floor-1` complete (11/11 parts, 60 scenes, Book 1 Ch. 1-27);
  `dcc-floor-2` complete (11/11 parts, Book 1 Ch. 28-47 + Epilogue);
  `dcc-floor-3` 4/13 parts (22 scenes, through Part 04 *The Medium Skyfowl
  Murders*, Book 2 Ch. 7-8).
- DCC v2: `dcc-floor-1-v2` complete (12/12 parts, through Book 1 Ch. 26-27 /
  scene 66); `dcc-floor-2-v2` 7/11 parts (through Part 07 *The MOAB & Stairwell
  Pit*, Book 1 Ch. 40).
- `neutron-star-demo`: 4K `kurzgesagt-animation` reference ("Inside a Neutron
  Star") defining `kurzgesagt-bird.ts` (`scientist`, `astronaut`, `citizen`)
  and `cosmic-stage.ts`.
- `harry-potter-test`: test project.

## Rendering, Stitching & Verification

- **720p-first workflow**: iterate, Gate 2 QA, `bun test`, and
  `self-review-commit` at `720p` (`1280x720`, `DEFAULT_STAGE_WIDTH/HEIGHT`);
  defer `4K` (`3840x2160` HEVC) until gates/review pass. Cuts pixels 9x, keeps
  `SvgWorkerPool` active (`width > 640`), produces identical `640x360`
  `qa_sheet.png` and `640x360 @ 12fps` `qa_proxy.mp4`, and speeds renders
  (~9.07s vs. ~10.67-18.47s/video-sec).
- **Skipping & lock**: `scripts/render_scene.ts --skip-existing` probes dims
  via `probeMedia()`, auto re-rendering `720p` drafts on `--resolution 4k`.
  Shared container render lock serializes 4K batches, 4K/1080p stitching, Gate 3
  audits, `tests/pipeline.test.ts`, and `tests/<project>.test.ts`.
- **Stitching (`scripts/stitch_movie.ts`)**: builds 4K HEVC `output/movie.mkv`
  (`--scenes <glob>`, `--chapter <N|all>`, `--part <N|all>`, `--skip-existing`;
  recognizes `scene.canvas.ts`). Reuses `.stitch-cache/movie` to stream-copy
  video on 4K audio re-mixes. `--chapter`/`--part` default to `1080p` HEVC
  `output/{chapters,parts}/<NN>-<slug>-1080p.mkv` (temp cache cleaned in
  `finally`, 4 decode threads for `norm_*`).
- **Rebuild & publish**: after rigging/primitive edits, refresh turnarounds,
  re-render all scenes, re-stitch `output/movie.mkv`, run
  `audit_project.ts --check-movie --resolution 4k`, spot-check `qa_sheet.png`,
  run `link_movies.ts`, and run `bun test`.

## Art Styles, Engines & Scene APIs

- **`cel-animation`** (`.agents/skills/cel-animation/`, HP): bold ink outlines,
  flat fills, stepped shadows, two-pass `<rect>` capsule limbs, model sheets
  (`front`/`three_quarter`/`side`, 5 visemes, blinks). Rigging in
  `scripts/rigging.ts` (re-exported in `scripts/common.ts`; shims in skill
  `scripts/`): `renderTaperedCapsulePath`, `renderCelArm`, `renderCelLeg`,
  `renderCelNeck`, `renderCharacterModelSheet`.
- **`graphic-novel-animation`** (`.agents/skills/graphic-novel-animation/`):
  full-color, scene-driven adult comic (not noir-only); cubic-Bezier anatomy
  (`primitives.ts`), 2-pt perspective, ink hatching, color scripts,
  `buildBarefootPath` merged into `renderGraphicLeg` (no ankle seams),
  `frontBarefootBounds`, and enlarged `renderSystemHudPanel` (explicit
  `height` required). Staging: 60-110s scenes (~120-220 words, 6-12+ beats),
  5-10s multi-shot cuts (no static wide >10s), dense FG/MG/BG sets,
  `angle: 'side'` walks, signed `worldX` stride.
- **`kurzgesagt-animation`** (`.agents/skills/kurzgesagt-animation/`): lineless
  flat-vector SVG; `primitives.ts` exports `KURZ_PALETTES`,
  `KURZ_BIRD_COLORWAYS`, and `renderKurz{Defs,Bird,Sphere,Cloud,Starfield,`
  `Callout,ScaleBar,RingChart,Banner,Human,ModelSheet}`.
- **`canvas-webgl-2d`** (`.agents/skills/canvas-webgl-2d/`): Canvas 2D
  (`canvas2d_{painter,svg_bridge}.ts`) + WebGL2 2.5D compositor
  (`canvas2d_{compositor,types}.ts`) via headless Chromium/SwiftShader
  (`scripts/{webgl_browser,render_canvas_scene}.ts`), previewed with
  `scripts/preview_canvas.ts`. Supports `screenSpace` HUD planes,
  `stagePointToScreen`/`buildBoundedCamera25D`, bundled fonts, `--qa-only`,
  `--concurrency 1..4`, multi-scene `--ref-qa`. Defaults to `1080p`
  (`DEFAULT_CANVAS_RESOLUTION`); SVG skills default to `4k`
  (`DEFAULT_RESOLUTION`), overridable via `--resolution`/`--res`.
- **Shared arm/hand primitives** (`tests/graphic-novel.test.ts`):
  graphic-novel (`renderGraphicArm`, `renderSculptedForearmPath`,
  `buildGraphicHand`) and cel (`renderCelArm`, `renderCelForearmPath`,
  `buildCelHand`) share flush wrist ends with bare-forearm taper (`bareForearm`
  on cel), open-top Pass 1 ink + tucked stroke-free Pass 2 fills, wrist-coupled
  sizing (`wWrist`, `palmScale`), front-view right-arm thumb mirror
  (`thumbDir`), bare-wrist shadow continuity (graphic-novel), and 5 `HandPose`
  Bezier silhouettes (`relaxed`, `fist`, `point`, `open_palm`, `cup`).
- **Scene/math APIs** (enforced by `audit_project.ts` + tests): `FrameInput`
  (`activeSpeaker`, `beatId`, `viseme`); `FrameOutput.actors` telemetry
  (`worldX`, `facing`, `walkPhase`, `walkAmount`, `stepSpanPx`) and cutaway
  metadata; anchor cutoffs/cutaways to `beatStart`/`beatEnd`;
  `parabolicArc(...)` requires 6 args -> `{ x, y, tangentDeg }` (fewer produce
  `NaN`; assert mid-flight in tests); `visibleWorldIndexRange` ->
  `{ firstIndex, lastIndex }`; `GraphicShaft` takes `xTop`, `widthTop`, `xBot`,
  `widthBot`.

## Audio, Voices & Kinematics

- **Voices & TTS**: reuse `voice_id` in `voices.json` across parts/sequels
  (`dcc-floor-1`/`2` share Carl `voice_8urr55rgh9zf` and Princess Donut
  `voice_zs11a9t2v6o6`; `chamber-of-secrets` made new IDs to age children).
  Keep `script.json` `line.style` (`tts_synth.py`, `audio_synth.py`,
  `subtitles.ts`) to 0-5 word vocal-delivery cues (no blocking, traits, or
  prepended `default_style`) for `gemini-3.8-flash-tts` stability; add accent
  anchors (`"British, ..."`) on emotional/quiet/urgent non-US beats; use
  low-register cues instead of `shouting`/`yell`/`roaring`/`startled` on deep
  voices; keep canonical `line.text` intact where tests assert it.
- **Audio mixing** (`scripts/audio_mix.ts`, cel shim, `tests/pipeline.test.ts`):
  `mixMovieAudio` renders spans at natural duration, positions tracks via
  `combineWavTracks` (`adelay` + `apad`/`atrim`) on dialogue/ambience/music/SFX
  buses, and deletes span temps per finished `master_*.wav` (avoids `O(N^2)`
  disk growth). `renderSpanWav` loops short cues via `buildLoopedConformFilter`
  (`O(1)` `qsin` crossfade tile; `aloop` fallback). `runFfmpeg` spills
  `-filter_complex` >32 KiB to temp script files (prevents Linux `E2BIG`).
- **`hearth_crackle` fix** (`scripts/audio_synth.py`, `09c3446`): background
  crackling came from procedural `hearth_crackle` (fallback for names with
  `fire`, `hearth`, `crackle`), not TTS or room-tone beds. Replaced ~35/s
  single-sample impulses with ~3/s smoothed pops (regression test in
  `tests/pipeline.test.ts`). Delete cached
  `projects/<project>/assets/audio/synth/hearth_crackle.wav` to regenerate.
- **Kinematics** (`scripts/{kinematics,audit,audit_project}.ts`):
  `computeStepSpanPx` and signed `worldX` in `computeStridePhase` drive toe-off
  flex and heel-strike cushion; `auditSceneWalkCycles` flags moonwalking, rigid
  sliding (`isGroundedNonWalk`), `walkPhase` snaps, and walk-in-place before
  visual QA.

## QA Gates & Auditing

- **`scene-audit` skill** (`.agents/skills/scene-audit/SKILL.md`): 3 exhaustive
  gates needing explicit `PASS`/`FAIL` per target/item (no `N/A` skips or
  sampling):
  - **Gate 1 (Assets)**: visual/stride checks on every `*_sheet.png` +
    `auditPoseConnectivity` (`scripts/render_asset.ts`, flood-fill + `1px`
    erosion) requiring single-component silhouettes (no detached limbs or
    `<3px` pinched joints).
  - **Gate 2 (Scenes)**: `qa_sheet.png` + `qa_proxy.mp4` visual/audio audit on
    every new/edited scene (incl. stationary dialogue): moonwalking, sliding,
    facing-vs-travel, `>12s` static holds (DCC caps shots `<= 8s`), HUD/sign
    clearance, occlusion, cut-masked transfers, lip-sync, audio quality, and
    downscaled HUD legibility.
  - **Gate 3 (Publish)**: stitched 4K `output/movie.mkv` and standalone 1080p
    part/chapter exports.
- **Delegation**: invoke each gate's read-only `research` subagent on `flash`
  once with only rendered outputs (`*_sheet.png`, `qa_sheet.png`,
  `qa_proxy.mp4`) and `script.json`/`soundtrack.json`; reuse via `send_message`
  with only updated paths on re-audits (complements `self-review-commit`,
  which audits git diffs via `self`).
- **Pre-review audit** (`scripts/audit_project.ts`,
  `tests/audit-project.test.ts`): validates `script.json` against `voices.json`,
  `soundtrack.json`, beat IDs, `dissolve` overlaps, and `audio_synth.py` specs;
  probes `scene.mkv`/`output/movie.mkv` streams, subtitles, durations, and stem
  paths; runs FFmpeg `volumedetect` to flag silent tracks, clipping, resolution
  mismatches, stale `movie.mkv`, and `>6 dB` loudness jumps.

## Dungeon Crawler Carl (DCC) Series

- **Scope & blueprints**: per-floor 4K `graphic-novel-animation` movies
  (60-120 min) under `projects/dcc-floor-*`, sorted by
  `(starting_floor, version)` (unsuffixed = v1; `-v2` sorts after v1):
  `dcc-floor-1` (ex `dungeon-crawler-carl`), `dcc-floor-2`-`dcc-floor-5`,
  `dcc-floor-6-7`, `dcc-floor-8`, `dcc-floor-9` (through *This Inevitable
  Ruin*), and Book 8's `dcc-floor-10-11` (short companion floors stay combined;
  potentially `dcc-floor-4-5`). v1 Floors 1-2 (and early 3) had canon errors;
  v2 remakes and later floors are EPUB-grounded. Uses incremental `parts.json`
  manifests and `proposal/{overview,part-XX}.md` blueprints (show-don't-tell,
  selective Carl V.O., comedic System AI/HUD panels, floor boundaries,
  continuity, paraphrased R-rated dialogue to avoid recitation blocks).
- **Daily `dcc-movie-generator` sidecar**: advances the active floor one part
  per run via `parts.json` (auto-advancing floors on completion); runs the
  720p-first Gate 1/2, `audit_project.ts`, `bun test`, and `self-review-commit`
  cycle; promotes new scenes to 4K, stitches cumulative 4K `output/movie.mkv`
  and standalone 1080p part MKV, runs Gate 3, pushes to `main`, and notifies
  Slack.
- **Tests**: `tests/dcc-floor-1.test.ts` (`renderPreview()` smoke tests; 32+
  scene suites need extended timeouts), `tests/dcc-proposals.test.ts`
  (Floors 2-9 continuity/formatting), and `test_dcc_movie_generator.py`.
- **Assets & canon**:
  - `dcc-floor-1` starts with `carl.ts`, `princess-donut.ts`,
    `seattle-collapse.ts`, `title-card-stage.ts`, `01-the-collapse`, and
    `02-title-card`; `dungeon-corridor.ts` uses fixed flagstones, so use
    grounded horizontal translation (not in-place walk cycles).
  - Omit artificial neon blue rim stripes on Carl/Donut; depict all Seattle
    collapse buildings destroyed. Carl wears a worn dark leather jacket
    bare-chested, heart boxers, and toggleable `pink_crocs`/`left_croc_only`/
    `barefoot`; Donut uses plush tortoiseshell Persian fur, `variant: 'sapient'`
    visemes, Enchanted Tiara continuity, and `shoulder_perch` on Carl's outer
    left shoulder (clear of his face).
  - `dcc-floor-2` carry-overs: barefoot desperado Carl (`sylph_buffed`),
    `armored_skirt` Donut, Bugaboo Mordecai, juvenile Mongo (`mongoStepSpanPx`).
  - Use valid mood literals (`'smirk'`, not `'smug'`; `'grim'` to seal Carl's
    mouth on V.O. beats) and unique `idPrefix`-scoped SVG IDs in
    `renderGraphicAtmosphere` helpers.

## Ledger Sketch & Mural Projects

- **Skill & model config**: `ledger-sketch-animation`
  (`.agents/skills/ledger-sketch-animation/`) uses hand-drawn line/ink/color
  reveals varying order, pattern, and timing without repeating consecutively,
  plus continuous intro audio fading hook music under the signature tune.
  `DEFAULT_IMAGE_MODEL` (e.g., `nano-banana-3`) centralizes tracking for
  `model-updater`.
- **Mural layout (`mural.ts`)**: seeded bounded organic walk in a 16:9 target
  box (`areaFactor: 1.5`, `stepMin`/`stepMax`: `0.72`-`1.05`,
  `neighborOverlap: 0.06`, `maxOverlapNeighbor: 0.14`, `maxOverlapOther: 0.08`):
  `<=7` panels cluster right of a left-side title; `>7` panels surround a
  centered title. Connecting arrows/threads, per-illustration captions (metadata
  kept in `mural.json` for QA), and `'Theory:'` prefixes (`cleanTitle()`) were
  removed.
- **Git tracking**: commit text-only theory artifacts (script, prompts, layout,
  scenes); generated media stays gitignored.

## Architecture Evaluations

- **Qwen-SVG rejected**: no weights/SDK; browser-only CSS `@keyframes` (~4-5s
  clips losing reusable rigs, procedural kinematics, lip sync, and headless 4K
  rendering); CodeAudio MDCT is inferior to Gemini TTS + Lyria + stem-mix.
  `harry-potter-test` prototypes (morphing, stepped swaps, `<defs>`/`<use>`,
  semantic groups) cut payload 57.7% and elements 45.7%, but stepped/morphed
  motion looked jumpy; all prototype edits were reverted.
- **Procedural Three.js primitive characters rejected**: `SphereGeometry`,
  `CylinderGeometry`, and `CapsuleGeometry` looked toy-like; prefer
  `canvas-webgl-2d` for character-driven narrative scenes.
