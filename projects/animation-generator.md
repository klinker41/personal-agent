---
topic: animation-generator
category: project
tags: [project, animation-generator]
updated_at: 2026-12-29T07:32:13.116350+00:00
compacted_at: 2026-12-29T07:32:13.116350+00:00
compacted_bullets: 83
compacted_chars: 27165
confidence: 0.95
---

# Project: Animation-Generator

## Architecture & Repo Layout

- **Repo & mount**: `unraid-nas` (`/mnt/user/ai/animation-generator`) mounted at
  `/workspace/animation-generator` via `stacks/unraid-nas/ai/compose.yaml`.
  Headless sidecars skip `update_steps`/`update_focus`.
- **Scale & styles**: ~1,037 tracked TS files (~470k LOC: ~422k across 17
  isolated `projects/`, ~47k shared root pipeline). Styles live in
  `.agents/skills/<style>/`; register new ones in `scene-audit/SKILL.md`,
  `AGENTS.md`, and `README.md`.
- **Assets & fonts**: TS SVGs rasterized via `@resvg/resvg-js` (no image models
  except `ledger-sketch-animation` concept art). Static TTFs in
  `resources/fonts/` (`Cinzel{,-Bold}` 400/700;
  `Outfit{,-SemiBold,-Bold,-ExtraBold}` 400-800) serve popups, HUDs,
  `title-card-stage.ts`, and Canvas 2D.
- **Project layout (`projects/<slug>/`)**: `project.json` (`title`, `style`,
  `genres`, `summary`, and `published` when complete), `chapters/` or
  `parts.json` + `parts/<NN>-<slug>.md` (per-entry `summary`/`published`),
  `voices.json`, `soundtrack.json` (ambience + Lyria cues),
  `assets/{characters,props,sets}/*.ts`, `scenes/<slug>/` (`script.json`,
  `scene.ts`, `timeline.json`, `audio/sound_manifest.json`, `qa_sheet.png`,
  `qa_proxy.mp4`, `scene.mkv`), and gitignored `output/movie.mkv` (stem-mixed
  audio, embedded `.srt`).
- **Shared `series/` layout**: adopted for Goblet of Fire and DCC Floor 5+ to
  avoid duplicating rigs per book/floor; all 58/58 `series/` rigs support
  `standardActorProps(r)` and `lightRig` (DCC, commit `b451976`).
- **Source EPUBs**: `scripts/extract_epub.py` splits EPUBs into gitignored
  `projects/<slug>/source/` (skipped for HP). DCC Books 1-8 (NAS
  `Books/Matt Dinniman` -> `source/epubs/`) ground v2+ blueprints, script regen,
  and part audits.
- **Movie symlinks (`scripts/link_movies.ts`, `tests/link-movies.test.ts`)**:
  populates `movies/` (`.gitkeep`, Jellyfin) with sanitized titles (`:` ->
  ` - `). In-progress projects link highest-res `output/{parts,chapters}/` MKVs
  (`4k`>`1440p`>`1080p`>`720p`, pruning stale links); completed projects link
  `../projects/<slug>/output/movie.mkv` to `movies/<Title>.mkv` and remove empty
  dirs/part links without overwriting non-symlinks, foreign links, or real
  `.mkv` files.

## Active Projects

- **Harry Potter (`cel-animation`)**:
  - `philosophers-stone` complete (17/17, 103 scenes).
  - `chamber-of-secrets` complete (18/18 UK chapters, `chapters.json`,
    `auditBackgroundContinuity` in `tests/<movie-slug>.test.ts`).
  - `prisoner-of-azkaban` (22 UK chapters) through Ch. 17 (*Cat, Rat and Dog*,
    scenes 68-107). Assets: `buckbeak.ts` (`stridePhase`/`walkAmount`),
    `hospital-wing.ts` (`golden_afternoon` variant), `walden-macnair.ts`
    (`'cold' | 'smirk' | 'grim'` expressions).
  - `harry-potter-test` (test project).
