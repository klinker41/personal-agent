---
topic: knowledge-base
category: project
tags: [project, knowledge-base]
updated_at: 2026-12-31T07:32:50.257898+00:00
compacted_at: 2026-12-31T07:32:50.257898+00:00
compacted_bullets: 26
compacted_chars: 7250
confidence: 0.95
---

# Project: Knowledge-Base

## Architecture & Git Tracking

- Generic 4-layer local knowledge base (`klinker41/knowledge-base` at
  `/workspace/knowledge-base`) using Markdown, JSON, SQLite FTS5, Python
  (`scripts/extract_epub.py`), and Bun/TypeScript (`src/`).
- Zero series-specific logic in `src/` or `scripts/`; each corpus configures
  `corpora/<slug>/corpus.json` (`tag_rules`, `extract_options`).
- `src/indexDb.ts` evaluates `tag_rules` regexes with `rule.flags || 'i'`;
  split case-sensitive rules with explicit `"flags": "u"`.
- Layout under `corpora/<slug>/`: `corpus.json`,
  `compiled/chapters/unit-XX/*.json`, `compiled/entities/*.json`,
  `compiled/timelines/{series,unit-XX}.md`, and
  `compiled/{state,covered,open-loops,anomalies,graph}.json`.
- Git tracks compiled artifacts and `compiled/covered.json`;
  `corpora/*/raw/`, `index.sqlite`, `tmp/`, and `scratch/` are gitignored.

## Ingestion & Extraction Pipeline

- Sequential CLI flow (`kb-ingest`): `init-corpus` -> `add-unit` ->
  `build-index` -> `compile_unit_workflow.py` (`batch_size: 3`,
  `concurrency: 6`, `flash` default workers via `args["model"]`, ~4-5
  min/book) -> `merge-unit` -> Pro audit -> `validate`.
- Pro audit checks source-level alias/entity fixes, zero dropped
  `loop_updates`, n-gram prose leaks, and `state.json` validation stamps.
- `scripts/extract_epub.py` (wired via `src/types.ts`, `src/corpus.ts`,
  `src/cli.ts`; tested in `tests/extract_epub.test.ts` and
  `tests/corpus.test.ts` via `bun test`) supports:
  - Options: `--start-pattern`/`start_patterns`,
    `--skip-pattern`/`skip_patterns`, per-unit
    `--named-chapters`/`named_chapters`, and `--no-front-story` for
    screenplays.
  - Headings: NBSP-normalized headings, spelled-out/dash-wrapped English
    numbers, English-word `book|act|volume` dividers, strict Roman-numeral
    chapters (`1-999`) and parts, screenplay headers (`Act N`,
    `Scene M`/`N`, numbered sluglines), `Foreword`/`Introduction`,
    `prelude`/`postlude`/`another epilogue`, and epilogue containers.
  - Guards: NCX TOC/chapter-title fallback (image-only headers,
    Arabic-dot/space titles with appendix guard), unlabeled `toc.xhtml`
    guard, Calibre `_split_` and unlabeled scene continuation merging
    (calling `pending_epigraph.clear()` on merge), inline/preceding
    epigraph preservation, anthology `nav_part` reset, caption-plate
    skipping, attributed sidebar filtering via `_is_attribution_pair`,
    image-only back-matter termination, and trailing preview cutoffs.

## Research, Podcast & Video Workflows

- Skills in `.agents/skills/`: `kb-ingest`, `kb-research`,
  `podcast-script-writer`, `theory-generator`. No `>5`-word verbatim
  restriction in `kb-research` or `podcast-script-writer`.
- Covered ledger & `find-clusters` (`src/graph.ts`): seeds from
  open/partial loops and unresolved anomalies (excluding covered IDs
  regardless of status and units past `--max-unit`) with IDF-dampened
  entity expansion. `CoveredStatus` is `'planned' | 'drafted' |
  'published' | 'rejected'` with optional `reason?: string` on
  `CoveredRecord` (`--reason` on `mark-covered`, shown in `list-covered`;
  `bddc7ce`). `--ledger video` routes `mark-covered`, `list-covered`, and
  `find-clusters` to `corpora/<corpus>/compiled/covered-video.json`.
- `podcast-script-writer`: runs `bun run kb list-covered <corpus>`, Stage
  3 Adversarial Debunk Check once per premise, and Stage 5 Corpus Audit
  with the same verifier via `send_message` (`edit_file` line patches
  only) until LGTM (max 3 rounds). Uses lightweight thesis guardrails
  (<=25-word falsifiable hypothesis stated early, tethered tangents) for
  natural two-host flow. Stage 5 updates `covered.json` via `mark-covered`
  (`--loops`, `--anomalies`, `--entities`), commits, and pushes to
  `origin/main`.
