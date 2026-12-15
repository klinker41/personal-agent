---
topic: animation-generator
category: project
tags: [project, animation-generator]
updated_at: 2026-12-15T07:02:39.357049+00:00
compacted_at: 2026-12-14T07:32:59.851565+00:00
compacted_bullets: 42
compacted_chars: 16671
confidence: 0.95
---

# Project: Animation-Generator

## Architecture & Repo Layout

- Repo on `unraid-nas` (`/mnt/user/ai/animation-generator`), bind-mounted via
  `stacks/unraid-nas/ai/compose.yaml` to `/workspace/animation-generator`.
- Multi-style layout: style-agnostic pipeline (rendering, audio, subtitles,
  stitching, kinematics, auditing) at repo root; art-style primitives/rules in
  `.agents/skills/`. Register new styles in
  `.agents/skills/scene-audit/SKILL.md`, `AGENTS.md`, and `README.md`.
- Assets are programmatic TypeScript SVG modules rasterized via
  `@resvg/resvg-js` (no image models). Static TTFs in `resources/fonts/`
  (`Cinzel{,-Bold}.ttf` 400/700; `Outfit{,-SemiBold,-Bold,-ExtraBold}.ttf`
  400/600/700/800) replace variable fonts for popups, HUDs,
  `title-card-stage.ts`, and Canvas 2D.
- Project layout (`projects/<slug>/`): `project.json`, `chapters/` or
  `parts.json` + `parts/<NN>-<slug>.md`, `voices.json`, `soundtrack.json`
  (ambience + Lyria cues), `assets/{characters,props,sets}/*.ts`,
  `scenes/<slug>/` (`script.json`, `scene.ts`, `timeline.json`,
  `audio/sound_manifest.json`, `qa_sheet.png`, `qa_proxy.mp4`, `scene.mkv`),
  and gitignored `output/movie.mkv` masters (stem-mixed audio, embedded
  `.srt`).
- **Source EPUBs**: `scripts/extract_epub.py` splits EPUBs into gitignored
  `projects/<slug>/source/` (`*.epub`, `source/`, `projects/**/source/`).
  Skipped for HP; DCC Books 1–8 (NAS `Books/Matt Dinniman` -> `source/epubs/`)
  ground v2+ blueprints, script regeneration, and part audits.
- **Movie symlinking (`scripts/link_movies.ts`, `tests/link-movies.test.ts`)**:
  manages top-level `movies/` (`.gitkeep`, Jellyfin import) with sanitized
  titles (`:` -> ` - `, e.g., `Dungeon Crawler Carl - Floor 1.mkv`).
  In-progress projects link `output/{parts,chapters}/` MKVs to
  `movies/<Title>/{Part,Chapter} <NN> - <Title>.mkv` (highest resolution:
  `4k` > `1440p` > `1080p` > `720p`, pruning stale links); completed projects
  (all parts/chapters `completed` with non-empty `scenes` and
  `output/movie.mkv`) link `../projects/<slug>/output/movie.mkv` to
  `movies/<Title>.mkv` and clean part links and empty `movies/<Title>/` dirs
  without overwriting non-symlinks, foreign links, or real `.mkv` files.
- Headless sidecars skip `update_steps`/`update_focus`.

## Active Projects

- `philosophers-stone`: complete (17/17 chapters, 103 scenes).
- `chamber-of-secrets`: 13/18 UK chapters complete (through Ch. 13 *The Very
  Secret Diary*); advances 7-book HP lineup via committed `chapters.json` and
  `auditBackgroundContinuity` in `tests/<movie-slug>.test.ts`.
- DCC v1: `dcc-floor-1` complete (11/11 parts, 60 scenes; Book 1 Ch. 1–27);
  `dcc-floor-2` complete (11/11 parts; Book 1 Ch. 28–47 + Epilogue);
  `dcc-floor-3` 4/13 parts complete (22 scenes, through Part 04 *The Medium
  Skyfowl Murders*, Book 2 Ch. 7–8; incl. Part 03 *Grimaldi's Traveling
  Circus*, Ch. 5–6).
