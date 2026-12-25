---
topic: animation-generator
category: project
tags: [project, animation-generator]
updated_at: 2026-12-25T07:31:44.121882+00:00
compacted_at: 2026-12-25T07:31:44.121882+00:00
compacted_bullets: 51
compacted_chars: 20386
confidence: 0.95
---

# Project: Animation-Generator

## Architecture & Repo Layout

- **Repo & mount**: `unraid-nas` (`/mnt/user/ai/animation-generator`) bound via
  `stacks/unraid-nas/ai/compose.yaml` to `/workspace/animation-generator`.
  Headless sidecars skip `update_steps`/`update_focus`.
- **Multi-style layout**: style-agnostic pipeline at root; styles under
  `.agents/skills/<style>/`. Register new styles in `scene-audit/SKILL.md`,
  `AGENTS.md`, and `README.md`.
- **Scale**: ~1,037 tracked TS files (~470k LOC): ~422k across 17 isolated
  `projects/` sub-projects and ~47k shared tooling (no unified call graph).
- **Assets & fonts**: TypeScript SVGs rasterized via `@resvg/resvg-js` (no image
  models except `ledger-sketch-animation` concept art). Static TTFs in
  `resources/fonts/` (`Cinzel{,-Bold}.ttf` 400/700;
  `Outfit{,-SemiBold,-Bold,-ExtraBold}.ttf` 400/600/700/800) serve popups,
  HUDs, `title-card-stage.ts`, and Canvas 2D.
- **Project layout (`projects/<slug>/`)**: `project.json`, `chapters/` or
  `parts.json` + `parts/<NN>-<slug>.md`, `voices.json`, `soundtrack.json`
  (ambience + Lyria cues), `assets/{characters,props,sets}/*.ts`,
  `scenes/<slug>/` (`script.json`, `scene.ts`, `timeline.json`,
  `audio/sound_manifest.json`, `qa_sheet.png`, `qa_proxy.mp4`, `scene.mkv`), and
  gitignored `output/movie.mkv` (stem-mixed audio, embedded `.srt`).
- **Source EPUBs**: `scripts/extract_epub.py` splits EPUBs into gitignored
  `projects/<slug>/source/` (`*.epub`, `source/`, `projects/**/source/`).
  Skipped for HP; DCC Books 1-8 (NAS `Books/Matt Dinniman` -> `source/epubs/`)
  ground v2+ blueprints, script regen, and part audits.
- **Movie symlinks (`scripts/link_movies.ts`, `tests/link-movies.test.ts`)**:
  populates `movies/` (`.gitkeep`, Jellyfin import) with sanitized titles
  (`:` -> ` - `). In-progress projects link `output/{parts,chapters}/` MKVs to
  `movies/<Title>/{Part,Chapter} <NN> - <Title>.mkv` (highest res:
  `4k`>`1440p`>`1080p`>`720p`, pruning stale links). Completed projects link
  `../projects/<slug>/output/movie.mkv` to `movies/<Title>.mkv` and remove part
  links/empty dirs without overwriting non-symlinks, foreign links, or real
  `.mkv` files.

## Active Projects

- **Harry Potter (`cel-animation`)**: `philosophers-stone` complete (17/17, 103
  scenes); `chamber-of-secrets` complete (18/18 UK chapters; committed
  `chapters.json` + `auditBackgroundContinuity` in
`tests/<movie-slug>.test.ts`);
  `prisoner-of-azkaban` (22 UK chapters) bootstrapped with Ch. 1 *Owl Post*
  complete (7 scenes); `harry-potter-test` (test project).
- **DCC v1 (`graphic-novel-animation`)**: `dcc-floor-1` complete (11/11 parts,
  60 scenes, Book 1 Ch. 1-27); `dcc-floor-2` complete (11/11 parts, Book 1 Ch.
  28-47 + Epilogue); `dcc-floor-3` 4/13 parts (22 scenes, through Part 04 *The
  Medium Skyfowl Murders*, Book 2 Ch. 7-8).
- **DCC v2 (`graphic-novel-animation`)**: `dcc-floor-1-v2` complete (12/12
  parts, Book 1 Ch. 26-27 / scene 66); `dcc-floor-2-v2` 7/11 parts (through Part
  07 *The MOAB & Stairwell Pit*, Book 1 Ch. 40).