- `theory-generator`: targets `1,500-4,500` words (`8-25 min`, ~180 wpm);
  video titles omit the `Theory:` prefix. Enforces thesis-first essay
  structure: <=25-word falsifiable hypothesis, hook `b01` ~250-320 words
  (thesis in first half + roadmap), 3+ diagnostic clues, 4-9 signposted
  evidence beats (Claim -> Contrast -> Mechanism -> Link), 1-2 steelmanned
  counter beats (360-540 words each), and ~350-450 word verdict. Gate 1
  splits into 1A (Fact & Canon) and 1B (Blind Skeptical Editor with
  `REJECT_PREMISE` 2-pivot loop).
- `theory-video-generator` sidecar
  (`/workspace/antigravity-plugin/sidecars/theory-video-generator/`
  `sidecar.json`): runs weekly on Sundays at 5:00 AM, sampling randomly
  from the 10 indexed corpora and picking top uncovered clusters via
  `--ledger video`.

## Indexed Corpora

EPUB sources live on `unraid-nas` (`192.168.1.95`) under
`/mnt/user/media/Books/` (via SSH); temp EPUBs are removed after indexing
while gitignored `raw/` and `index.sqlite` remain local.

- `dungeon-crawler-carl`: 8-book seed corpus in Layer 1 FTS5 with stable
  citation IDs.
- `harry-potter`: 15 Wizarding World units (`J.K. Rowling/`: 7 core
  novels, companions, Wizarding Archive, Cursed Child, and all 3 Fantastic
  Beasts screenplays as `unit-13` Fantastic Beasts, `unit-14` Crimes of
  Grindelwald, and `unit-15` Secrets of Dumbledore — 20 entries, 20,628
  words, validated). Screenplays use `--no-front-story` and
  `^special thanks to the cast, crew` back-matter pattern in
  `corpus.json`.
- `hunger-games`: 5-book Pro-audited corpus (141 entries, 496 entities,
  436 loops, 325 anomalies, timelines).
- `apocalypse-parenting`: `corpus.json` (`Erin Ampersand/`) with
  `extract_options` and `tag_rules` (`system_interface`, `alien_spectacle`,
  `monster_or_combat`, `recap_or_interlude`).
- `empyrean` (`2baf36b`): 4 units (`Rebecca Yarros/`: Fourth Wing, Iron
  Flame, Onyx Storm, Threshing Day); 190 entries, 27,269 FTS5 passages
  (694,641 words), 590 entities, 498 loops (1,031/1,031 `loop_updates`
  bound), 486 anomalies, 1,574 graph nodes / 5,665 edges, timelines
  (`series.md`, `unit-01.md`-`unit-04.md`).
- `inheritance-cycle` (`b9c7396`): 5 Pro-audited books (Eragon, Eldest,
  Brisingr, Inheritance, Murtagh); 323 entries, 29,377 passages
  (1,100,164 words), 795 entities, 945 loops (332 resolved, 137 partial,
  476 open), 633 anomalies, 2,373 graph nodes / 8,983 edges.
- `murderbot-diaries`: 11 units (`Martha Wells/`: 8 novels, 3 headerless
  short stories via `extract_options.start_patterns`).
- `lord-of-the-rings` (`54ad6c1`): 4 units (Hobbit, Fellowship, Two
  Towers, Return of the King incl. Appendices A-F); 88 entries, 12,259
  FTS5 passages (619,243 words), 741 entities, 442 loops, 299 anomalies,
  1,482 graph nodes / 4,955 edges, Middle-earth `tag_rules`.
- `a-song-of-ice-and-fire` (`9546939`): 7 units (`George R.R. Martin/`,
  `unit_prefix: "B"`, `named_chapters: true`, custom `tag_rules`/
  `extract_options`); 370 entries, 44,837 FTS5 passages (~2.1M words),
  2,600 entities, 1,325 open loops, 1,077 anomalies, 5,002 graph nodes /
  18,337 edges, 8 timelines.
- `cosmere`: 21 unique EPUBs (`Brandon Sanderson/`) in publication order,
  FTS5-indexed (1,490 entries, 163,445 passages, 4,584,866 words);
  compiled with `corpus.json`, `state.json`, `open-loops.json`,
  `anomalies.json`, `graph.json`, and timelines (`unit-01.md`-`unit-21.md`,
  `series.md`).
