---
topic: knowledge-base
category: project
tags: [project, knowledge-base]
updated_at: 2026-12-21T07:34:53.927959+00:00
compacted_at: 2026-12-21T07:34:53.927959+00:00
compacted_bullets: 22
compacted_chars: 5354
confidence: 0.95
---

# Project: Knowledge-Base

## Architecture & Git Tracking

- Generic 4-layer local knowledge base (`klinker41/knowledge-base` at
  `/workspace/knowledge-base`) using Markdown, JSON, SQLite FTS5, Python
  (`scripts/extract_epub.py`), and Bun/TypeScript (`src/`).
- Zero series-specific logic in `src/` or `scripts/`; each corpus uses
  `corpora/<slug>/corpus.json` (`tag_rules`, `extract_options`).
- `src/indexDb.ts` evaluates `tag_rules` regexes with `rule.flags || 'i'`;
  split case-sensitive rules with explicit `"flags": "u"`.
- Compiled layout under `corpora/<slug>/`: `corpus.json`,
  `compiled/chapters/unit-XX/*.json`, `compiled/entities/*.json`,
  `compiled/timelines/{series,unit-XX}.md`, and
  `compiled/{state,covered,open-loops,anomalies,graph}.json`.
- Git tracks compiled artifacts and `compiled/covered.json`;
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
  headings, spelled-out/dash-wrapped English chapter numbers, English-word
  `book|act|volume` dividers, strict Roman-numeral chapters (`1-999`) and
  parts, play/screenplay headers (`Act N`, `Scene M`/`N`),
  `Foreword`/`Introduction` items, `--start-pattern`/`start_patterns`, NCX
  TOC/chapter-title fallback (incl. image-only headers), Calibre `_split_`
  continuation merging, image-only back-matter termination, and trailing
  preview cutoffs.

## Research, Podcast & Video Workflows

- Skills in `.agents/skills/`: `kb-ingest`, `kb-research`,
  `podcast-script-writer`, `theory-generator`.
- `find-clusters` (`src/graph.ts`) seeds from open/partial loops and
  unresolved anomalies (excluding covered IDs and units past `--max-unit`)
  with IDF-dampened entity expansion before LLM selection. `--ledger video`
  routes `mark-covered`, `list-covered`, and `find-clusters` to
  `covered-video.json`, separate from the podcast's `covered.json`.
- `podcast-script-writer` runs `bun run kb list-covered <corpus>`, Stage 3
  Adversarial Debunk Check once per premise, and Stage 5 Corpus Audit with
  the same verifier via `send_message` (`edit_file` line patches only)
  until LGTM (max 3 rounds). It uses lightweight thesis guardrails (<=25-word
  falsifiable hypothesis stated early, tangents tethered and verified)
  without rigid essay beats to preserve natural two-host flow.
- Stage 5 updates `covered.json` via `mark-covered` (`--loops`,
  `--anomalies`, `--entities`), commits
  (`-- corpora/<corpus>/compiled/covered.json`), and pushes to `origin/main`.
- `theory-generator` selects a random indexed corpus for evidence-audited
  15-30 min scripts (~180 wpm); video titles omit the `Theory:` prefix. It
  enforces a thesis-first essay structure (<=25-word falsifiable hypothesis,
  hook `b01` ~250-320 words stating the thesis in the first half with a
  roadmap, 4-9 signposted evidence beats and 1-2 steelmanned counter beats
  at 360-540 words each, and a ~350-450 word verdict).
- Removed the `>5` consecutive verbatim words restriction from `kb-research`
  and `podcast-script-writer` to avoid wasted checks and rewrites on
  harmless titles/phrases.

## Indexed Corpora

EPUB sources live on `unraid-nas` (`192.168.1.95`) under
`/mnt/user/media/Books/` (accessible via SSH).

- `dungeon-crawler-carl`: 8-book seed corpus in Layer 1 FTS5 with stable
  citation IDs.
- `harry-potter`: 14 Wizarding World EPUBs (`J.K. Rowling/`: 7 core novels,
  companions, Wizarding Archive, Cursed Child, Fantastic Beasts
  screenplays; 397 entries).
- `hunger-games`: 5-book Pro-audited corpus (141 entries, 496 entities,
  436 loops, 325 anomalies, timelines).
- `apocalypse-parenting`: `corpus.json` (`Erin Ampersand/`) with
  `extract_options` and `tag_rules` (`system_interface`, `alien_spectacle`,
  `monster_or_combat`, `recap_or_interlude`).
- `empyrean` (`2baf36b`): 4 units (`Rebecca Yarros/`: Fourth Wing, Iron
  Flame, Onyx Storm, Threshing Day); 190 entries, 27,269 FTS5 passages
  (694,641 words), 590 entities (7 canonical types), 498 loops (1,031/1,031
  `loop_updates` bound), 486 anomalies, 1,574 graph nodes / 5,665 edges,
  timelines (`series.md`, `unit-01.md`-`unit-04.md`).
- `inheritance-cycle` (`b9c7396`): 5 books (Eragon, Eldest, Brisingr,
  Inheritance, Murtagh), Pro-audited; 323 entries, 29,377 passages
  (1,100,164 words), 795 entities, 945 loops (332 resolved, 137 partial,
  476 open), 633 anomalies, 2,373 graph nodes / 8,983 edges.
- `murderbot-diaries`: 11 units (`Martha Wells/`: 8 novels, 3 headerless
  short stories using `extract_options.start_patterns`).
- `lord-of-the-rings` (`54ad6c1`): 4 units (Hobbit, Fellowship, Two Towers,
  Return of the King incl. Appendices A-F); 88 entries, 12,259 FTS5 passages
  (619,243 words), 741 canonical entities, 442 loops, 299 anomalies, 1,482
  graph nodes / 4,955 edges, custom Middle-earth `tag_rules`.