- **Reference & prototypes**: `neutron-star-demo` (4K `kurzgesagt-animation`
  "Inside a Neutron Star", defines `kurzgesagt-bird.ts` with `scientist`/
  `astronaut`/`citizen` and `cosmic-stage.ts`); `dcc-opening-3d`, `low-water`,
  and `dcc-opening-cinema` (see sections below).

## Rendering, Stitching & Media Tooling

- **720p-first workflow**: iterate, run Gate 2 QA, `bun test`, and
  `self-review-commit` at `720p` (`1280x720`, `DEFAULT_STAGE_WIDTH/HEIGHT`);
  defer `4K` (`3840x2160` HEVC) until gates/review pass. Cuts pixels 9x, keeps
  `SvgWorkerPool` active (`width > 640`), emits identical `640x360`
  `qa_sheet.png` and `640x360 @ 12fps` `qa_proxy.mp4`, and renders faster
  (~9.07s vs ~10.67-18.47s/video-sec).
- **Skip & lock**: `scripts/render_scene.ts --skip-existing` probes dims via
  `probeMedia()`, auto re-rendering `720p` drafts on `--resolution 4k`. Shared
  container lock serializes 4K batches, 4K/1080p stitching, Gate 3 audits,
  `tests/pipeline.test.ts`, and `tests/<project>.test.ts`.
- **Stitching (`scripts/stitch_movie.ts`)**: builds 4K HEVC `output/movie.mkv`
  (`--scenes <glob>`, `--chapter <N|all>`, `--part <N|all>`, `--skip-existing`;
  recognizes `scene.canvas.ts`); reuses `.stitch-cache/movie` to stream-copy
  video on 4K audio re-mixes. `--chapter`/`--part` default to `1080p` HEVC
  `output/{chapters,parts}/<NN>-<slug>-1080p.mkv` (temp cache cleaned in
  `finally`, 4 decode threads for `norm_*`).
- **Thumbnails (`scripts/generate_thumbnail.ts`, `tests/thumbnail.test.ts`)**:
  reuses `concept_art.ts` for 16:9 thumbnails and `thumbnail.manifest.json`
  variants (`mainStyle` inheritance) across `cel-animation`,
  `graphic-novel-animation`, `kurzgesagt-animation`, and `canvas-webgl-2d`;
  redirects ledger projects to `concept_art.ts` and rejects path-traversal keys.
  `stitch_movie.ts` attaches one cover beside subtitles: full `movie.mkv` uses
  main `thumbnail.{png,jpg}` or `concept/thumbnail.png`; `--part`/`--chapter`
  prefer `thumbnails/{part,chapter}-NN.{png,jpg}` (fallback main); ad-hoc
  `--scenes` stay unattached.
- **Chapters (`tests/chapters.test.ts`)**: `stitch_movie.ts` embeds titled
  Matroska chapters on full `output/movie.mkv` only (`!isSubset &&
  isMkvOutput`). `loadProjectChapterEntries()` reads `parts.json` then
  `chapters.json`, formatting `'Part N: <Title>'` / `'Chapter N: <Title>'`
  (bare if untitled). `resolveMovieChapters()` clamps dissolve bounds;
  FFMETADATA1 muxes across all 3 FFmpeg paths (stream-copy, `filter_complex`,
  fallback concat) with post-stitch count check and `--skip-existing` re-stitch
  on mismatch.
- **Probing & publish**: `scripts/common.ts` adds `hasThumbnail` (ignoring
  `'(attached pic)'` for video codec/dims), `MediaChapter`,
  `MediaProbe.chapters`, and `parseProbeChapters()`. After rigging/primitive
  edits: refresh turnarounds, re-render scenes, re-stitch `output/movie.mkv`,
  run `audit_project.ts --check-movie --resolution 4k`, spot-check
  `qa_sheet.png`, run `link_movies.ts`, and pass `bun test`.

## Art Styles, Engines & Scene APIs

- **`cel-animation`** (HP): bold ink, flat fills, stepped shadows, two-pass
  `<rect>` capsule limbs, model sheets (`front`/`three_quarter`/`side`, 5
  visemes, blinks). `scripts/rigging.ts` (re-exported in `scripts/common.ts`,
  skill shims): `renderTaperedCapsulePath`, `renderCelArm`, `renderCelLeg`,
  `renderCelNeck`, `renderCharacterModelSheet`.
