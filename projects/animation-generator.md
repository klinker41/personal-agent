---
topic: animation-generator
category: project
tags: [project, animation-generator]
updated_at: 2026-12-30T07:32:11.110531+00:00
compacted_at: 2026-12-30T07:32:11.110531+00:00
compacted_bullets: 60
compacted_chars: 25165
confidence: 0.95
---

# Project: Animation-Generator

## Architecture & Repo Layout

- **Repo & mount**: `unraid-nas` (`/mnt/user/ai/animation-generator`) mounted
  at `/workspace/animation-generator` via `stacks/unraid-nas/ai/compose.yaml`.
  Headless sidecars skip `update_steps`/`update_focus`.
- **Scale & styles**: ~1,037 tracked TS files (~470k LOC: ~422k in 17 isolated
  `projects/`, ~47k shared root pipeline). Styles live in
  `.agents/skills/<style>/`; register new ones in `scene-audit/SKILL.md`,
  `AGENTS.md`, and `README.md`.
- **Assets & fonts**: TS SVGs rasterize via `@resvg/resvg-js` (no image models
  except `ledger-sketch-animation` concept art). Static TTFs in
  `resources/fonts/` (`Cinzel{,-Bold}` 400/700,
  `Outfit{,-SemiBold,-Bold,-ExtraBold}` 400-800) serve popups, HUDs,
  `title-card-stage.ts`, and Canvas 2D.
- **Project layout (`projects/<slug>/`)**: `project.json` (`title`, `style`,
  `genres`, `summary`, `published`), `chapters/` or `parts.json` +
  `parts/<NN>-<slug>.md`, `voices.json`, `soundtrack.json` (ambience + Lyria
  cues), `assets/{characters,props,sets}/`, `scenes/<slug>/` (`script.json`,
  `scene.ts`, `timeline.json`, `audio/sound_manifest.json`, `qa_sheet.png`,
  `qa_proxy.mp4`, `scene.mkv`), and gitignored `output/movie.mkv` (stem-mixed
  audio, embedded `.srt`).
- **Shared `series/` layout**: used for Goblet of Fire and DCC Floor 5+; all
  58/58 rigs support `standardActorProps(r)` and `lightRig` (DCC, `b451976`).
- **Source EPUBs**: `scripts/extract_epub.py` splits EPUBs into gitignored
  `projects/<slug>/source/` (skipped for HP). DCC Books 1-8 (NAS
  `Books/Matt Dinniman` -> `source/epubs/`) ground v2+ blueprints, script regen,
  and part audits.
- **Movie symlinks (`scripts/link_movies.ts`, `tests/link-movies.test.ts`)**:
  populates `movies/` (`.gitkeep`, Jellyfin) with sanitized titles (`:` ->
  ` - `). In-progress projects link highest-res `output/{parts,chapters}/` MKVs
  (`4k`>`1440p`>`1080p`>`720p`, pruning stale links); completed ones link
  `../projects/<slug>/output/movie.mkv` to `movies/<Title>.mkv` and remove empty
  dirs/part links without overwriting non-symlinks, foreign links, or real
  `.mkv` files.

## Active Projects

- **Harry Potter (`cel-animation`)**: `philosophers-stone` complete (17/17, 103
  scenes); `chamber-of-secrets` complete (18/18 UK chapters, `chapters.json`);
  `prisoner-of-azkaban` (22 UK chapters) through Ch. 17 (*Cat, Rat and Dog*,
  scenes 68-107; `buckbeak.ts` `stridePhase`/`walkAmount`, `hospital-wing.ts`
  `golden_afternoon`, `walden-macnair.ts` `'cold' | 'smirk' | 'grim'`);
  `harry-potter-test`.
- **Dungeon Crawler Carl (`graphic-novel-animation`)**: v1 `dcc-floor-1` (11/11,
  60 scenes, B1 Ch. 1-27), `dcc-floor-2` (11/11, B1 Ch. 28-47 + Epilogue),
  `dcc-floor-3` (12/13, Part 13 `book-2-epilogue` left); v2 `dcc-floor-1-v2`
  (12/12, B1 Ch. 26-27 / scene 66), `dcc-floor-2-v2` (7/11, through Part 07
  *The MOAB & Stairwell Pit*, B1 Ch. 40); later `dcc-floor-4` (12/14, Parts
  9-12 done), `dcc-floor-5..10-11` (`project.json` V2 defaults; *The Iron
  Tangle* Parts 1-7/14, scenes 01-42+).
