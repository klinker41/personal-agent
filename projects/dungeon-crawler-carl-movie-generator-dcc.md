---
topic: dungeon-crawler-carl-movie-generator-dcc
category: project
tags: [project, dungeon-crawler-carl-movie-generator-dcc]
updated_at: 2026-12-04T07:40:13.383742+00:00
compacted_at: 2026-12-04T07:40:13.383742+00:00
confidence: 0.95
---

# Project: Dungeon Crawler Carl Movie Generator (DCC)

## Project Structure & Automation

- Floor adaptations live under
  `/workspace/animation-generator/projects/dcc-floor-*`, discovered via
  `parts.json` sorted numerically by starting floor (supporting grouped short
  floors like `dcc-floor-4-5`) while ignoring non-DCC projects
  (`philosophers-stone`, `chamber-of-secrets`).
- Each project organizes screenplays in `parts/<NN>-<slug>.md`, scene modules
  in `scenes/<NN>-<slug>/{scene.ts,script.json}`, voices in `voices.json`,
  Lyria cues in `soundtrack.json`, and tests in `tests/dcc-floor-*.test.ts`.
- Runs advance one part at a time and automatically progress to the next floor
  movie once the active floor finishes.
- Scheduled headless runs skip `update_steps` and `update_focus` tool calls to
  reduce overhead.

## Production & QA Pipeline

1. **720p Draft Validation**: Run Gate 1 asset sheet visual audits, render
   720p drafts, then validate via Gate 2 programmatic checks
   (`audit_project.ts`) and a parallel fresh `flash` visual/audio audit
   (`qa_sheet.png` and `qa_proxy.mp4`).
2. **Tests & Review**: Run `bun test` (`tests/dcc-floor-*.test.ts`) and pass
   `self-review-commit` (`LGTM`).
3. **4K Promotion & Delivery**: Render native 4K (`3840x2160`) scenes via
   `render_scene.ts --skip-existing --resolution 4k`, stitch the cumulative 4K
   `output/movie.mkv` (`stitch_movie.ts --resolution 4k`) and standalone
   1080p part MKV (`stitch_movie.ts --part <N> --resolution 1080p`), then run
   the Gate 3 publish audit.

## Floor Progress & Assets

### `dcc-floor-1` (Complete — 11/11 Parts, 60 Scenes)

- Completed Book 1 Floor 1 through Part 11 (*The Ball of Swine and the
  Stairs*, Ch. 25–27), producing a cumulative 60-scene 4K `output/movie.mkv`
  and standalone 1080p part MKVs, then auto-advanced to `dcc-floor-2`.
- Reusable assets, voices, and cues:
  - Part 7 (*War Criminal*, Ch. 16–18, Scenes 33–38):
    `assets/characters/goblin-chieftain.ts`, `assets/props/pus-cart.ts`
    (including shared `renderBoxOfEvil`), `assets/sets/chieftain-bunker.ts`;
    Lyria cues `bomb_countdown_dread`, `war_criminal_aftermath`.
  - Part 11: Yolanda Martinez's designed voice (`voice_pgowtbxu8t7e`) in
    `dcc-floor-1/voices.json`; modular assets `ball-of-swine.ts`,
    `redoubt-speedbump.ts`, `ball-of-swine-maze.ts`, and
    `floor-two-stairwell.ts`; cues `porkchop_express_boss` and
    `stairwell_descent_triumph`.

### `dcc-floor-2` (In Progress — 5/11 Parts Complete)

- Located at `/workspace/animation-generator/projects/dcc-floor-2` (11-part
  adaptation starting at Book 1 Ch. 28–29; tracked in
  `tests/dcc-floor-2.test.ts`).
- Completed through Part 5 (`05-kobold-training-grounds`, Book Ch. 35–36,
  Scenes 22–26). Next: Part 6 (*Ralph the Gerbil Pit-Fighter*).
- **Voice Continuity**: `voices.json` carries forward Floor 1 `voice_id`s for
  Carl, Princess Donut, System AI, Mordecai, Brandon, Yolanda, Elle,
  `frank_q`, and `maggie_my`.
- **Character Rigs & Reusable Assets**:
  - Returning defaults: barefoot desperado Carl (`assets/characters/carl.ts`,
    including the `sylph_buffed` / `sylphPedicureGlow` luminous armored
    barefoot variant plus broomstick and `sylph_buffer` props) and
    `armored_skirt` Princess Donut.
  - New rigs: Bugaboo Mordecai and baby velociraptor Mongo
    (`assets/characters/mongo.ts`, upgraded with a `juvenile` growth stage
    and `mongoStepSpanPx` stride-span synchronization helper).
  - Sets & props: `assets/sets/floor-two-safe-room.ts`,
    `assets/props/sylph-pedicure-kit.ts`, plus Part 5 modules
    `kobold-handlers.ts`, `danger-dingos.ts`, `jug-o-boom.ts`, and 4-mode
    `kobold-kennels.ts`.
- **Soundtrack Cues (`soundtrack.json`, Lyria 3.5)**:
  - Part 4: `pk_ambush_tension`, `borant_lockdown_sting`,
    `rev_up_maze_aftermath`.
  - Part 5: `pet_biscuit_madness`, `kennel_chaos_thrash`,
    `kennel_barks_echo`, `kennel_riot_ambience`.

## Scene Implementation Rules (`dcc-floor-2`)

- Character mood literals must use valid enum values such as `'smirk'` (not
  `'smug'`) and `'grim'` (used to seal Carl's mouth on V.O. beats).
- `renderGraphicAtmosphere` helpers require unique `idPrefix`-scoped SVG IDs
  (`${idPrefix}_vignette`, `${idPrefix}_hatch_light`).
