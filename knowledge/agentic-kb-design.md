---
topic: agentic-kb-design
category: knowledge
tags: [knowledge, agentic-kb-design]
updated_at: 2026-12-16T07:02:07.071924+00:00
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