- **Reference, theory & prototypes**: `neutron-star-demo` (4K
  `kurzgesagt-animation`, `kurzgesagt-bird.ts`
`scientist`/`astronaut`/`citizen`,
  `cosmic-stage.ts`); `quality-pilot` (golden 2-scene benchmark,
  `studio_metrics` in `audit_project.ts`);
  `projects/theories/<YYYY-MM-DD>-<corpus>-<slug>/` (`script/`,
  `audit/gate-2-concept.md`..`gate-5-final.md`, relative symlinks in
  `movies/Theories/` + Jellyfin scan); prototypes (`dcc-opening-3d`,
  `dcc-floor-1-v3`, `low-water`, `dcc-opening-cinema`).

## Rendering, Stitching, Metadata & Thumbnails

- **720p-first workflow**: iterate, run Gate 2 QA, `bun test`, and
  `self-review-commit` at `720p` (`1280x720`, `DEFAULT_STAGE_WIDTH/HEIGHT`);
  defer `4K` (`3840x2160` HEVC) until gates pass (9x fewer pixels,
  `SvgWorkerPool` active at `width > 640`, identical `640x360` `qa_sheet.png`
  and `12fps` `qa_proxy.mp4`, ~9.07s vs ~10.67-18.47s/video-sec).
- **Skip & render lock**: `render_scene.ts --skip-existing` probes dims via
  `probeMedia()`, re-rendering `720p` drafts on `--resolution 4k`. Shared lock
  serializes 4K batches, 4K/1080p stitches, Gate 3 audits,
  `tests/pipeline.test.ts`, and `tests/<project>.test.ts`. Avoid CPU-heavy tests
  during stitches; pass isolated `ANIMATION_RENDER_LOCK_PATH` to `bun test`
  (e.g., `tests/thumbnail.test.ts`).
- **Stitching (`scripts/stitch_movie.ts`)**: builds 4K HEVC `output/movie.mkv`
  (`--scenes <glob>`, `--chapter <N|all>`, `--part <N|all>`, `--skip-existing`;
  supports `scene.canvas.ts`), reusing `.stitch-cache/movie` to stream-copy
  video on audio re-mixes. `--chapter`/`--part` default to 1080p HEVC
  `output/{chapters,parts}/<NN>-<slug>-1080p.mkv` (4 decode threads for
  `norm_*`; temp cache cleaned in `finally`).
- **Chapters & MKV metadata (`tests/chapters.test.ts`, `scripts/common.ts`)**:
  `loadProjectChapterEntries()` reads `parts.json` then `chapters.json`
  (`'Part N: <Title>'` / `'Chapter N: <Title>'`). Only full `output/movie.mkv`
  (`!isSubset && isMkvOutput`) embeds chapters via `resolveMovieChapters()`
  (clamped dissolve bounds) and FFMETADATA1 across stream-copy,
  `filter_complex`, and fallback concat (count check + `--skip-existing`
  re-stitch on mismatch). Embeds/validates `MkvMetadata`, `mural.json` +
  `script/beats.json` beat chapters, and English audio tags (`language=eng`,
  `title=English`). Lossless `--retag` (`-map_metadata:g -1`, cover guard,
  rejects `--scenes`, honors `--skip-existing`, post-retag probe) updates tags.
  `common.ts` provides `hasThumbnail` (ignores `'(attached pic)'`),
  `MediaChapter`, `MediaProbe.{chapters,metadata,audioLanguage}`,
  `parseProbeChapters()`, `parseProbeMetadata()`, `unescapeFfmetadataValue()`,
  `parseFfmetadataTags()`, and `readFullContainerTags()` (`-f ffmetadata -`
  fallback, keeps `creation_time` from stderr).