- **`graphic-novel-animation`**: full-color adult comic (not noir-only);
  cubic-Bezier anatomy (`primitives.ts`), 2-pt perspective, ink hatching, color
  scripts, `buildBarefootPath` in `renderGraphicLeg`, `frontBarefootBounds`,
  enlarged `renderSystemHudPanel` (explicit `height` required). Staging:
  60-110s scenes (~120-220 words, 6-12+ beats), 5-10s cuts (no static wide
  >10s), dense FG/MG/BG sets, `angle: 'side'` walks, signed `worldX` stride.
- **`kurzgesagt-animation`**: lineless flat-vector SVG; `primitives.ts` exports
  `KURZ_PALETTES`, `KURZ_BIRD_COLORWAYS`, and `renderKurz{Defs,Bird,Sphere,`
  `Cloud,Starfield,Callout,ScaleBar,RingChart,Banner,Human,ModelSheet}`.
- **`canvas-webgl-2d`**: Canvas 2D (`canvas2d_{painter,svg_bridge}.ts`) + WebGL2
  2.5D compositor (`canvas2d_{compositor,types}.ts`) via headless
  Chromium/SwiftShader (`scripts/{webgl_browser,render_canvas_scene}.ts`),
  previewed via `scripts/preview_canvas.ts`. Supports `screenSpace` HUD planes,
  `stagePointToScreen`/`buildBoundedCamera25D`, bundled fonts, `--qa-only`, and
  multi-scene `--ref-qa`. Defaults to `1080p` (`DEFAULT_CANVAS_RESOLUTION`); SVG
  skills default to `4k` (`DEFAULT_RESOLUTION`), overridable via
  `--resolution`/`--res`.
- **Canvas performance (`fd128b6`)**: always run `--concurrency 1` (default in
  `ledger-sketch-animation` and `canvas-webgl-2d` `SKILL.md`) to avoid CPU
  overheating; no parallel SwiftShader. Resume 1080p renders with
  `--skip-existing`. `AGY_CANVAS_MAX_CORES` drives `taskset` pinning in
  `render_canvas_scene.ts`. Optimizations: WebGL2 YUV420p worker streaming,
  `--disable-accelerated-2d-canvas` (`webgl_browser.ts`), `{ willReadFrequently:
  true }` (`runtime.ts`), `LedgerGLRenderer` pre-baked 512x288 stain texture
  (`paper_gl.ts`), and compositor fast paths. Gains: ledger-sketch ~5-6 ->
  ~22-23 fps @ 1080p (3.8-4.5x), ~12 -> ~50 fps @ 720p (4.1x), 3.2-4.0x less
  CPU; `showcase-01` @ 1080p 4.2 -> 7.4 fps (1.76x), 2.0x less CPU; parity MAE
  1.69-4.70/255.
- **Shared arm/hand primitives** (`tests/graphic-novel.test.ts`): graphic-novel
  (`renderGraphicArm`, `renderSculptedForearmPath`, `buildGraphicHand`) and cel
  (`renderCelArm`, `renderCelForearmPath`, `buildCelHand`) share flush tapered
  wrists (`bareForearm` on cel), open-top Pass 1 ink + tucked stroke-free Pass 2
  fills, wrist-coupled sizing (`wWrist`, `palmScale`), front right-arm thumb
  mirror (`thumbDir`), bare-wrist shadow continuity (graphic-novel), and 5
  `HandPose` Bezier silhouettes (`relaxed`, `fist`, `point`, `open_palm`,
  `cup`).
- **Scene/math APIs**: `FrameInput` (`activeSpeaker`, `beatId`, `viseme`);
  `FrameOutput.actors` telemetry (`worldX`, `facing`, `walkPhase`, `walkAmount`,
  `stepSpanPx`) and cutaway metadata; anchor cutoffs/cutaways to
  `beatStart`/`beatEnd`; `parabolicArc(...)` requires 6 args ->
  `{ x, y, tangentDeg }` (fewer yield `NaN`; assert mid-flight in tests);
  `visibleWorldIndexRange` -> `{ firstIndex, lastIndex }`; `GraphicShaft` takes
  `xTop`, `widthTop`, `xBot`, `widthBot`.

## Audio, Voices & Kinematics