- **Dungeon Crawler Carl (`graphic-novel-animation`)**:
  - v1: `dcc-floor-1` complete (11/11, 60 scenes, Book 1 Ch. 1-27);
    `dcc-floor-2` complete (11/11, Book 1 Ch. 28-47 + Epilogue); `dcc-floor-3`
    12/13 (only Part 13 `book-2-epilogue` remains).
  - v2: `dcc-floor-1-v2` complete (12/12, Book 1 Ch. 26-27 / scene 66);
    `dcc-floor-2-v2` 7/11 (through Part 07 *The MOAB & Stairwell Pit*, Book 1
    Ch. 40).
  - Later floors: `dcc-floor-4` 12/14 complete (Parts 9-12 done);
    `dcc-floor-5..10-11` `project.json` manifests adopted V2 studio defaults;
    *The Iron Tangle* Parts 1-7 of 14 complete (scenes 01-42+).
- **Reference, theory & prototype projects**: `neutron-star-demo` (4K
  `kurzgesagt-animation` "Inside a Neutron Star", `kurzgesagt-bird.ts` with
  `scientist`/`astronaut`/`citizen`, `cosmic-stage.ts`); `quality-pilot`
  (golden 2-scene benchmark with `studio_metrics` in `audit_project.ts`);
  `projects/theories/<YYYY-MM-DD>-<corpus>-<slug>/` (scripts in `script/`, gate
  reports in `audit/gate-2-concept.md`..`gate-5-final.md`, relative symlinks in
  `movies/Theories/` + Jellyfin scan); 3D/cinema prototypes (`dcc-opening-3d`,
  `dcc-floor-1-v3`, `low-water`, `dcc-opening-cinema`).

## Rendering, Stitching, Metadata & Thumbnails

- **720p-first workflow**: iterate, run Gate 2 QA, `bun test`, and
  `self-review-commit` at `720p` (`1280x720`, `DEFAULT_STAGE_WIDTH/HEIGHT`);
  defer `4K` (`3840x2160` HEVC) until gates pass (9x fewer pixels, keeps
  `SvgWorkerPool` active at `width > 640`, identical `640x360` `qa_sheet.png`
  and `12fps` `qa_proxy.mp4`, ~9.07s vs ~10.67-18.47s/video-sec).
- **Skip & render lock**: `scripts/render_scene.ts --skip-existing` probes dims
  via `probeMedia()`, re-rendering `720p` drafts on `--resolution 4k`. Shared
  lock serializes concurrent 4K batches, 4K/1080p stitches, Gate 3 audits,
  `tests/pipeline.test.ts`, and `tests/<project>.test.ts`. Avoid CPU-heavy tests
  during active stitches; pass an isolated `ANIMATION_RENDER_LOCK_PATH` to
  `bun test` (e.g., `tests/thumbnail.test.ts`) to prevent lock timeouts from
  sidecar renders.
- **Stitching (`scripts/stitch_movie.ts`)**: builds 4K HEVC `output/movie.mkv`
  (`--scenes <glob>`, `--chapter <N|all>`, `--part <N|all>`, `--skip-existing`;
  supports `scene.canvas.ts`), reusing `.stitch-cache/movie` to stream-copy
  video on audio re-mixes. `--chapter`/`--part` default to `1080p` HEVC
  `output/{chapters,parts}/<NN>-<slug>-1080p.mkv` (4 decode threads for
  `norm_*`; temp cache cleaned in `finally`).
- **Chapters & MKV metadata (`tests/chapters.test.ts`, `scripts/common.ts`)**:
  - `loadProjectChapterEntries()` reads `parts.json` then `chapters.json`
    (`'Part N: <Title>'` / `'Chapter N: <Title>'`, bare if untitled). Full
    `output/movie.mkv` only (`!isSubset && isMkvOutput`) embeds chapters via
    `resolveMovieChapters()` (clamped dissolve bounds) and FFMETADATA1 across
    stream-copy, `filter_complex`, and fallback concat paths (count checks +
    `--skip-existing` re-stitch on mismatch).
  - Embeds/validates `MkvMetadata` (`resolveMovieMetadata()`,
    `resolveManifestEntryMetadata()`, `hasExpectedMkvMetadata()`), `mural.json`
    + `script/beats.json` beat-level chapters, and English audio tags
    (`language=eng`, `title=English`) on full movies and `--chapter`/`--part`
    exports. Lossless `--retag` (`-map_metadata:g -1`, cover-art guard, rejects
    `--retag --scenes`, honors `--skip-existing`, post-retag probe) updates tags
    without re-encoding.
  - `scripts/common.ts` provides `hasThumbnail` (ignores `'(attached pic)'`),
    `MediaChapter`, `MediaProbe.{chapters,metadata,audioLanguage}`,
    `parseProbeChapters()`, `parseProbeMetadata()`, `unescapeFfmetadataValue()`,
    `parseFfmetadataTags()`, and `-f ffmetadata -` fallback
    (`readFullContainerTags()`), preserving `creation_time` from stderr.