- **Thumbnails (`scripts/generate_thumbnail.ts`, `tests/thumbnail.test.ts`)**:
  reuses `concept_art.ts` for 16:9 thumbnails and `thumbnail.manifest.json`
  variants (`mainStyle` inheritance) across SVG styles and `canvas-webgl-2d`.
  Redirects ledger projects to `concept_art.ts`, rejects path traversal, skips
  recorded variants (delete `thumbnails/part-<NN>.png` to regen), and omits
  text-heavy prop sheets from `refs`. `stitch_movie.ts`
  (`buildManifestThumbnailCandidates`) attaches one cover: full `movie.mkv`
  uses `thumbnail.{png,jpg}` or `concept/thumbnail.png`; `--part`/`--chapter`
  prefer `thumbnails/{part,chapter}-NN.{png,jpg}` (fallback main); ad-hoc
  `--scenes` stay unattached.
- **Post-rigging checklist**: refresh turnarounds, re-render scenes, re-stitch
  `output/movie.mkv`, run `audit_project.ts --check-movie --resolution 4k`,
  spot-check `qa_sheet.png`, run `link_movies.ts`, and pass `bun test`.

## Art Styles, Engines & Scene APIs

- **`cel-animation` (HP)**: bold ink, flat fills, stepped shadows, two-pass
  `<rect>` capsule limbs, model sheets (`front`/`three_quarter`/`side`, 5
  visemes, blinks). `scripts/rigging.ts` exports `renderTaperedCapsulePath`,
  `renderCelArm`, `renderCelLeg`, `renderCelNeck`, `renderCharacterModelSheet`.
- **`graphic-novel-animation`**: full-color adult comic (not noir-only);
  cubic-Bezier anatomy (`primitives.ts`), 2-pt perspective, ink hatching, color
  scripts, `buildBarefootPath`/`frontBarefootBounds`, enlarged
  `renderSystemHudPanel` (explicit `height` required). Staging: 60-110s scenes
  (~120-220 words, 6-12+ beats), 5-10s cuts (no static wide >10s), dense
  FG/MG/BG sets, `angle: 'side'` walks, signed `worldX` stride.
- **`kurzgesagt-animation`**: lineless flat-vector SVG; `primitives.ts` exports
  `KURZ_PALETTES`, `KURZ_BIRD_COLORWAYS`, and
  `renderKurz{Defs,Bird,Sphere,Cloud,Starfield,Callout,ScaleBar,RingChart,Banner,Human,ModelSheet}`.
- **`canvas-webgl-2d`**: Canvas 2D (`canvas2d_{painter,svg_bridge}.ts`) + WebGL2
  2.5D compositor (`canvas2d_{compositor,types}.ts`) via headless
  Chromium/SwiftShader (`scripts/{webgl_browser,render_canvas_scene}.ts`),
  previewed via `scripts/preview_canvas.ts`. Supports `screenSpace` HUD planes,
  `stagePointToScreen`/`buildBoundedCamera25D`, bundled fonts, `--qa-only`, and
  multi-scene `--ref-qa`. Defaults to `1080p` (`DEFAULT_CANVAS_RESOLUTION`); SVG
  skills default to `4k` (`DEFAULT_RESOLUTION`); override with
  `--resolution`/`--res`.
- **Canvas performance (`fd128b6`)**: default `--concurrency 1` (avoids parallel
  SwiftShader CPU overheating), resume with `--skip-existing`, pin cores with
  `AGY_CANVAS_MAX_CORES` (`taskset`). WebGL2 YUV420p streaming,
  `--disable-accelerated-2d-canvas`, `{ willReadFrequently: true }`, 512x288
  stain texture (`paper_gl.ts`), and compositor fast paths yield ~22-23 fps @
  1080p (3.8-4.5x) / ~50 fps @ 720p (4.1x) on ledger-sketch (3.2-4.0x less CPU),
  7.4 fps @ 1080p on `showcase-01` (1.76x, 2.0x less CPU), MAE 1.69-4.70/255.