- **Voices & TTS**: reuse `voice_id` in `voices.json` across parts/sequels
  (`dcc-floor-1`/`2` share Carl `voice_8urr55rgh9zf` and Donut
  `voice_zs11a9t2v6o6`; `chamber-of-secrets` aged children with new IDs). Keep
  `script.json` `line.style` (`tts_synth.py`, `audio_synth.py`, `subtitles.ts`)
  to 0-5 word vocal-delivery cues (no blocking, traits, or prepended
  `default_style`) for `gemini-3.8-flash-tts`; add accent anchors
  (`"British, ..."`) on emotional/quiet/urgent non-US beats; prefer low-register
  cues over `shouting`/`yell`/`roaring`/`startled` on deep voices; preserve
  canonical `line.text` where tests assert it.
- **Audio mixing** (`scripts/audio_mix.ts`, cel shim, `tests/pipeline.test.ts`):
  `mixMovieAudio` renders spans at natural duration, positions tracks via
  `combineWavTracks` (`adelay` + `apad`/`atrim`) on 4 buses
  (dialogue/ambience/music/SFX), and deletes span temps per finished
  `master_*.wav` (avoids `O(N^2)` disk growth). `renderSpanWav` loops short cues
  via `buildLoopedConformFilter` (`O(1)` `qsin` crossfade tile; `aloop`
  fallback). `runFfmpeg` spills `-filter_complex` >32 KiB to temp files (avoids
  Linux `E2BIG`).
- **`hearth_crackle` fix** (`scripts/audio_synth.py`, `09c3446`): fallback for
  `fire`/`hearth`/`crackle` names; ~35/s single-sample impulses replaced with
  ~3/s smoothed pops. Delete cached
  `projects/<project>/assets/audio/synth/hearth_crackle.wav` to regenerate.
- **Kinematics** (`scripts/{kinematics,audit,audit_project}.ts`):
  `computeStepSpanPx` and signed `worldX` in `computeStridePhase` drive toe-off
  flex and heel-strike cushion; `auditSceneWalkCycles` flags moonwalking, rigid
  sliding (`isGroundedNonWalk`), `walkPhase` snaps, and walk-in-place before
  visual QA.

## QA Gates & Auditing

- **`scene-audit`** (3 exhaustive gates; explicit `PASS`/`FAIL` per target, no
  `N/A` or sampling):
  - **Gate 1 (Assets)**: visual/stride checks on every `*_sheet.png` +
    `auditPoseConnectivity` (`scripts/render_asset.ts`, flood-fill + `1px`
    erosion) requiring single-component silhouettes (no detached limbs or `<3px`
    pinched joints).
  - **Gate 2 (Scenes)**: `qa_sheet.png` + `qa_proxy.mp4` visual/audio audit on
    every new/edited scene (incl. stationary dialogue): moonwalking, sliding,
    facing-vs-travel, `>12s` static holds (DCC caps shots `<= 8s`), HUD/sign
    clearance, occlusion, cut-masked transfers, lip-sync, audio quality, and
    downscaled HUD legibility.
  - **Gate 3 (Publish)**: stitched 4K `output/movie.mkv` and standalone 1080p
    part/chapter exports.
- **Delegation**: run each gate's read-only `research` subagent on `flash` once
  with only rendered outputs (`*_sheet.png`, `qa_sheet.png`, `qa_proxy.mp4`) and
  `script.json`/`soundtrack.json`; reuse via `send_message` with updated paths
  only (distinct from `self-review-commit`, which audits git diffs via `self`).
- **Pre-review audit** (`scripts/audit_project.ts`,
  `tests/audit-project.test.ts`): validates `script.json` against `voices.json`,
  `soundtrack.json`, beat IDs, `dissolve` overlaps, and `audio_synth.py` specs;
  probes `scene.mkv`/`output/movie.mkv` streams, subtitles, durations, stem
  paths, `chapterCount`, and thumbnail covers; FFmpeg `volumedetect` flags
  silence, clipping, res mismatches, stale `movie.mkv`, missing/empty
  thumbnails, missing/mismatched chapters, and `>6 dB` loudness jumps.

## Dungeon Crawler Carl Movies

- **Scope & ordering**: per-floor 4K `graphic-novel-animation` movies (60-120
  min) under `projects/dcc-floor-*/parts.json`, sorted numerically by
  `(starting_floor, version)` (unsuffixed = `v1`, `-v2` after): `dcc-floor-1`
  (ex `dungeon-crawler-carl`), `2`-`5`, `6-7`, `8`, `9` (through *This
  Inevitable Ruin*), and Book 8 `dcc-floor-10-11` (short companion floors;
  possibly `4-5`). v1 Floors 1-2 (and early 3) had canon errors; v2+ and later
  floors are EPUB-grounded via `proposal/{overview,part-XX}.md` (show-don't-
  tell, selective Carl V.O., comedic System AI/HUD, floor boundaries,
  continuity, paraphrased R-rated dialogue to avoid recitation blocks).
