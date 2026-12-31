---
topic: git-fork-upstream-sync
category: knowledge
tags: [knowledge, git-fork-upstream-sync]
updated_at: 2026-12-31T07:01:00.562974+00:00
compacted_at: 2026-12-29T07:32:32.517703+00:00
compacted_bullets: 15
compacted_chars: 2701
confidence: 0.95
---

# Knowledge: Git-Fork-Upstream-Sync

## Safety Guards & Pre-Push Checks

- Before merging, abort and notify (without stashing or resetting) on a dirty
  working tree, non-default branch, or unpushed local commits
  (`git rev-list --count origin/<branch>..<branch> > 0`).
- After long verification suites (e.g., full Gradle builds/tests), re-check the
  working tree before committing or pushing; abort cleanly without resetting or
  mixing changes if unrelated concurrent edits appear.

## Sync Snapshots (Triage / LLMs)

- Avoid ambiguous labels like `ahead_count`; report `upstream_commits_count`
  alongside `local_unpushed_count`
  (`git rev-list --count origin/<branch>..<branch>`).
- Use three-dot merge-base diff syntax (`<branch>...upstream/<branch>`) so diff
  stats reflect only upstream changes since divergence.

## Conflict Resolution & Stripped Features

- Resolving modify/delete conflicts with `git rm -f` misses new files; also run
  `git diff --diff-filter=A --name-only "$PRE_MERGE_HEAD"` to detect and remove
  newly added upstream files under deleted feature paths.
- When auto-stripping non-English Android `res/values-*` directories, exclude
  `res/values-night/` to preserve dark-mode qualifiers.
- Scan source files for stale references to removed features, since git can
  auto-merge new hooks into unrelated files without raising a conflict.
- Watch for false rename auto-merges (e.g., `ic_login.xml` to `ic_ethernet.xml`)
  and restore fork-only files touched solely by removed upstream features.
- Keep minor upstream quirks verbatim in retained code rather than refactoring
  them, to keep future merges clean.

## Visual & Verification Checks

- Standard `git diff` shows only byte sizes for PNGs; extract reference images
  with `git show HEAD:<path>` to a temp file and visually inspect diffs before
  committing to avoid silently re-recording visual regressions.
- Verify merges with the full Gradle suite (`ktfmtCheck`, static checks,
  compilation, unit tests, lint, and screenshot tests) before pushing, and
  notify only on failure.
- If `:app:lintDebug` fails solely from newly merged upstream code or shifted
  signatures against `app/lint-baseline.xml`, refresh the lint baseline and
  re-run the full verification suite.

## `jellyfin-client` Specifics

- Discard conflicts and newly added files in removed paths or non-English
  `app/src/main/res/values-*/` (excluding `values-night/`) via `git rm -f`.
- Keep MPV/`LicensesScreen`-only files at `PRE_MERGE_HEAD`.
- Verify with `ktfmtCheck`, `checkCancellationRethrow`, `checkItemProjection`,
  `compileDebugKotlin`, `testDebugUnitTest`, `:app:lintDebug`, and
  `:app:testDebugScreenshotTestDefaultTestSuite`.

- When reverting auto-merged changes to removed features during a git merge, use
git checkout HEAD -- <path> instead of git checkout --ours -- <path> to reliably
restore pre-merge HEAD state.
- After reverting removed Room database migrations during a merge, remove any
stray schema JSON files (e.g., 99.json) that an earlier compile pass may have
generated.