- **Shared arm/hand primitives (`tests/graphic-novel.test.ts`)**: graphic-novel
  (`renderGraphicArm`, `renderSculptedForearmPath`, `buildGraphicHand`) and cel
  (`renderCelArm`, `renderCelForearmPath`, `buildCelHand`) share flush tapered
  wrists (`bareForearm` on cel), open-top Pass 1 ink + tucked stroke-free Pass 2
  fills, wrist-coupled sizing (`wWrist`, `palmScale`), front right-arm
`thumbDir`
  mirror, bare-wrist shadow continuity, and 5 `HandPose` Bezier silhouettes
  (`relaxed`, `fist`, `point`, `open_palm`, `cup`).
- **Scene/math APIs**: `FrameInput` (`activeSpeaker`, `beatId`, `viseme`);
  `FrameOutput.actors` telemetry (`worldX`, `facing`, `walkPhase`, `walkAmount`,
  `stepSpanPx`) and cutaway metadata; anchor cutoffs/cutaways to
  `beatStart`/`beatEnd`; `parabolicArc(...)` needs 6 args ->
  `{ x, y, tangentDeg }` (fewer yield `NaN`); `visibleWorldIndexRange` ->
  `{ firstIndex, lastIndex }`; `GraphicShaft` takes `xTop`, `widthTop`, `xBot`,
  `widthBot`.
- **Studio V2 pipeline**:
  - `scripts/scene_dsl.ts`: `studioV2: true` enables brisk walk clamping
    (`speedPxPerSec`, ~108 px/s, ~1.7-1.8 steps/s), phrase cuts, J-cuts,
    head-based close-ups, and real OTS framing. `evaluateActorGeometry()`
    anchors static-x actors to earliest walk segment's `fromX` during lead-in
    (`firstS < shotEndSec`) and always emits `worldX: g.x`.
    `resolveShotCamera()` smoothstep-ramps walk lead-room camera shifts with
    `camFollowAmount` (emitting `camX`/`camY`). Provides gap-free
    `ctx.effectiveBeatId` (holds latest beat through pauses, resolves incoming
    beat in `leadFrames`) and J-cut-aligned `BeatVisibilitySpec`
    (`visible: { fromBeat, untilBeat }`).
  - `scripts/check_project.ts`: rejects raw `input.beatId` (and
    `const { beatId } = input`) in post-V2 `defineScene()`, directing authors to
    `effectiveBeatId` or `BeatVisibilitySpec`.
  - `scripts/acting.ts` & `scripts/foley.ts`: joint-space gesture transitions,
    auto-blink, gaze tracking, prosody acting, rotational smear/ratchet, and
    stride-locked 48 kHz mono footsteps with stereo pan.
  - `scripts/svg_worker.ts` & `scripts/render_scene.ts`: premultiplied DOF
    plate caching, 24 fps QA proxy, and auto-foley; `defineScene` defaults
    tight-shot separation to atmospheric veil (`dofBlur` opt-in).
  - Lighting: `renderCharacterRimAccent` uses soft radial backlight auras;
    `renderPracticalLightsFront` uses soft radial gradients (no hard cores).

## Audio, Voices & TTS

- **Voices & cues (`voices.json`, `scripts/tts_synth.py`)**: reuse `voice_id`
  across parts/sequels (`dcc-floor-1`/`2` share Carl `voice_8urr55rgh9zf`,
  Donut `voice_zs11a9t2v6o6`; CoS aged kids got new IDs). Keep `script.json`
  `line.style` to 0-5 word vocal cues (no blocking, traits, or prepended
  `default_style`) for `gemini-3.8-flash-tts`; anchor non-US accents
  (`"British, ..."`) on emotional/quiet/urgent beats; avoid
  `shouting`/`yell`/`roaring`/`startled` on deep voices; preserve canonical
  `line.text` where tested.
- **Per-speaker tuning & V2 timing**: per-speaker `style_anchor` (legacy hashes
  unchanged when unset; used by `dcc-floor-1-v2`/`-v3`, `dcc-floor-2-v2`,
  `dcc-floor-3`/`4`), optional `temperature`, and active-RMS loudness leveling.
  V2 adds `lipsync: "v2"` de-chatter, `overlap_sec` mixing, non-destructive
  pause compression (`max_internal_pause_sec` 0.22/0.13), and speech-rate
  equalization (`target_wps: 2.85`, cap `1.28`).