- **Daily `dcc-movie-generator` sidecar**: advances active floor one part/run
  via `parts.json` (auto-advancing on completion) through 720p-first Gate 1/2,
  `audit_project.ts`, `bun test`, and `self-review-commit`; promotes new scenes
  to 4K, stitches 4K movie + 1080p part MKV, runs Gate 3, pushes to `main`, and
  notifies Slack.
- **Tests**: `tests/dcc-floor-1.test.ts` (`renderPreview()` smoke; 32+ scene
  suites need extended timeouts), `tests/dcc-proposals.test.ts` (Floors 2-9
  continuity/formatting), and `test_dcc_movie_generator.py`.
- **Canon & assets**: `dcc-floor-1` opens with `carl.ts`, `princess-donut.ts`,
  `seattle-collapse.ts`, `title-card-stage.ts`, `01-the-collapse`,
  `02-title-card`; `dungeon-corridor.ts` has fixed flagstones (translate
  horizontally, no in-place walks). No neon blue rim stripes on Carl/Donut; all
  Seattle collapse buildings destroyed. Carl: worn dark leather jacket
  bare-chested, heart boxers, toggleable
  `pink_crocs`/`left_croc_only`/`barefoot`. Donut: plush tortoiseshell Persian
  fur, `variant: 'sapient'` visemes, Enchanted Tiara continuity,
  `shoulder_perch` on Carl's outer left shoulder (clear of face). Carry-overs:
  `dcc-floor-2` uses barefoot desperado Carl (`sylph_buffed`), `armored_skirt`
  Donut, Bugaboo Mordecai, juvenile Mongo (`mongoStepSpanPx`); `dcc-floor-3`
  reuses Floor 2 v2 rigs (Carl, Donut, Odette, Zev) and `voice_id`s. Use valid
  mood literals (`'smirk'`, not `'smug'`; `'grim'` seals Carl's mouth on V.O.
  beats) and unique `idPrefix`-scoped SVG IDs in `renderGraphicAtmosphere`.

## Ledger Sketch & Mural Projects

- **Skill & audio**: `ledger-sketch-animation`
  (`.agents/skills/ledger-sketch-animation/`) uses hand-drawn line/ink/color
  reveals varying order, pattern, and timing without consecutive repeats, plus
  continuous intro audio fading hook music under the signature tune.
- **Concept art & prompts**: `concept_art.ts` exports `InlineImage`,
  `inlinePng`, and `generateImage`, centralizes `DEFAULT_IMAGE_MODEL` (e.g.,
  `nano-banana-3`, tracked by `model-updater`), and generates 16:9
  `concept/thumbnail.png`. Unique panels (distinct subjects, scales, angles;
  refs restricted to recurring characters) use `REF_CONTINUITY_CLAUSE` in
  `style.ts` with locked `CONCEPT_PROMPT_TEMPLATE` prefix. Beat-splitting
  guidance (`SKILL.md`, `build_project.ts`) can still yield repetitive
  same-shot micro-steps.
- **Mural layout (`mural.ts`)**: seeded bounded organic walk in 16:9 box
  (`areaFactor: 1.5`, `stepMin`/`stepMax`: `0.72`-`1.05`,
  `neighborOverlap: 0.06`, `maxOverlapNeighbor: 0.14`, `maxOverlapOther: 0.08`):
  `<=7` panels cluster right of left title; `>7` surround centered title.
  Arrows/threads, per-illustration captions (kept in `mural.json` for QA), and
  `'Theory:'` prefixes (`cleanTitle()`) removed.
- **Git tracking**: commit text-only theory artifacts (script, prompts, layout,
  scenes); keep generated media gitignored.

## Blender 3D Engine & Remote Rendering

- **Architecture**: opt-in `blender-3d-animation` skill (`314a5bc`, `e4fd58b`)
  adds a 3rd engine beside SVG (`@resvg/resvg-js`) and Canvas 2D + raw WebGL2
  (no Three.js). All 3 share `tts_synth.py`, `audio_synth.py`, `timeline.json`,
  `audio_mix.ts`, `subtitles.ts`, `stitch_movie.ts`, and `audit_project.ts`.
