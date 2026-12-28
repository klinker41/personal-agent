---
topic: git-fork-upstream-sync
category: knowledge
tags: [knowledge, git-fork-upstream-sync]
updated_at: 2026-12-28T07:00:42.021905+00:00
confidence: 0.95
---

# Knowledge: Git-Fork-Upstream-Sync

- When stripping large features from a fork while keeping upstream/master merges
active, auto-resolving modify/delete conflicts with git rm -f only catches edits
to deleted files; run a post-merge check with `git diff --diff-filter=A
--name-only "$PRE_MERGE_HEAD"` to also detect and remove newly added upstream
files under deleted feature paths.
- When auto-stripping non-English Android res/values-* locale directories during
upstream merges, explicitly exclude `res/values-night/` so dark-mode resource
qualifiers are not accidentally removed.

- When generating upstream sync snapshots for automated triage or LLMs, avoid
ambiguous labels like `ahead_count`; report `upstream_commits_count` alongside
`local_unpushed_count` (`git rev-list --count
origin/<branch>..<branch>`) and use three-dot merge-base diff syntax (`<branch>...upstream/<branch>
`) so diff stats reflect only upstream changes since divergence.

- When running automated upstream syncs with long verification suites (e.g.,
full Gradle builds/tests), re-check the working tree before committing or
pushing in case another session or user introduces concurrent edits; abort
cleanly without resetting or mixing changes if unrelated modifications appear.

- Standard `git diff` only shows byte sizes for binary screenshot updates, so
upstream visual regressions can slip in if reference PNGs are blindly
re-recorded; extract `HEAD` images with `git show HEAD:<path>` to a temp file
and visually inspect diffs before committing.

- In automated upstream fork syncs, guard against dirty working trees,
non-default branches, and unpushed local commits (`git rev-list --count
origin/<branch>..<branch> > 0`) before merging; notify and abort without
stashing or resetting.

- Watch for false git rename auto-merges during upstream syncs (e.g.,
ic_login.xml falsely auto-merged as a rename to ic_ethernet.xml) and verify
fork-only files touched solely by removed upstream features are restored.
- Verify upstream merges with the full Gradle suite (`ktfmtCheck`, static
checks, compilation, unit tests, lint, and screenshot tests) before pushing, and
only notify on failure.

- After resolving modify/delete conflicts and removing newly added upstream
files inside deleted paths, scan source files for stale references to removed
features because git can auto-merge new hooks into unrelated files without
raising a conflict.
- When `:app:lintDebug` fails after an upstream merge solely due to newly merged
upstream code or shifted signatures against `app/lint-baseline.xml`, refresh the
lint baseline and re-run the full verification suite.

- During fork upstream sync reviews, prefer keeping minor upstream quirks
verbatim in retained code (rather than refactoring them) to preserve clean
future merges.