- DCC v2: `dcc-floor-1-v2` complete (12/12 parts, through Book 1 Ch. 26–27 /
  scene 66); `dcc-floor-2-v2` 3/11 parts complete (Part 01 *After Hours with
  Odette*, Part 02 *Floor Two & Boss Loot*, Part 03 *Rev-Up Moonshine &
  Laminaks*).
- `neutron-star-demo`: 4K `kurzgesagt-animation` reference ("Inside a Neutron
  Star") defining `kurzgesagt-bird.ts` (`scientist`, `astronaut`, `citizen`)
  and `cosmic-stage.ts`.
- `harry-potter-test`: test project.

## Rendering, Stitching & Verification

- **720p-first workflow**: iterate, run Gate 2 QA, `bun test`, and
  `self-review-commit` at `720p` (`1280x720`, matching
  `DEFAULT_STAGE_WIDTH`/`DEFAULT_STAGE_HEIGHT`), deferring `4K` (`3840x2160`
  HEVC) until gates and review pass. Cuts pixels 9x, keeps `SvgWorkerPool`
  active (`width > 640`), outputs identical `640x360` `qa_sheet.png` and
  `640x360 @ 12fps` `qa_proxy.mp4`, and speeds renders (~9.07s vs.
  ~10.67–18.47s/video-sec).
- **Skipping & render lock**: `scripts/render_scene.ts --skip-existing` checks
  dimensions via `probeMedia()`, auto re-rendering `720p` drafts on
  `--resolution 4k`. A shared container render lock serializes 4K batches,
  4K/1080p stitching, Gate 3 audits, `tests/pipeline.test.ts`, and
  `tests/<project>.test.ts`.
- **Stitching (`scripts/stitch_movie.ts`)**: builds 4K HEVC `output/movie.mkv`
  (`--scenes <glob>`, `--chapter <N|all>`, `--part <N|all>`, `--skip-existing`;
  `filterSceneFoldersByGlob`, `resolveManifestSubsetTargets`,
  `stitchSingleTarget`; recognizes `scene.canvas.ts`). Reuses
  `.stitch-cache/movie` to stream-copy video on 4K audio re-mixes;
  `--chapter`/`--part` default to `1080p` HEVC at
  `output/{chapters,parts}/<NN>-<slug>-1080p.mkv` with temp cache cleaned in
  `finally` and 4 decode threads for `norm_*`.
- **Rebuild & publish checks**: after rigging/primitive edits, refresh
  turnaround sheets, re-render all scenes, re-stitch `output/movie.mkv`, then
  run `audit_project.ts --check-movie --resolution 4k`, spot-check
  `qa_sheet.png`, run `link_movies.ts`, and run `bun test`.

## Art Styles, Engines & Scene APIs

- **`cel-animation`** (`.agents/skills/cel-animation/`, HP): bold ink outlines,
  flat fills, stepped cel shadows, two-pass `<rect>` capsule limbs, model
  sheets (`front`/`three_quarter`/`side`, 5 visemes, blinks). Concentric
  two-pass rigging (`renderTaperedCapsulePath`, `renderCelArm`, `renderCelLeg`,
  `renderCelNeck`, `renderCharacterModelSheet`) in `scripts/rigging.ts`
  (re-exported in `scripts/common.ts`) with shims in
  `.agents/skills/cel-animation/scripts/{render_asset,render_scene,common}.ts`.
- **`graphic-novel-animation`** (`.agents/skills/graphic-novel-animation/`):
  full-color, scene-driven adult comic style (not noir-only) with sculpted
  cubic-Bézier anatomy (`primitives.ts`), 2-point perspective, ink hatching,
  scene color scripts, `buildBarefootPath` merged into `renderGraphicLeg` (no
  barefoot ankle seams), `frontBarefootBounds`, and enlarged
  `renderSystemHudPanel` (explicit `height` required). Staging: 60–110s scenes
  (~120–220 words, 6–12+ beats incl. reaction/breathing), 5–10s multi-shot cuts
  (no static wide >10s), dense FG/MG/BG sets, `angle: 'side'` rigs for
  horizontal walks, and signed `worldX` stride.
- **`kurzgesagt-animation`** (`.agents/skills/kurzgesagt-animation/SKILL.md`):
  lineless flat-vector SVG; `primitives.ts` exports `KURZ_PALETTES`,
  `KURZ_BIRD_COLORWAYS`, and `renderKurz{Defs,Bird,Sphere,Cloud,Starfield,`
  `Callout,ScaleBar,RingChart,Banner,Human,ModelSheet}`.
- **`canvas-webgl-2d`** (`.agents/skills/canvas-webgl-2d/SKILL.md`): Canvas 2D
  painting (`scripts/canvas2d_{painter,svg_bridge}.ts`) + WebGL2 multi-plane
  2.5D compositor (`scripts/canvas2d_{compositor,types}.ts`), rendered via
  headless Chromium + SwiftShader (`scripts/{webgl_browser,`
  `render_canvas_scene}.ts`), previewed with `scripts/preview_canvas.ts`.
  Supports `screenSpace` HUD planes, bounded 2.5D camera helpers
  (`stagePointToScreen`, `buildBoundedCamera25D`), bundled fonts, `--qa-only`
  contact sheets, `--concurrency 1..4`, and multi-scene `--ref-qa`. Defaults
  final renders to `1080p` (`DEFAULT_CANVAS_RESOLUTION = '1080p'` in
  `scripts/common.ts`, overridable via `--resolution`/`--res`); SVG skills
  default to `4k` (`DEFAULT_RESOLUTION = '4k'`).
- **Humanoid arm/hand primitives** (`tests/graphic-novel.test.ts`):
  graphic-novel (`renderGraphicArm`, `renderSculptedForearmPath`,
  `buildGraphicHand`) and cel (`renderCelArm`, `renderCelForearmPath`,
  `buildCelHand`) share flush wrist terminations with bare-forearm taper
  (`bareForearm` on cel), open-top Pass 1 ink contours + tucked stroke-free
  Pass 2 fills, wrist-coupled hand sizing (`wWrist`, `palmScale`), front-view
  right-arm thumb mirroring (`thumbDir`), bare-wrist shadow continuity
  (graphic-novel), and sculpted Bézier silhouettes for all 5 `HandPose` states
  (`relaxed`, `fist`, `point`, `open_palm`, `cup`).
- **Scene, set & math APIs** (enforced by `audit_project.ts` + unit tests):
  `FrameInput` (`activeSpeaker`, `beatId`, `viseme`); `FrameOutput.actors`
  locomotion telemetry (`worldX`, `facing`, `walkPhase`, `walkAmount`,
  `stepSpanPx`) and cutaway metadata; anchor `scene.ts` cutoffs/cutaways to
  `beatStart`/`beatEnd` (not hardcoded timestamps) to survive TTS re-synthesis;
  `parabolicArc(...)` requires 6 args and returns `{ x, y, tangentDeg }`
  (fewer args yield `NaN`—assert mid-flight timestamps in scene tests);
  `visibleWorldIndexRange` returns `{ firstIndex, lastIndex }`; `GraphicShaft`
  takes `xTop`, `widthTop`, `xBot`, `widthBot`.

## Audio, Voices & Kinematics

- **Voices & TTS**: reuse `voice_id` entries in `voices.json` across
  parts/sequels (`dcc-floor-1`/`2` share Carl `voice_8urr55rgh9zf` and Princess
  Donut `voice_zs11a9t2v6o6`; `chamber-of-secrets` created new IDs from
  `philosophers-stone` to age up children). Keep `script.json` `line.style`
  (`tts_synth.py`, `audio_synth.py`, `subtitles.ts`) to 0–5 word vocal-delivery
  cues (no visual blocking, trait overrides, or prepended `default_style`) for
  `gemini-3.8-flash-tts` accent/timbre stability; add accent anchors
  (`"British, ..."`) on emotional/quiet/urgent beats for non-US voices; use
  low-register cues instead of `shouting`/`yell`/`roaring`/`startled` on deep
  voices; leave `line.text` untouched where tests assert canonical text.
- **Audio mixing** (`scripts/audio_mix.ts`, cel shim, `tests/pipeline.test.ts`):
  `mixMovieAudio` renders spans at natural duration, positions tracks in-memory
  via `combineWavTracks` (`PositionedWavTrack`: FFmpeg `adelay` +
  `apad`/`atrim`) across dialogue, ambience, music, and SFX buses, and deletes
  per-span temps after each `master_{dialogue,ambience,music,sfx}.wav` finishes
  (prevents `O(N^2)` disk growth). `renderSpanWav` loops short ambience/music
  via `buildLoopedConformFilter` (`O(1)` `qsin` equal-power crossfade tile;
  `aloop` fallback). `runFfmpeg` (`scripts/common.ts`) spills `-filter_complex`
  >32 KiB into temp `-filter_complex_script` files (cleaned post-run) to
  prevent Linux `E2BIG` on high-cue mixes.
- **Walk-cycle kinematics** (`scripts/{kinematics,audit,audit_project}.ts`):
  `computeStepSpanPx` and signed `worldX` in `computeStridePhase` drive toe-off
  knee flex and heel-strike cushioning; `auditSceneWalkCycles` flags
  moonwalking, rigid sliding (`isGroundedNonWalk`), `walkPhase` snaps, and
  walk-in-place before visual QA.

## QA Gates & Auditing

- **Shared `scene-audit` skill** (`.agents/skills/scene-audit/SKILL.md`): 3
  exhaustive gates requiring explicit `PASS`/`FAIL` per target and checklist
  item (no `N/A` skips or subset sampling):
  - **Gate 1 (Assets)**: visual/stride checks on every `*_sheet.png` +
    `auditPoseConnectivity` (`scripts/render_asset.ts`, flood-fill + `1px`
    erosion) enforcing single-component silhouettes (rejects detached limbs,
    floating hands/heads, `<3px` pinched joints).
  - **Gate 2 (Scenes)**: `qa_sheet.png` + `qa_proxy.mp4` visual/audio audit on
    every new/edited scene (incl. stationary dialogue): moonwalking, backward
    sliding, stiff-leg skating, facing-vs-travel consistency, `>12s` static
    holds (DCC enforces shots `<= 8s`, HUD/sign clearance, occlusion,
    cut-masked transfers), lip-sync, audio quality, downscaled HUD legibility.
  - **Gate 3 (Publish)**: stitched 4K `output/movie.mkv` and standalone 1080p
    part/chapter exports.
- **Visual/audio QA delegation**: across `scene-audit`, `cel-animation`, and
  `graphic-novel-animation`, invoke each gate's read-only `research` subagent
  on `flash` once—passing only rendered outputs (`*_sheet.png`, `qa_sheet.png`,
  `qa_proxy.mp4`) and `script.json`/`soundtrack.json`—and reuse via
  `send_message` with only updated paths in fix-and-re-audit loops
  (complementary to `self-review-commit`, which audits git diffs via `self`).
- **Pre-review audit (`scripts/audit_project.ts`,
  `tests/audit-project.test.ts`)**: validates `script.json` against
  `voices.json`, `soundtrack.json`, beat IDs, `dissolve` overlaps, and
  `audio_synth.py`-compatible specs (`music: false`, inline music `prompt`,
  stinger SFX `{ type: "stinger", prompt }`, `ambience: "synth:<name>"`,
  library paths, object ambience forms). Probes `scene.mkv`/`output/movie.mkv`
  streams, subtitles, durations, and on-disk
  `qa_sheet.png`/`qa_proxy.mp4`/`sound_manifest.json` stem paths; uses FFmpeg
  `volumedetect` (`parseVolumedetect`, `measureAudioVolume`) to flag silent
  tracks, clipping, resolution mismatches, stale `movie.mkv`, and `>6 dB`
  loudness jumps.

## Dungeon Crawler Carl (DCC) Series

- **Scope, discovery & blueprints**: per-floor 4K `graphic-novel-animation`
  movies (60–120 min) under `projects/dcc-floor-*`, sorted numerically by
  `(starting_floor, version)` (unsuffixed = v1; `-v2` sorts right after v1):
  `dcc-floor-1` (ex `dungeon-crawler-carl`), `dcc-floor-2`–`dcc-floor-5`,
  `dcc-floor-6-7`, `dcc-floor-8`, `dcc-floor-9` (through *This Inevitable
  Ruin*), and Book 8's `dcc-floor-10-11` (short companion floors stay combined;
  potentially `dcc-floor-4-5`). v1 blueprints for Floors 1–2 (and initial Floor
  3 parts) had model-memory canon/chronology errors; versioned remakes
  (`dcc-floor-1-v2`, `dcc-floor-2-v2`, alongside untouched v1) and later floors
  use extracted Book 1–8 EPUBs. Uses incremental `parts.json` manifests
  (conserving quota vs. 1-chapter-per-part HP) and
  `proposal/{overview,part-XX}.md` blueprints (show-don't-tell visuals,
  selective Carl V.O., comedic System AI/HUD panels, floor canon boundaries,
  biome/gear/voice/soundtrack continuity, and paraphrased R-rated dialogue to
  avoid copyright recitation blocks).
