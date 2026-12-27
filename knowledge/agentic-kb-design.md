---
topic: agentic-kb-design
category: knowledge
tags: [knowledge, agentic-kb-design]
updated_at: 2026-12-27T07:00:45.875345+00:00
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

- During `kb-ingest`, extraction workers on very long single entries (e.g.,
700–950 paragraph novellas) can silently truncate before the ending; verify
extracted paragraph ranges against raw entry lengths before merging to guarantee
full-length recall.
- When individual entries hit workflow content-safety prompt filters during
batch extraction, extract and save a tasteful paraphrased analysis manually with
verified citations to avoid gaps in the corpus.

- Split LLM auditor passes into separate Fact & Canon checking (Gate 1A) and a
Blind Skeptical Editor pass (Gate 1B) with an explicit `REJECT_PREMISE` exit
path; bundling them causes auditors to burn rounds on micro-facts and
rubber-stamp structurally weak or recap-heavy drafts via mechanical checklists.