- **Voice Design & pruning (`scripts/manage_voices.py`)**: use prebuilt voices
  for minor roles; tag recurring chars `"scope": "series"` and retire
  project-specific custom voices afterwards. `tts_synth.py` accepts extended
  prebuilt IDs (`^[a-z0-9]+(?:-[a-z0-9]+)+$`) + 30 classics; enforces strict
  provisioning (`--allow-prebuilt-fallback` required); skips
  `/v1beta/interactions` via `is_active_designed_voice()` when
  `"voice_retired": true`; defers `create_designed_voice()` past
  `.cache_manifest.json` checks; catches HTTP 429 `RESOURCE_EXHAUSTED`
  (200-voice cap) -> prebuilt fallback; never auto-deletes. Stdlib acoustic
  fingerprinting (gitignored `scripts/.voice_ref_cache.json`) drives outlier
  retries (`--consistency-retries`, default 2; softens punctuation/ALL-CAPS on
  retry 2 while keeping verbatim timeline/SRT text). `manage_voices.py` offers
  `catalog` (2,150 cached in gitignored `scripts/.voices_catalog_cache.json`),
  `audit`, and `prune` (`--project`, `--sync-retired`, `--apply`, `--orphans`,
  `--ids`); preserves `voice_id`/`voice_prompt`, series-scoped and active refs;
  deletes API orphans only with `--orphans`/`--ids`.
- **Synthesis & mixing (`scripts/audio_synth.py`, `scripts/audio_mix.ts`,
  `tests/pipeline.test.ts`)**: `hearth_crackle` fallback (`09c3446`) uses ~3/s
  smoothed pops (not ~35/s); delete `assets/audio/synth/hearth_crackle.wav` to
  regen. `mixMovieAudio` renders spans at natural duration, positions via
  `combineWavTracks` (`adelay` + `apad`/`atrim`) on 4 buses, and deletes span
  temps per `master_*.wav`. `renderSpanWav` loops short cues with
  `buildLoopedConformFilter` (`O(1)` `qsin` crossfade tile; `aloop` fallback).
  `runFfmpeg` spills `-filter_complex` >32 KiB to temp files (`E2BIG` fix).

## QA, Kinematics & Auditing

- **Kinematics (`scripts/{kinematics,audit,audit_project}.ts`)**:
  `computeStepSpanPx` and signed `worldX` in `computeStridePhase` drive toe-off
  flex and heel-strike cushion; `auditSceneWalkCycles` flags moonwalking, rigid
  sliding (`isGroundedNonWalk`), `walkPhase` snaps, and walk-in-place pre-QA.
- **`scene-audit`** (explicit `PASS`/`FAIL` per target; no `N/A`/sampling):
  - **Gate 1 (Assets)**: `*_sheet.png` visual/stride checks +
    `auditPoseConnectivity` (`render_asset.ts`, flood-fill + `1px` erosion)
    requiring single-component silhouettes (no `<3px` pinched joints).
  - **Gate 2 (Scenes)**: `qa_sheet.png` + `qa_proxy.mp4` on every new/edited
    scene (incl. stationary dialogue): moonwalking, sliding, facing-vs-travel,
    `>12s` static holds (DCC `<=8s`), HUD/sign clearance, occlusion, cut-masked
    transfers, lip-sync, audio quality, downscaled HUD legibility.
  - **Gate 3 (Publish)**: stitched 4K `output/movie.mkv` + 1080p part/chapter
    exports.
- **Delegation**: run each gate's read-only `research` subagent on `flash` once
  with rendered outputs + `script.json`/`soundtrack.json` only; reuse via
  `send_message` (distinct from `self-review-commit`, which audits diffs via
  `self`).