- **Daily `dcc-movie-generator` sidecar**: advances the active floor one part
  per run via `parts.json` (auto-advancing floors on completion); configures
  `voices.json`/`soundtrack.json`; runs the 720p Gate 1/2, `audit_project.ts`,
  `bun test`, and `self-review-commit` (LGTM) flow before promoting new scenes
  to 4K, stitching cumulative 4K `output/movie.mkv` and standalone 1080p part
  MKV, running Gate 3, pushing to `main`, and notifying Slack.
- **Tests**: `tests/dcc-floor-1.test.ts` (ex `dungeon-crawler-carl.test.ts`;
  includes `renderPreview()` smoke tests; 32+ scene suites need extended
  timeouts), `tests/dcc-proposals.test.ts` (Floors 2–9
  structure/continuity/formatting), and `test_dcc_movie_generator.py`.
- **Assets, canon & scene conventions**:
  - `dcc-floor-1` opens with `carl.ts`, `princess-donut.ts`,
    `seattle-collapse.ts`, `title-card-stage.ts`, and scenes `01-the-collapse`,
    `02-title-card`; `dungeon-corridor.ts` uses fixed flagstone perspective, so
    corridor locomotion must use grounded horizontal floor translation (not
    in-place walk cycles) to avoid treadmilling.
  - Omit artificial neon blue rim stripes on Carl and Princess Donut; depict
    all Seattle collapse buildings destroyed (none standing). Carl wears a worn
    dark leather jacket bare-chested, heart boxers, and toggleable
    `pink_crocs` / `left_croc_only` / `barefoot` footwear; `princess-donut.ts`
    uses plush tortoiseshell Persian fur, `variant: 'sapient'` talking visemes,
    Enchanted Tiara continuity, and `shoulder_perch` on Carl's outer left
    leather shoulder (clear of his face).
  - `dcc-floor-2` carry-overs: barefoot desperado Carl (`sylph_buffed`),
    `armored_skirt` Princess Donut, Bugaboo Mordecai, and juvenile Mongo
    (`mongoStepSpanPx`).
  - Use valid mood literals (`'smirk'`, not `'smug'`; `'grim'` to seal Carl's
    mouth on V.O. beats) and unique `idPrefix`-scoped SVG IDs
    (`${idPrefix}_vignette`, `${idPrefix}_hatch_light`) in
    `renderGraphicAtmosphere` helpers.

