---
topic: epub-chapter-extraction
category: knowledge
tags: [knowledge, epub-chapter-extraction]
updated_at: 2026-12-31T07:33:04.592717+00:00
compacted_at: 2026-12-31T07:33:04.592717+00:00
compacted_bullets: 15
compacted_chars: 3126
confidence: 0.95
---

# Knowledge: Epub-Chapter-Extraction

All extraction logic lives in `scripts/extract_epub.py`.

## NCX Fallback & Boundaries

- Use NCX TOC fallback for chapter titles on image-only headers, missing
  headings, and multi-book EPUBs (e.g., Tolkien), covering Roman-numeral-dot
  and Arabic-dot/space titles (with appendix and multi-anchor guards).
- In `_parse_nav_hints`, preserve titled NCX chapter labels instead of
  overwriting them with bare repeat labels, and support anthology `nav_part`
  resets.
- Support configurable `skip_patterns`, skip post-start `Contents` entries and
  unlabeled `toc.xhtml` entries, and stop on image-only back-matter pages
  (`words == 0` with an NCX back-matter label).

## Chapter, Divider & Section Parsing

- Match Roman-numeral part dividers and English-word `book|act|volume`
  dividers; handle `prelude`, `postlude`, `another epilogue`, and `epilogues`
  containers.
- Support titled chapter formats (`Chapter N - Title`, `Bk 2, Ch. N—Title`,
  `N: Title`), standalone titled headers, single-letter Roman numeral chapters,
  and `Interlude: Subject` headers, with anti-double-prefixing.
- Provide generic `--named-chapters` (including per-unit `named_chapters`) for
  POV-/title-named extraction with apostrophe-safe smart title-casing,
  `_pick_nav_subject`, `_resolve_named_entry_meta`, and NCX-aware
  `--start-pattern` matching.
- Use strict Roman numeral parsing (including `Book <roman>, Chapter <roman>`
  and `Chapter CM`); keep `"m": 1000` in `_ROMAN_VALUES` even when `_ROMAN_RE`
  drops leading `m{0,3}` (`1–999`) so subtractive `cm` (`900–999`) avoids
  `KeyError`.
- Guard bare numeric colon patterns (`r"^(\d{1,3}):\s+(\S.*)$"`) with
  `1 <= num <= 999`, length `<= 100`, no trailing `.` or `;`, and leading
  uppercase/quote checks to prevent false positives.
- Format titled prologue/epilogue headers via `_format_special_section_title`
  across NCX nav labels, inline headings, and the bare `PROLOGUE:` + `paras[1]`
  fallback; exclude fallback lines ending in `.`, `!`, `?`, or `;`.

## Calibre Split Merging & Layout

- Merge `_split_` continuations, but not flat unlabeled `index_split_NNN`
  files; use `extend(paras[1:])` so heading-only splits drop the duplicate
  lone heading.
- For Calibre-split epigraphs and matching headings, guard `_parse_nav_hints`,
  `_parse_chapter_marker`, and `same_section_continuation` inside
  `if m_prev and m_prev.group(1) == m_curr.group(1):`.
- Preserve inline and preceding epigraphs and prevent drop-cap splits across
  varied publisher layouts.

## Screenplay EPUBs

- Merge unlabeled scene continuations into the preceding scene and clear
  `pending_epigraph` so buffered epigraphs do not leak across merged scenes.
- Filter caption plates and attributed sidebar boxes using the shared
  `_is_attribution_pair` helper (matching internal and external attributions).

## Known Source Quirks

- Some EPUBs (e.g., `Inheritance.epub`) use image drop-caps with empty alt text
  on opening paragraphs (76/79 chapters), losing initial letters in extracted
  text; record this in `compiled/state.json` instead of modifying `raw/`.
