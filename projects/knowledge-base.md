---
topic: knowledge-base
category: project
tags: [project, knowledge-base]
updated_at: 2026-12-18T07:31:04.418342+00:00
compacted_at: 2026-12-18T07:31:04.418342+00:00
compacted_bullets: 14
compacted_chars: 3311
confidence: 0.95
---

# Project: Knowledge-Base

## Architecture & Git Tracking

- Generic 4-layer local knowledge base (`klinker41/knowledge-base` at
  `/workspace/knowledge-base`) using Markdown, JSON, SQLite FTS5, a Python EPUB
  extractor (`scripts/extract_epub.py`), and Bun/TypeScript modules in `src/`.
- Keeps zero series-specific logic in `src/` or `scripts/`; each corpus is
  configured via `corpora/<corpus>/corpus.json` (`tag_rules`,
  `extract_options`).
- Compiled corpus artifacts (`chapters`, `entities`, `timelines`, `open-loops`,
  `anomalies`, `graph`, `state`) and `corpora/*/compiled/covered.json` are
  tracked in Git; `corpora/*/raw/`, `index.sqlite`, `tmp/`, and `scratch/`
  remain gitignored.

## Ingestion & Extraction Pipeline

- Sequential per-unit CLI flow (`kb-ingest` skill): `init-corpus` ->
  `add-unit` -> `build-index` -> `compile_unit_workflow.py` (`batch_size: 3`,
  `concurrency: 6`, `flash` default workers configurable via `args["model"]`,
  ~4-5 min/book) -> `merge-unit` -> pro audit -> `validate`.
- Pro audit checklist verifies source-level alias/entity fixes, zero dropped
  `loop_updates`, n-gram prose-leak checks, and `state.json` validation stamps.
- `scripts/extract_epub.py` (with `src/types.ts`, `src/corpus.ts`, and
  `tests/extract_epub.test.ts` via `bun test`) supports NBSP-normalized
  headings, spelled-out/dash-wrapped English chapter numbers, play/screenplay
  headers (`Act N`, `Scene M` / `Scene N`), `Foreword`/`Introduction`
  front-story items, `--start-pattern`/`start_patterns`, Roman-numeral parts,
  NCX TOC fallback for image-only headers, Calibre `_split_` continuation
  merging, image-only back-matter termination, and trailing preview cutoffs.

## Research & Podcast Workflow

- Skills live in `.agents/skills/`: `kb-ingest`, `kb-research`, and
  `podcast-script-writer`.
- Deterministic topic ranking (`find-clusters` in `src/graph.ts`) seeds from
  open/partial loops and unresolved anomalies (excluding `covered.json` IDs and
  units past `--max-unit`) with IDF-dampened entity expansion before LLM
  selection.
- `podcast-script-writer` checks `bun run kb list-covered <corpus>`, runs
  Stage 3 Adversarial Debunk Check once per premise, and loops Stage 5 Corpus
  Audit with the same verifier subagent via `send_message` (sending only
  surgically patched lines from `edit_file`) until LGTM (max 3 rounds).
- Stage 5 updates `covered.json` via `mark-covered` (`--loops`, `--anomalies`,
  `--entities`), then immediately stages, commits (scoped via
  `-- corpora/<corpus>/compiled/covered.json`), and pushes it to `origin/main`.
- Removed the `>5` consecutive verbatim words restriction from `kb-research`
  and `podcast-script-writer` to avoid wasted n-gram checks and script rewrites
  on harmless titles/phrases.

## Indexed Corpora

- `dungeon-crawler-carl`: 8-book seed corpus indexed in Layer 1 FTS5 with
  stable citation IDs.
- `harry-potter`: `corpora/harry-potter/corpus.json` covering 14 Wizarding
  World EPUBs from Unraid `/mnt/user/media/Books/J.K. Rowling` (7 core novels,
  companion books, Wizarding Archive, Cursed Child, Fantastic Beasts
  screenplays; 397 entries).
- `hunger-games`: 5-book ingested and Pro-audited corpus under
  `corpora/hunger-games/` (141 entries, 496 entity dossiers, 436 loops, 325
  anomalies, and timelines).