- **Pre-review audit (`scripts/audit_project.ts`, `tests/audit-project.test.ts`,
  `scripts/manage_voices.py`)**: validates scripts vs voices/soundtrack, beat
  IDs, `dissolve` overlaps, `audio_synth.py` specs; probes MKV streams,
  subtitles, durations, stems, `chapterCount`, covers, metadata; FFmpeg
  `volumedetect` flags silence, clipping, res mismatches, stale `movie.mkv`,
  missing/empty thumbnails/chapters, `>6 dB` jumps; warns on `fallback:` cache
  entries, unprovisioned `voice_prompt` speakers, whispering/deep-voice pitch
  triggers, unanchored accents, and `series_downgrades`/conflicts. Adds V2
  errors (warnings on legacy) for rendered-SVG viseme diffs (closed vs wide),
  cuts to absent targets, short intra-shot actor flickers (`<= 12` frames,
  logical presence), and abrupt intra-shot camera jumps. Mark off-screen V.O.
  (e.g., `system_ai`) `"cutaway": true` in `script.json`.
- **Helpers**: `render_asset.ts` provides `formatAssetFailure()` (relative
  `file:line` stacks) and `renderAssetJobs()` (runs all jobs, reports all
  failures). `environment.ts` `auditBackgroundContinuity()` returns
  `ok: boolean` (parity with `common_browser.ts`; used in
  `tests/<movie-slug>.test.ts`).

## Dungeon Crawler Carl Movies

- **Scope & ordering**: 60-120 min 4K `graphic-novel-animation` under
  `projects/dcc-floor-*/parts.json`, sorted by `(starting_floor, version)`
  (unsuffixed `v1`, `-v2` after): `dcc-floor-1` (ex `dungeon-crawler-carl`),
  `2`-`5`, `6-7`, `8`, `9` (*This Inevitable Ruin*), Book 8 `dcc-floor-10-11`
  (possibly `4-5`). Floors 1-2 v1 & early 3 had canon errors; v2+ and later
  floors are EPUB-grounded via `proposal/{overview,part-XX}.md` (paraphrased
  R-rated dialogue to avoid recitation blocks).
- **`dcc-movie-generator` sidecar**: advances active floor one part/run via
  `parts.json` (720p-first Gate 1/2, `audit_project.ts`, `bun test`,
  `self-review-commit`, 4K promote, stitch 4K movie + 1080p part, Gate 3, push
  `main`, notify Slack).
- **Tests**: `tests/dcc-floor-1.test.ts` (`renderPreview()` smoke; 32+ scene
  suites need extended timeouts), `tests/dcc-proposals.test.ts` (Floors 2-9),
  `test_dcc_movie_generator.py`.