- **Thumbnails (`scripts/generate_thumbnail.ts`, `tests/thumbnail.test.ts`)**:
  reuses `concept_art.ts` for 16:9 thumbnails and `thumbnail.manifest.json`
  variants (`mainStyle` inheritance) across `cel-animation`,
  `graphic-novel-animation`, `kurzgesagt-animation`, and `canvas-webgl-2d`;
  redirects ledger projects to `concept_art.ts`, rejects path-traversal keys,
  and skips variants recorded in `thumbnail.manifest.json` (delete
  `thumbnails/part-<NN>.png` to force regen). Omit text-heavy prop sheets from
  `thumbnail.json` `refs`. `stitch_movie.ts`
  (`buildManifestThumbnailCandidates`) attaches one cover: full `movie.mkv` uses
  main `thumbnail.{png,jpg}` or `concept/thumbnail.png`; `--part`/`--chapter`
  prefer `thumbnails/{part,chapter}-NN.{png,jpg}` (fallback main
  `thumbnail.png`); ad-hoc `--scenes` stay unattached.
- **Post-rigging checklist**: refresh turnarounds, re-render scenes, re-stitch
  `output/movie.mkv`, run `audit_project.ts --check-movie --resolution 4k`,
  spot-check `qa_sheet.png`, run `link_movies.ts`, and pass `bun test`.

## Art Styles, Engines & Scene APIs

- **`cel-animation` (HP)**: bold ink, flat fills, stepped shadows, two-pass
  `<rect>` capsule limbs, model sheets (`front`/`three_quarter`/`side`, 5
  visemes, blinks). `scripts/rigging.ts` (re-exported in `common.ts`/shims):
  `renderTaperedCapsulePath`, `renderCelArm`, `renderCelLeg`, `renderCelNeck`,
  `renderCharacterModelSheet`.
- **`graphic-novel-animation`**: full-color adult comic (not noir-only);
  cubic-Bezier anatomy (`primitives.ts`), 2-pt perspective, ink hatching, color
  scripts, `buildBarefootPath` in `renderGraphicLeg`, `frontBarefootBounds`,
  enlarged `renderSystemHudPanel` (explicit `height` required). Staging:
  60-110s scenes (~120-220 words, 6-12+ beats), 5-10s cuts (no static wide
  >10s), dense FG/MG/BG sets, `angle: 'side'` walks, signed `worldX` stride.
- **`kurzgesagt-animation`**: lineless flat-vector SVG; `primitives.ts` exports
  `KURZ_PALETTES`, `KURZ_BIRD_COLORWAYS`, and
  `renderKurz{Defs,Bird,Sphere,Cloud,Starfield,Callout,ScaleBar,RingChart,Banner,Human,ModelSheet}`.
- **`canvas-webgl-2d`**: Canvas 2D (`canvas2d_{painter,svg_bridge}.ts`) + WebGL2
  2.5D compositor (`canvas2d_{compositor,types}.ts`) via headless
  Chromium/SwiftShader (`scripts/{webgl_browser,render_canvas_scene}.ts`),
  previewed via `scripts/preview_canvas.ts`. Supports `screenSpace` HUD planes,
  `stagePointToScreen`/`buildBoundedCamera25D`, bundled fonts, `--qa-only`, and
  multi-scene `--ref-qa`. Defaults to `1080p` (`DEFAULT_CANVAS_RESOLUTION`); SVG
  skills default to `4k` (`DEFAULT_RESOLUTION`), overridable via
  `--resolution`/`--res`.