- **Local scripts**: `scripts/blender_env.sh` installs Python 3.13, `bpy` 5.3.1,
  numpy, pillow, and 18 X11/OpenGL `.deb` libs into gitignored `.blender-env/`
  via `UV_PYTHON_INSTALL_DIR=.blender-env/python`. `scripts/blender_kit.py`
  provides `bmesh`-only geometry/instancing, armature/skinning/shape-keys,
  procedural PBR + `cel_bands`/`waterline_z`, and `configure_cycles_device()`
  (`auto` OPTIX->CUDA->CPU, `optix`, `cuda`, thermally capped `cpu` with GPU
  OIDN); pure math stays importable without `bpy`. `scripts/blender_worker.py`
  loads `SHOTS` or `setup_scene(ctx)` and supports `benchmark`, `qa-sheet`,
  resumable `render`, `encode-pipe` (PIL/NumPy Lanczos upscale, UnsharpMask,
  split-tone), `--device`, `--frames`, and `--grade-out-dir`.
- **Remote GPU queue**: `renderer/{Dockerfile,server.py}` builds
  `jklinker/animation-generator-renderer:latest` (1.44 GB,
  `python:3.13-slim-bookworm`) with stdlib HTTP queue (`GET /health`,
  `POST /jobs`, `GET /jobs/<id>`, `GET /jobs/<id>/result.tar`,
  `DELETE /jobs/<id>`), optional `RENDERER_API_KEY` Bearer auth, `nvidia-smi`
  free-VRAM gate (`MIN_FREE_VRAM_MIB=512`), safe tar extraction, and TTL
  pruning. `scripts/blender_remote.sh` and `--aibox` in
  `scripts/render_blender_scene.ts` run ephemeral SSH renders on `unraid-aibox`
  (`root@192.168.1.57:18090`, RTX PRO 4000 Blackwell) with random 48-hex Bearer
  token in a `0600` temp `--env-file` (deleted post-run), OptiX cache at
  `/mnt/u2-pool/ai/blender-renderer/cache:/cache`, SIGINT/SIGTERM handling, and
  `finally` teardown. `runRemoteJob` streams `result.tar` via
  `pipeline(Readable.fromWeb(...))` to avoid OOM.
- **Standalone 3D & sprite experiments**:
  - `projects/dcc-opening-3d`: `01-seattle-collapse` + `02-title-card` -> 1080p
    24fps HEVC `output/movie.mkv` (`.srt` + `thumbnail.png`), strict `bmesh`
    modules (`carl.py`, `donut.py`, `mrs_parsons.py`, `seattle_street.py`,
    `dungeon_title.py`, `textures.py`), `tests/dcc-opening-3d.test.ts`.
    Delegate visual frame audits to parent or vision-capable model (`flash`),
    not `flash_lite`.
  - `projects/low-water/`: 109.85s headless Cycles opening built without
    existing skills (`blender/{harbor,actors,interiors,shots}.py`,
    `make_{score,sfx,mix}.py`, `finish.py`, `tests/low-water.test.ts`);
    `finish.py` adds PIL bloom/grain/sharpen/split-tone + native 1080p titles ->
    H.264 BT.709 MKV (48 kHz AAC, `.srt`). Resolve font paths relative to
    `__file__`; share collision constants (e.g., `HAWSER_HIT`) with tests; fall
    back to prebuilt voices if custom slots are full.
  - `projects/dcc-opening-cinema/` (`a32487e`): from-scratch 2D painterly plates
    (6) + chroma-keyed sprites (10) via `src/{chroma,vfx,post,shots}.js`,
    `index.html`, `render.ts` (Puppeteer), `mux.ts` (1080p 24fps H.264 High CRF
    16, 48 kHz AAC 256k, `.srt`, MKV chapters). Gitignores `preview/`,
    `.mux-tmp/`, `output/*.mkv`.

## Rejected Approaches

- **Qwen-SVG**: no weights/SDK; browser-only CSS `@keyframes` (~4-5s clips
  losing rigs, kinematics, lip sync, headless 4K); CodeAudio MDCT worse than
  Gemini TTS + Lyria + stem-mix. `harry-potter-test` prototypes cut payload
  57.7% / elements 45.7% but motion looked jumpy; reverted.
- **Procedural Three.js primitives** (`Sphere`/`Cylinder`/`CapsuleGeometry`):
  looked toy-like; prefer `canvas-webgl-2d` for character-driven narrative
  scenes.