- **Canon & assets**: `dcc-floor-1` opens with `carl.ts`, `princess-donut.ts`,
  `seattle-collapse.ts`, `title-card-stage.ts`, `01-the-collapse`,
  `02-title-card`; `dungeon-corridor.ts` fixed flagstones (translate
  horizontally). No neon blue rim stripes on Carl/Donut; all Seattle buildings
  destroyed. Carl: bare-chested dark leather jacket, heart boxers, toggleable
  `pink_crocs`/`left_croc_only`/`barefoot`. Donut: tortoiseshell Persian,
  `variant: 'sapient'` visemes, Enchanted Tiara, `shoulder_perch` on Carl's
  outer left shoulder. Carry-overs: `dcc-floor-2` barefoot desperado Carl
  (`sylph_buffed`), `armored_skirt` Donut, Bugaboo Mordecai, juvenile Mongo
  (`mongoStepSpanPx`); `dcc-floor-3` reuses Floor 2 v2 rigs & `voice_id`s.
  Valid moods (`'smirk'`, not `'smug'`; `'grim'` seals Carl's mouth on V.O.);
  unique `idPrefix` SVG IDs in `renderGraphicAtmosphere`. Mantaur thumbnails:
  upright on TWO muscular human legs (NO horse body/centaur hindquarters/tail),
  two pairs of arms. Shared-set compat: gate later-part upgrades (e.g.,
  `incubus-guildhall.ts` `showFireplace ? 298 : 316`) behind optional flags.
- **Floor 5 (`projects/dcc-floor-5/`)**: `voices.json` reuses Floor 4 series
  IDs incl. Mordecai, designed `gwen`/`juice_box`/`skarn`, catalog `clay`;
  `soundtrack.json`, `thumbnail.json`, `tests/dcc-floor-5.test.ts`. Shared V2
  assets `juice-box` and `personal-space` (pinned by `floor`) under
  `series/dcc/assets/` (`tests/series-assets.test.ts` rig count `>= 23`). In
  `series/dcc/assets/characters/princess-donut.ts`, `renderDonutMouth()`
  branches on viseme (`closed`, `narrow`, `open`, `wide`, `round`) before hiss
  fangs/aperture, and focus/thermal sunglasses rims clear nose/mouth.

## Ledger Sketch & Mural Projects

- **Skill & audio**: `ledger-sketch-animation`
  (`.agents/skills/ledger-sketch-animation/`) uses varied hand-drawn
  line/ink/color reveals (no consecutive repeats) and continuous intro audio
  fading hook under signature tune. `build_project.ts` bounds: `1,500-4,500`
  words (`8-25 min`, max 26 w/ intro/outro). Re-running `init` resets scene
  edits; restore manual TTS line splits (e.g., `St. Mungo's`).
- **Concept art (`concept_art.ts`)**: exports `InlineImage`, `inlinePng`,
  `generateImage`, `DEFAULT_IMAGE_MODEL` (`nano-banana-3`, tracked by
  `model-updater`), 16:9 `concept/thumbnail.png`. Unique panels (refs for
  recurring chars only) use `REF_CONTINUITY_CLAUSE` (`style.ts`) and locked
  `CONCEPT_PROMPT_TEMPLATE`. Beat-splitting can emit repetitive micro-steps.
- **Choreography (`choreography.ts`, `ceef507`)**: deterministic
  `planChoreography(candidates, seed)` mixes formats (`standard` 4:3, `wide`
  16:9 `pan-scroll`, `tall` 3:4 `tilt-scroll`, 3-object 1:1 `spot` clusters) and
  cameras (`macro-pullback`, `diptych`, `line-reframe`, `callbackTo`) with
  budgets, cooldowns, and legacy `mural.json`/`prompts.json` compat.
- **Mural layout (`mural.ts`, `06e16b4`)**: seeded organic walk in 16:9
  (`areaFactor: 1.5`, `stepMin`/`stepMax`: `0.72`-`1.05`,
  `neighborOverlap: 0.06`, `maxOverlapNeighbor: 0.14`,
  `maxOverlapOther: 0.08`): `<=7` panels cluster right of left title; `>7`
  surround centered title. Removed overlays: vellum, stick diagrams, red-ink,
  arrows/threads, threadlines, visible captions (kept in `mural.json` for QA),
  and `'Theory:'` prefixes (`cleanTitle()`). Commit text-only theory artifacts;
  gitignore generated media.

## Blender 3D & Remote GPU Rendering

- **Architecture**: opt-in `blender-3d-animation` (`314a5bc`, `e4fd58b`) is a
  3rd engine beside SVG and Canvas 2D + raw WebGL2 (no Three.js); shares TTS,
  audio, timeline, subtitles, stitch, and audit pipelines.
- **Local scripts**: `scripts/blender_env.sh` installs Python 3.13, `bpy`
  5.3.1, numpy, pillow, and 18 X11/OpenGL `.deb` libs into gitignored
  `.blender-env/` (`UV_PYTHON_INSTALL_DIR=.blender-env/python`).
  `scripts/blender_kit.py`: `bmesh`-only geometry/instancing,
  armature/skinning/shape-keys, procedural PBR + `cel_bands`/`waterline_z`,
  `configure_cycles_device()` (`auto` OPTIX->CUDA->CPU, `optix`, `cuda`, capped
  `cpu` + GPU OIDN); pure math importable without `bpy`.
  `scripts/blender_worker.py`: loads `SHOTS` or `setup_scene(ctx)`; supports
  `benchmark`, `qa-sheet`, resumable `render`, `encode-pipe` (Lanczos,
  UnsharpMask, split-tone), `--device`, `--frames`, `--grade-out-dir`.
- **Remote GPU queue**: `renderer/{Dockerfile,server.py}` builds
  `jklinker/animation-generator-renderer:latest` (1.44 GB,
  `python:3.13-slim-bookworm`), stdlib HTTP (`GET /health`, `POST /jobs`,
  `GET /jobs/<id>`, `GET /jobs/<id>/result.tar`, `DELETE /jobs/<id>`),
  optional `RENDERER_API_KEY` Bearer, `nvidia-smi` gate
  (`MIN_FREE_VRAM_MIB=512`), safe tar extract, TTL prune.
  `scripts/blender_remote.sh` and `scripts/render_blender_scene.ts --aibox` run
  ephemeral SSH renders on `unraid-aibox` (`root@192.168.1.57:18090`, RTX PRO
  4000 Blackwell) with 48-hex Bearer in `0600` temp `--env-file` (deleted
  post-run), OptiX cache `/mnt/u2-pool/ai/blender-renderer/cache:/cache`,
  SIGINT/SIGTERM handling, `finally` teardown. `runRemoteJob` streams
  `result.tar` via `pipeline(Readable.fromWeb(...))`.

## Standalone 3D & Sprite Experiments

- **`projects/dcc-floor-1-v3/`**: isolated `blender-3d-animation` setup;
  orphaned 2D `scene.canvas.ts` in `_legacy_2d/scenes/`; local `.gitignore`
  excludes `_cache_cc0/`, `_legacy_2d/`,
  `assets/{models,props_glb,textures,sheets}/`. `hud_overlay.py` and
  `dungeon_sets.py` resolve fonts locally and on `aibox`. Tested by
  `tests/dcc-floor-1-v3.test.ts` and `tests/dcc-proposals.test.ts`.
- **`projects/dcc-opening-3d`**: `01-seattle-collapse` + `02-title-card` ->
  1080p 24fps HEVC `output/movie.mkv` (`.srt` + `thumbnail.png`), `bmesh`
  modules, `tests/dcc-opening-3d.test.ts`. Audit frames with parent/`flash`
  (not `flash_lite`).
- **`projects/low-water/`**: 109.85s headless Cycles opening
  (`blender/{harbor,actors,interiors,shots}.py`, `make_{score,sfx,mix}.py`,
  `finish.py`, `tests/low-water.test.ts`); H.264 BT.709 MKV (48 kHz AAC,
  `.srt`). Resolve fonts relative to `__file__`; share collision constants
  (`HAWSER_HIT`) with tests.
- **`projects/dcc-opening-cinema/` (`a32487e`)**: 2D painterly plates (6) +
  chroma-keyed sprites (10), `src/{chroma,vfx,post,shots}.js`, `index.html`,
  `render.ts` (Puppeteer), `mux.ts` (1080p 24fps H.264 High CRF 16, 48 kHz AAC
  256k, `.srt`, MKV chapters). Gitignores `preview/`, `.mux-tmp/`,
  `output/*.mkv`.

## Tooling, Workflow & Rejected Alternatives

- **Status & tests**: use `bun scripts/status.ts` (`--next`, `--check-md`,
  `--timeline`) instead of ad-hoc `python -c`. Full `bun test` can hit
  transient 5000ms timeouts in `tests/dcc-floor-3.test.ts` (passes standalone).
- **Render decoupling & telemetry**: decouple heavy 4K render, stitch, and
  notify steps from agent sessions to avoid 32-51 min idle cache loss; only
  re-stitch once all parts exist. Baseline HP/DCC runs (~116-125 turns, 382-407
  steps, 1.14M-1.49M uncached input, 36.1M-39.4M cache-read, 169K-241K output,
  10-20 errors/part) exceeded the sidecar-auditor `>350` step ceiling.
- **Rejected**: Qwen-SVG (no weights/SDK; browser-only CSS `@keyframes` ~4-5s
  clips losing rigs/kinematics/lip-sync/headless 4K; CodeAudio MDCT worse than
  Gemini TTS + Lyria + stem-mix; `harry-potter-test` cut payload 57.7% /
  elements 45.7% but jumpy motion reverted); procedural Three.js primitives
  (toy-like; prefer `canvas-webgl-2d` for character narratives).
