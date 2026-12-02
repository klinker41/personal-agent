---
topic: daily-harry-potter-movie-generator-philo
category: project
tags: [project, daily-harry-potter-movie-generator-philo]
updated_at: 2026-12-02T07:08:30.739750+00:00
confidence: 0.95
---

# Project: Daily-Harry-Potter-Movie-Generator-Philo

- Completed Chapter 15 (The Forbidden Forest) with 6 new scenes and pushed
commit 88c1a0e to main.

- Completed Harry Potter and the Philosopher's Stone
(projects/philosophers-stone) at 17/17 chapters and 103 total scenes (concluding
with Chapter 17: The Man with Two Faces, scenes 98-quirrell-and-the-mirror
through 103-home-for-the-summer, stitched into output/movie.mkv), allowing
future runs to advance to the next movie in the 7-book lineup.
- Multi-movie progress tracking inspects git-committed chapters.json manifests
exclusively across the ordered 7-book Harry Potter lineup under
/workspace/animation-generator/projects/<movie-slug>/chapters.json, ignoring
non-Harry-Potter projects (such as dcc-floor-* or graphic-novel-animation
projects).

- Tracks multi-movie progress across the ordered 7-book Harry Potter lineup
exclusively via git-committed `chapters.json` manifests under
`/workspace/animation-generator/projects/<movie-slug>`, automatically advancing
to the next movie upon completion and ignoring non-Harry-Potter projects (e.g.,
`dcc-floor-1`).
- Runs a staged QA pipeline before expensive renders: Gate 1 preview-sheet asset
audit, fast `720p` scene renders with Gate 2 QA (`audit_project.ts`,
`qa_sheet.png` contact sheets, and a `flash` visual/audio auditor subagent),
`bun test`, and `self-review-commit` (`LGTM`), followed by native 4K
(`3840x2160`) scene renders, cumulative 4K `output/movie.mkv` stitching,
standalone `1080p` chapter MKV export, and Gate 3 publish audit.
- Scheduled headless runs skip `update_steps` and `update_focus` tool calls for
efficiency and conclude by committing and pushing to `main`, notifying the user
via Slack, and archiving the conversation.
- Movie projects such as `chamber-of-secrets` (18 chapters) structure UK
novel-faithful adaptations with `chapters/<NN>-<slug>.md`, `chapters.json`,
`voices.json`, `soundtrack.json`, `scenes/<NN>-<slug>/scene.ts`, and
`tests/<movie-slug>.test.ts` (including `auditBackgroundContinuity` checks).
