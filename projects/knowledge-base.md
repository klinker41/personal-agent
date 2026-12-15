---
topic: knowledge-base
category: project
tags: [project, knowledge-base]
updated_at: 2026-12-15T07:01:55.394263+00:00
confidence: 0.95
---

# Project: Knowledge-Base

- Series-agnostic ingestion engine (scripts/extract_epub.py,
scripts/compile_unit_workflow.py, src/) with CLI flow: init-corpus -> add-unit
-> build-index -> compile_unit_workflow.py (batch_size: 3, concurrency: 6) ->
merge-unit -> pro audit -> validate, configured per corpus via
corpora/<corpus>/corpus.json (tag_rules, extract_options).
- kb-ingest/SKILL.md runs units sequentially with a pro audit checklist covering
source-level alias/entity fixes, zero dropped loop_updates, n-gram prose-leak
checks, and state.json validation stamps.
- Deterministic topic ranking (find-clusters in src/graph.ts) seeds from
open/partial loops and unresolved anomalies (excluding covered.json IDs and
units past --max-unit) with IDF-dampened entity expansion before LLM selection.
- corpora/*/compiled/covered.json is gitignored as NAS-persisted runtime state
(alongside raw/ and index.sqlite); podcast-script-writer checks 'bun run kb
list-covered <corpus>' and updates it via 'mark-covered' with explicit --loops,
--anomalies, and --entities flags.

- Created generic 4-layer local knowledge base repo (klinker41/knowledge-base at
/workspace/knowledge-base) using Markdown, JSON, SQLite FTS5, a Python EPUB
extractor (scripts/extract_epub.py), and Bun/TypeScript engine modules in src/.
- Added three generic skills in .agents/skills/: kb-ingest, kb-research, and
podcast-script-writer; seeded with the 8-book dungeon-crawler-carl corpus
indexed in Layer 1 FTS5 with stable citation IDs.
- podcast-script-writer runs Stage 3 Adversarial Debunk Check once per premise
and loops Stage 5 Corpus Audit with the same verifier subagent via send_message
(sending only surgically patched lines from edit_file) until LGTM, capped at 3
rounds.
- Removed the >5 consecutive verbatim words restriction from kb-research and
podcast-script-writer skills to avoid wasted n-gram checks and full script
rewrites on harmless titles/phrases.