- **Canvas performance (`fd128b6`)**: run `--concurrency 1` (default in
  `ledger-sketch-animation` and `canvas-webgl-2d` `SKILL.md`; avoids parallel
  SwiftShader CPU overheating). Resume 1080p renders with `--skip-existing`;
  `AGY_CANVAS_MAX_CORES` drives `taskset` pinning in `render_canvas_scene.ts`.
  Optimizations (WebGL2 YUV420p worker streaming,
  `--disable-accelerated-2d-canvas` in `webgl_browser.ts`,
  `{ willReadFrequently: true }` in `runtime.ts`, `LedgerGLRenderer` 512x288
  stain texture in `paper_gl.ts`, compositor fast paths) yield ~22-23 fps @
  1080p (3.8-4.5x) / ~50 fps @ 720p (4.1x) on ledger-sketch (3.2-4.0x less CPU),
  7.4 fps @ 1080p on `showcase-01` (1.76x, 2.0x less CPU), MAE 1.69-4.70/255.
- **Shared arm/hand primitives (`tests/graphic-novel.test.ts`)**: graphic-novel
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
- **Studio V2 Pipeline**:
  - `scripts/scene_dsl.ts`: `studioV2: true` shorthand enables brisk walk
    clamping (`speedPxPerSec`, ~108 px/s, ~1.7-1.8 steps/s), phrase cuts,
    J-cuts, head-based close-ups, and real OTS framing.
  - `scripts/acting.ts` & `scripts/foley.ts`: joint-space gesture transitions,
    auto-blink, gaze tracking, prosody acting, rotational smear/ratchet, and
    stride-locked 48 kHz mono footstep synthesis with stereo pan.
  - `scripts/svg_worker.ts` & `scripts/render_scene.ts`: premultiplied DOF plate
    caching/compositing, 24 fps QA proxy output, and auto-foley. `defineScene`
    defaults tight-shot separation to a fast atmospheric veil (`dofBlur`
    opt-in).
  - Lighting polish: `renderCharacterRimAccent` uses soft radial backlight
    auras; `renderPracticalLightsFront` uses soft radial gradients (no hard core
    circles).

## Audio, Voices & TTS

- **Voices & cues (`voices.json`, `scripts/tts_synth.py`)**: reuse `voice_id`
  across parts/sequels (`dcc-floor-1`/`2` share Carl `voice_8urr55rgh9zf` and
  Donut `voice_zs11a9t2v6o6`; `chamber-of-secrets` aged children with new IDs).
  Keep `script.json` `line.style` (`tts_synth.py`, `audio_synth.py`,
  `subtitles.ts`) to 0-5 word vocal cues (no blocking, traits, or prepended
  `default_style`) for `gemini-3.8-flash-tts`; anchor non-US accents
  (`"British, ..."`) on emotional/quiet/urgent beats; prefer low-register cues
  over `shouting`/`yell`/`roaring`/`startled` on deep voices; preserve canonical
  `line.text` where tests assert it.
- **Per-speaker tuning & V2 timing (`scripts/tts_synth.py`)**: per-speaker
  `style_anchor` composition (legacy cache hashes unchanged when unset; used by
  `dcc-floor-1-v2`, `dcc-floor-1-v3`, `dcc-floor-2-v2`, `dcc-floor-3`,
  `dcc-floor-4`), optional per-profile `temperature`, and per-line active-RMS
  loudness leveling. V2 timing adds `lipsync: "v2"` de-chatter, `overlap_sec`
  mixing, non-destructive internal pause compression (`max_internal_pause_sec`
  0.22/0.13), and adaptive speech-rate equalization (`target_wps: 2.85`, cap
  `1.28`).
