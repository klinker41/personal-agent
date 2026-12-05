---
topic: git-fork-upstream-sync
category: knowledge
tags: [knowledge, git-fork-upstream-sync]
updated_at: 2026-12-05T07:03:57.521088+00:00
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
