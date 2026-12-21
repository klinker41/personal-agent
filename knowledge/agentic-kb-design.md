---
topic: agentic-kb-design
category: knowledge
tags: [knowledge, agentic-kb-design]
updated_at: 2026-12-21T07:01:23.421246+00:00
confidence: 0.95
---

# Knowledge: Agentic-Kb-Design

- For model-agnostic creative ideation and fact-checking over large static book
corpora, pair one-time offline 4-layer compilation (Markdown + JSON + SQLite
FTS5 with stable citation IDs) with a staged narrow-context pipeline to avoid
vanilla RAG's ideation blind spot and long-context multi-hop degradation.
- In iterative subagent verification loops, patch flagged issues surgically with
edit_file and send only the patched lines back to the same verifier subagent via
send_message (capped at ~3 rounds) to avoid expensive full-document re-reads and
redundant searches.

- In EPUB extractors handling plays or screenplays, guard short-section divider
heuristics (e.g., <30-word part/sub dividers) against narrative scene headers
(ACT ..., SCENE ...) so brief scenes are not swallowed as dividers, and align
dash character classes ([-–—]) across chapter and scene header parsers.

- Anchor corpus tag_rules regexes with `\b(?:...)\b` to prevent false-positive
substring matches (e.g. `ping` in `stopping`, `log` in `logic`, `media` in
`immediately`, `ART` in `start`/`part`), avoid bare common words (e.g. `Three`),
and deduplicate alternatives across rules.
- When regex rule evaluation defaults to case-insensitive (`rule.flags || 'i'`),
isolate acronym or proper-noun patterns into a separate rule with `"flags": "u"`
for case-sensitive matching.