- **Voice Design provisioning, scaling & pruning (`scripts/manage_voices.py`)**:
  - Use prebuilt voices for minor roles; tag recurring chars `"scope": "series"`
    in `voices.json` and retire project-specific custom voices afterwards.
  - `tts_synth.py` accepts extended prebuilt IDs (`^[a-z0-9]+(?:-[a-z0-9]+)+$`)
    plus 30 classics, enforces strict Voice Design provisioning (requires
    `--allow-prebuilt-fallback`), skips `/v1beta/interactions` via
    `is_active_designed_voice()` when `"voice_retired": true` (prebuilt
    fallback), defers `create_designed_voice()` past `.cache_manifest.json`
    checks, catches HTTP 429 `RESOURCE_EXHAUSTED` (200-voice cap) to fall back
    to prebuilt, and never auto-deletes voices.
  - Acoustic fingerprinting (stdlib, cached in gitignored
    `scripts/.voice_ref_cache.json`) drives automatic outlier retries
    (`--consistency-retries`, default 2; softens punctuation/ALL-CAPS on retry 2
    while preserving verbatim timeline/SRT text).
  - `manage_voices.py` offers `catalog` (2,150 cached in gitignored
    `scripts/.voices_catalog_cache.json`), `audit`, and `prune` (`--project`,
    `--sync-retired`, `--apply`, `--orphans`, `--ids`); preserves
    `voice_id`/`voice_prompt`, series-scoped and active refs, and deletes
    orphaned API voices only with explicit `--orphans`/`--ids`.
- **Audio synthesis & mixing (`scripts/audio_synth.py`, `scripts/audio_mix.ts`,
  `tests/pipeline.test.ts`)**: `hearth_crackle` fallback (`09c3446`) for
  `fire`/`hearth`/`crackle` names uses ~3/s smoothed pops (replacing ~35/s
  single-sample impulses); delete cached
  `projects/<project>/assets/audio/synth/hearth_crackle.wav` to regenerate.
  `mixMovieAudio` renders spans at natural duration, positions tracks via
  `combineWavTracks` (`adelay` + `apad`/`atrim`) on 4 buses
  (dialogue/ambience/music/SFX), and deletes span temps per finished
  `master_*.wav` (avoids `O(N^2)` disk growth). `renderSpanWav` loops short cues
  via `buildLoopedConformFilter` (`O(1)` `qsin` crossfade tile; `aloop`
  fallback). `runFfmpeg` spills `-filter_complex` >32 KiB to temp files (avoids
  Linux `E2BIG`).

## QA, Kinematics & Auditing

- **Kinematics (`scripts/{kinematics,audit,audit_project}.ts`)**:
  `computeStepSpanPx` and signed `worldX` in `computeStridePhase` drive toe-off
  flex and heel-strike cushion; `auditSceneWalkCycles` flags moonwalking, rigid
  sliding (`isGroundedNonWalk`), `walkPhase` snaps, and walk-in-place pre-QA.
- **`scene-audit`** (explicit `PASS`/`FAIL` per target; no `N/A` or sampling):
  - **Gate 1 (Assets)**: visual/stride checks on every `*_sheet.png` plus
    `auditPoseConnectivity` (`scripts/render_asset.ts`, flood-fill + `1px`
    erosion) requiring single-component silhouettes (no detached limbs or `<3px`
    pinched joints).
  - **Gate 2 (Scenes)**: `qa_sheet.png` + `qa_proxy.mp4` visual/audio audit on
    every new/edited scene (incl. stationary dialogue): moonwalking, sliding,
    facing-vs-travel, `>12s` static holds (DCC caps `<= 8s`), HUD/sign
clearance,
    occlusion, cut-masked transfers, lip-sync, audio quality, and downscaled HUD
    legibility.
  - **Gate 3 (Publish)**: stitched 4K `output/movie.mkv` and standalone 1080p
    part/chapter exports.
- **Delegation**: run each gate's read-only `research` subagent on `flash` once
  with only rendered outputs and `script.json`/`soundtrack.json`; reuse via
  `send_message` with updated paths only (distinct from `self-review-commit`,
  which audits git diffs via `self`).
- **Pre-review audit (`scripts/audit_project.ts`, `tests/audit-project.test.ts`,
  `scripts/manage_voices.py`)**: validates `script.json` vs `voices.json`,
  `soundtrack.json`, beat IDs, `dissolve` overlaps, and `audio_synth.py` specs;
  probes `scene.mkv`/`output/movie.mkv` streams, subtitles, durations, stems,
  `chapterCount`, covers, and embedded MKV metadata; FFmpeg `volumedetect` flags
  silence, clipping, res mismatches, stale `movie.mkv`, missing/empty
  thumbnails, missing/mismatched chapters, and `>6 dB` loudness jumps. Also
  warns on `fallback:` cache entries, unprovisioned `voice_prompt` speakers with
  cached audio, whispering/deep-voice pitch triggers, unanchored accented
  voices, and cross-project conflicts/downgrades (`series_downgrades`).

