---
topic: knowledge-base
category: project
tags: [project, knowledge-base]
updated_at: 2026-12-20T07:32:15.760606+00:00
compacted_at: 2026-12-20T07:32:15.760606+00:00
compacted_bullets: 17
compacted_chars: 3909
confidence: 0.95
---

# Project: Knowledge-Base

## Architecture & Git Tracking

- Generic 4-layer local knowledge base (`klinker41/knowledge-base` at
  `/workspace/knowledge-base`) using Markdown, JSON, SQLite FTS5, Python
  (`scripts/extract_epub.py`), and Bun/TypeScript (`src/`).
- Zero series-specific logic in `src/` or `scripts/`; each corpus uses
  `corpora/<corpus>/corpus.json` (`tag_rules`, `extract_options`).
- Git tracks compiled artifacts (`chapters`, `entities`, `timelines`,
  `open-loops`, `anomalies`, `graph`, `state`) and `compiled/covered.json`;
  `corpora/*/raw/`, `index.sqlite`, `tmp/`, and `scratch/` are gitignored.

## Ingestion & Extraction Pipeline

- Sequential CLI flow (`kb-ingest`): `init-corpus` -> `add-unit` ->
  `build-index` -> `compile_unit_workflow.py` (`batch_size: 3`,
  `concurrency: 6`, `flash` default workers via `args["model"]`,
  ~4-5 min/book) -> `merge-unit` -> Pro audit -> `validate`.
- Pro audit checks source-level alias/entity fixes, zero dropped
  `loop_updates`, n-gram prose leaks, and `state.json` validation stamps.
- `scripts/extract_epub.py` (`src/types.ts`, `src/corpus.ts`,
  `tests/extract_epub.test.ts` via `bun test`) supports NBSP-normalized
  headings, spelled-out/dash-wrapped English chapter numbers, play/screenplay
  headers (`Act N`, `Scene M`/`N`), `Foreword`/`Introduction` items,
  `--start-pattern`/`start_patterns`, Roman-numeral parts, NCX TOC fallback for
  image-only headers, Calibre `_split_` continuation merging, image-only
  back-matter termination, and trailing preview cutoffs.

## Research, Podcast & Video Workflows

- Skills in `.agents/skills/`: `kb-ingest`, `kb-research`,
  `podcast-script-writer`, `theory-generator`.
- `find-clusters` (`src/graph.ts`) seeds from open/partial loops and
  unresolved anomalies (excluding covered IDs and units past `--max-unit`)
  with IDF-dampened entity expansion before LLM selection. `--ledger video`
  routes `mark-covered`, `list-covered`, and `find-clusters` to
  `covered-video.json`, separate from the podcast's `covered.json`.
- `podcast-script-writer` runs `bun run kb list-covered <corpus>`, Stage 3
  Adversarial Debunk Check once per premise, and Stage 5 Corpus Audit with the
  same verifier via `send_message` (sending only `edit_file` line patches)
  until LGTM (max 3 rounds).
- Stage 5 updates `covered.json` via `mark-covered` (`--loops`, `--anomalies`,
  `--entities`), then stages, commits
  (`-- corpora/<corpus>/compiled/covered.json`), and pushes to `origin/main`.
- `theory-generator` selects a random indexed corpus for evidence-audited
  15-30 min scripts (~180 wpm); video titles omit the `Theory:` prefix.
- Removed the `>5` consecutive verbatim words restriction from `kb-research`
  and `podcast-script-writer` to avoid wasted checks and rewrites on harmless
  titles/phrases.

## Indexed Corpora

EPUB sources live on `unraid-nas` (`192.168.1.95`) under
`/mnt/user/media/Books/`.

- `dungeon-crawler-carl`: 8-book seed corpus in Layer 1 FTS5 with stable
  citation IDs.
- `harry-potter`: 14 Wizarding World EPUBs from `J.K. Rowling` (7 core novels,
  companion books, Wizarding Archive, Cursed Child, Fantastic Beasts
  screenplays; 397 entries).
- `hunger-games`: 5-book ingested, Pro-audited corpus (141 entries, 496 entity
  dossiers, 436 loops, 325 anomalies, timelines).
- `apocalypse-parenting`: `corpus.json` from `Erin Ampersand/` with
  `extract_options` and `tag_rules` (`system_interface`, `alien_spectacle`,
  `monster_or_combat`, `recap_or_interlude`).
- `empyrean` (commit `2baf36b`): 4 units from `Rebecca Yarros/` (`unit-01`
  Fourth Wing, `unit-02` Iron Flame, `unit-03` Onyx Storm, `unit-04` Threshing
  Day); 190 entries, 27,269 FTS5 passages (694,641 words), 590 entities
  (7 canonical types), 498 loops (1,031/1,031 `loop_updates` bound),
  486 anomalies, 1,574 graph nodes / 5,665 edges, and timelines (`series.md`,
  `unit-01.md`–`unit-04.md`).
