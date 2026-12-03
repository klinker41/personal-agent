---
topic: dungeon-crawler-carl-movie-generator-dcc
category: project
tags: [project, dungeon-crawler-carl-movie-generator-dcc]
updated_at: 2026-12-03T07:03:36.961094+00:00
confidence: 0.95
---

# Project: Dungeon-Crawler-Carl-Movie-Generator-Dcc

- Completed Part 2 (Mordecai and Boom!, Book 1 Ch. 3-4) and Part 3 (The Royal
Court of Princess Donut, Book 1 Ch. 5-6), adding scenes 07-16.

- Projects under `/workspace/animation-generator/projects/dcc-floor-*`
(supporting grouped short floors such as `dcc-floor-4-5`) advance one part per
run, validating at 720p through Gate 1/2 QA, `audit_project.ts`, `bun test`, and
`self-review-commit` (`LGTM`) before rendering native 4K scenes, the cumulative
4K `output/movie.mkv`, and a standalone 1080p part MKV.
- Completed `dcc-floor-1` Part 7 ('War Criminal', Book 1 Ch. 16–18, Scenes
33–38; 7/11 Floor 1 parts complete), adding reusable Floor 1 assets
(`assets/characters/goblin-chieftain.ts`, `assets/props/pus-cart.ts` including
shared `renderBoxOfEvil`, `assets/sets/chieftain-bunker.ts`) and Lyria
soundtrack cues (`bomb_countdown_dread`, `war_criminal_aftermath`) in
`soundtrack.json`.

- Floor adaptations live under
`/workspace/animation-generator/projects/dcc-floor-*` sorted numerically by
starting floor (supporting grouped short floors like `dcc-floor-4-5`) and
advance automatically to the next floor movie once the active floor finishes.
- `dcc-floor-1` (Book 1, Floor 1) is complete across all 11/11 parts (60 scenes
total, ending with Part 11 *The Ball of Swine and the Stairs*, Book 1 Chapters
25–27), producing a cumulative 60-scene 4K `output/movie.mkv` and standalone
1080p part MKVs.
- Part 11 added Yolanda Martinez's designed voice (`voice_pgowtbxu8t7e`) in
`dcc-floor-1/voices.json`, soundtrack cues (`porkchop_express_boss`,
`stairwell_descent_triumph`) in `soundtrack.json`, and modular assets
(`ball-of-swine.ts`, `redoubt-speedbump.ts`, `ball-of-swine-maze.ts`,
`floor-two-stairwell.ts`).