## Dungeon Crawler Carl Movies

- **Scope & ordering**: 60-120 min 4K `graphic-novel-animation` movies under
  `projects/dcc-floor-*/parts.json`, sorted by `(starting_floor, version)`
  (unsuffixed = `v1`, `-v2` after): `dcc-floor-1` (ex `dungeon-crawler-carl`),
  `2`-`5`, `6-7`, `8`, `9` (through *This Inevitable Ruin*), and Book 8
  `dcc-floor-10-11` (short companion floors; possibly `4-5`). Floors 1-2 v1 (and
  early 3) had canon errors; v2+ and later floors are EPUB-grounded via
  `proposal/{overview,part-XX}.md` (show-don't-tell, selective Carl V.O.,
  comedic System AI/HUD, floor boundaries, continuity, paraphrased R-rated
  dialogue to avoid recitation blocks).
- **`dcc-movie-generator` sidecar**: advances active floor one part/run via
  `parts.json` (auto-advancing on completion) through 720p-first Gate 1/2,
  `audit_project.ts`, `bun test`, and `self-review-commit`; promotes new scenes
  to 4K, stitches 4K movie + 1080p part MKV, runs Gate 3, pushes to `main`, and
  notifies Slack.
- **Tests**: `tests/dcc-floor-1.test.ts` (`renderPreview()` smoke; 32+ scene
  suites need extended timeouts), `tests/dcc-proposals.test.ts` (Floors 2-9
  continuity/formatting), and `test_dcc_movie_generator.py`.
- **Canon & assets**:
  - `dcc-floor-1` opens with `carl.ts`, `princess-donut.ts`,
    `seattle-collapse.ts`, `title-card-stage.ts`, `01-the-collapse`,
    `02-title-card`; `dungeon-corridor.ts` has fixed flagstones (translate
    horizontally, no in-place walks). No neon blue rim stripes on Carl/Donut;