## Architecture Evaluations

- **Qwen-SVG rejected & prototypes reverted**: ships no weights or rendering
  SDK, relies on browser-only CSS `@keyframes` (~4–5s single-shot clips, losing
  reusable rigs, procedural kinematics, audio-driven lip sync, and headless
  `@resvg/resvg-js` 4K rendering), and its CodeAudio quantized MDCT format is
  inferior to Gemini TTS + Lyria + stem-mix. Follow-up prototypes on
  `harry-potter-test` (same-topology Bézier morphing, stepped cel pose swaps,
  `<defs>`/`<use>` instancing, semantic SVG group tagging) cut SVG payload size
  by up to 57.7% and element count by 45.7% via `<defs>`/`<use>`, but
  stepped/morphed motion looked jumpy vs. smooth procedural animation, so all
  prototype changes were reverted.
- **Procedural Three.js primitive characters rejected**: characters built from
  `SphereGeometry`, `CylinderGeometry`, and `CapsuleGeometry` looked toy-like;
  stylized 2D Canvas + WebGL2 2.5D compositing (`canvas-webgl-2d`) is preferred
  for character-driven narrative scenes.

- Completed Chapter 14 (Cornelius Fudge) with 7 scenes added.

- Completed Part 06 (Rage Elemental & Ceiling Rescue, Book 1 Ch. 38-39) with 6
scenes added.
