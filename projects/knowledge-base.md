---
topic: knowledge-base
category: project
tags: [project, knowledge-base]
updated_at: 2026-12-16T07:02:07.070210+00:00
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

- Enhanced scripts/extract_epub.py (plus src/types.ts and src/corpus.ts) with
corpus-agnostic support for NBSP-normalized headings, spelled-out/dash-wrapped
English chapter numbers, play/screenplay scene headers (Act N, Scene M / Scene
N), Foreword/Introduction front-story items, --start-pattern/start_patterns, and
trailing next-book preview cutoffs—keeping zero series-specific logic in src/ or
scripts/.
- Added the harry-potter corpus (corpora/harry-potter/corpus.json) covering 14
Wizarding World EPUBs from Unraid /mnt/user/media/Books/J.K. Rowling (7 core
novels, companion books, Wizarding Archive, Cursed Child, and Fantastic Beasts
screenplays; 397 entries).