all
    Seattle collapse buildings destroyed.
  - Carl: worn bare-chested dark leather jacket, heart boxers, toggleable
    `pink_crocs`/`left_croc_only`/`barefoot`. Donut: plush tortoiseshell Persian
    fur, `variant: 'sapient'` visemes, Enchanted Tiara continuity,
    `shoulder_perch` on Carl's outer left shoulder (clear of face).
  - Carry-overs: `dcc-floor-2` uses barefoot desperado Carl (`sylph_buffed`),
    `armored_skirt` Donut, Bugaboo Mordecai, juvenile Mongo (`mongoStepSpanPx`);
    `dcc-floor-3` reuses Floor 2 v2 rigs (Carl, Donut, Odette, Zev) and
    `voice_id`s.
  - Rigs/SVG: valid mood literals (`'smirk'`, not `'smug'`; `'grim'` seals
    Carl's mouth on V.O. beats); unique `idPrefix`-scoped SVG IDs in
    `renderGraphicAtmosphere`.
  - Mantaur thumbnail prompts must specify `standing upright on TWO muscular
    human legs with NO horse body, NO centaur hindquarters, NO tail` (canon: two
    pairs of arms, one pair of human legs).
- **Shared-set compatibility**: gate later-part layout/coordinate upgrades
  (e.g., `incubus-guildhall.ts`) behind optional flags (e.g., `showFireplace ?
  298 : 316`) so completed parts stay pixel-identical.

## Ledger Sketch & Mural Projects

- **Skill, script & audio**: `ledger-sketch-animation`
  (`.agents/skills/ledger-sketch-animation/`) uses hand-drawn line/ink/color
  reveals varying order, pattern, and timing without consecutive repeats, plus
  continuous intro audio fading hook music under the signature tune.
  `build_project.ts` bounds: `1,500-4,500` words (`8-25 min`, max 26 with
  intro/outro; lowered from `2,700-5,400` / `15-30 min`) to prevent padding.
  Re-running `build_project.ts init` resets scene script edits; restore manual
  TTS line-split fixes (e.g., preventing splits on `St. Mungo's`) before
  re-rendering.
- **Concept art & prompts**: `concept_art.ts` exports `InlineImage`,
  `inlinePng`, `generateImage`, centralizes `DEFAULT_IMAGE_MODEL` (e.g.,
  `nano-banana-3`, tracked by `model-updater`), and generates 16:9
  `concept/thumbnail.png`. Unique panels (distinct subjects/scales/angles; refs
  restricted to recurring characters) use `REF_CONTINUITY_CLAUSE` in `style.ts`
  and locked `CONCEPT_PROMPT_TEMPLATE` prefix. Beat-splitting guidance
  (`SKILL.md`, `build_project.ts`) can still yield repetitive same-shot
  micro-steps.
- **Choreography (`choreography.ts`, `ceef507`)**: deterministic
  `planChoreography(candidates, seed)` mixes formats (`standard` 4:3, `wide`
  16:9 `pan-scroll`, `tall` 3:4 `tilt-scroll`, 3-object 1:1 `spot` clusters on
  3-panel `evidence` beats) and camera variety (`macro-pullback`, `diptych`,
  `line-reframe`, `callbackTo` glances) with budgets, cooldowns, and legacy
  `mural.json`/`prompts.json` compatibility.
- **Mural layout (`mural.ts`, `06e16b4`)**: seeded bounded organic walk in 16:9
  box (`areaFactor: 1.5`, `stepMin`/`stepMax`: `0.72`-`1.05`,
  `neighborOverlap: 0.06`, `maxOverlapNeighbor: 0.14`,
  `maxOverlapOther: 0.08`): `<=7` panels cluster right of left title; `>7`
  surround centered title. Removed overlays: tracing-vellum, unlabeled stick
  diagrams, red-ink annotations, arrows/threads, dashed callback/outro
  threadlines, per-illustration captions (kept in `mural.json` for QA), and
  `'Theory:'` prefixes (`cleanTitle()`). Commit text-only theory artifacts;
  gitignore generated media.

## Blender 3D Engine & Remote Rendering

- **Architecture**: opt-in `blender-3d-animation` (`314a5bc`, `e4fd58b`) is a
  3rd engine beside SVG and Canvas 2D + raw WebGL2 (no Three.js); all share
  `tts_synth.py`, `audio_synth.py`, `timeline.json`, `audio_mix.ts`,
  `subtitles.ts`, `stitch_movie.ts`, and `audit_project.ts`.
- **Local scripts**:
  - `scripts/blender_env.sh` installs Python 3.13, `bpy` 5.3.1, numpy, pillow,
    and 18 X11/OpenGL `.deb` libs into gitignored `.blender-env/` via
    `UV_PYTHON_INSTALL_DIR=.blender-env/python`.
  - `scripts/blender_kit.py`: `bmesh`-only geometry/instancing,
    armature/skinning/shape-keys, procedural PBR + `cel_bands`/`waterline_z`,
    and `configure_cycles_device()` (`auto` OPTIX->CUDA->CPU, `optix`, `cuda`,
    thermally capped `cpu` + GPU OIDN); pure math importable without `bpy`.
  - `scripts/blender_worker.py`: loads `SHOTS` or `setup_scene(ctx)`; supports
    `benchmark`, `qa-sheet`, resumable `render`, `encode-pipe` (PIL/NumPy
    Lanczos upscale, UnsharpMask, split-tone), `--device`, `--frames`, and
    `--grade-out-dir`.
- **Remote GPU queue**: `renderer/{Dockerfile,server.py}` builds
  `jklinker/animation-generator-renderer:latest` (1.44 GB,
  `python:3.13-slim-bookworm`) with stdlib HTTP queue (`GET /health`,
  `POST /jobs`, `GET /jobs/<id>`, `GET /jobs/<id>/result.tar`,
  `DELETE /jobs/<id>`), optional `RENDERER_API_KEY` Bearer auth, `nvidia-smi`
  gate (`MIN_FREE_VRAM_MIB=512`), safe tar extraction, and TTL pruning.
  `scripts/blender_remote.sh` and `scripts/render_blender_scene.ts --aibox` run
  ephemeral SSH renders on `unraid-aibox` (`root@192.168.1.57:18090`, RTX PRO
  4000 Blackwell) with 48-hex Bearer token in `0600` temp `--env-file` (deleted
  post-run), OptiX cache `/mnt/u2-pool/ai/blender-renderer/cache:/cache`,
  SIGINT/SIGTERM handling, and `finally` teardown. `runRemoteJob` streams
  `result.tar` via `pipeline(Readable.fromWeb(...))` to avoid OOM.
- **Standalone 3D & sprite experiments**:
  - `projects/dcc-floor-1-v3/`: isolated `blender-3d-animation` setup (shared
    skills/engine/`resources/` untouched); orphaned 2D `scene.canvas.ts` in
    `_legacy_2d/scenes/`; local `.gitignore` excludes `_cache_cc0/`,
    `_legacy_2d/`, `assets/{models,props_glb,textures,sheets}/`.
`hud_overlay.py`
    and `dungeon_sets.py` resolve fonts for local and `aibox` bundles. Tested by
    `tests/dcc-floor-1-v3.test.ts` and listed in `tests/dcc-proposals.test.ts`.
  - `projects/dcc-opening-3d`: `01-seattle-collapse` + `02-title-card` -> 1080p
    24fps HEVC `output/movie.mkv` (`.srt` + `thumbnail.png`), `bmesh` modules
    (`{carl,donut,mrs_parsons,seattle_street,dungeon_title,textures}.py`),
    `tests/dcc-opening-3d.test.ts`. Audit frames with parent/`flash` (not
    `flash_lite`).
  - `projects/low-water/`: 109.85s headless Cycles opening built without
    existing skills (`blender/{harbor,actors,interiors,shots}.py`,
    `make_{score,sfx,mix}.py`, `finish.py`, `tests/low-water.test.ts`); PIL
    bloom/grain/sharpen/split-tone + 1080p titles -> H.264 BT.709 MKV (48 kHz
    AAC, `.srt`). Resolve font paths relative to `__file__`; share collision
    constants (e.g., `HAWSER_HIT`) with tests.
  - `projects/dcc-opening-cinema/` (`a32487e`): from-scratch 2D painterly plates
    (6) + chroma-keyed sprites (10) via `src/{chroma,vfx,post,shots}.js`,
    `index.html`, `render.ts` (Puppeteer), `mux.ts` (1080p 24fps H.264 High CRF
    16, 48 kHz AAC 256k, `.srt`, MKV chapters). Gitignores `preview/`,
    `.mux-tmp/`, `output/*.mkv`.

## Tooling, Workflow & Evaluated Alternatives

- **Status CLI & tests**: use `bun scripts/status.ts` (`--next`, `--check-md`,
  `--timeline`) instead of ad-hoc `python -c`. Full `bun test` runs can hit
  transient 5000ms timeouts in `tests/dcc-floor-3.test.ts`; re-running it
  standalone passes.
- **Render decoupling & telemetry**: decouple heavy 4K render, stitch, and
  notification steps from agent sessions to avoid 32-51 min idle cache loss;
  only re-stitch once all movie parts exist. Baseline HP/DCC runs (~116-125
  planner turns, 382-407 steps, 1.14M-1.49M uncached input, 36.1M-39.4M
  cache-read, 169K-241K output, 10-20 errors/part) exceeded the sidecar-auditor
  >350 step ceiling.
- **Rejected approaches**:
  - **Qwen-SVG**: no weights/SDK; browser-only CSS `@keyframes` (~4-5s clips
    losing rigs, kinematics, lip sync, headless 4K); CodeAudio MDCT is worse
than
    Gemini TTS + Lyria + stem-mix. `harry-potter-test` prototypes cut payload
    57.7% and elements 45.7%, but jumpy motion led to reverting.
  - **Procedural Three.js primitives** (`Sphere`/`Cylinder`/`CapsuleGeometry`):
    looked toy-like; prefer `canvas-webgl-2d` for character-driven narratives.
