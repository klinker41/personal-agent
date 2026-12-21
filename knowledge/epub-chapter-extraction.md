---
topic: epub-chapter-extraction
category: knowledge
tags: [knowledge, epub-chapter-extraction]
updated_at: 2026-12-21T07:35:32.189783+00:00
compacted_at: 2026-12-21T07:35:32.189783+00:00
compacted_bullets: 13
compacted_chars: 2437
confidence: 0.95
---

# Knowledge: Epub-Chapter-Extraction

All extraction logic lives in `scripts/extract_epub.py`.

## NCX Fallback & Boundaries

- Use NCX TOC fallback for chapter titles on image-only headers, missing
  headings, and multi-book EPUBs (e.g., Tolkien editions), including
  Roman-numeral-dot NCX titles across multi-part EPUBs.
- In `_parse_nav_hints`, preserve titled NCX chapter labels rather than
  overwriting them with subsequent bare repeat labels.
- Skip post-start `Contents` entries during extraction.
- Stop extraction on image-only back-matter pages (`words == 0` with an NCX
  back-matter label).

## Chapter, Divider & Section Parsing

- Match Roman-numeral part dividers and English-word `book|act|volume`
  dividers.
- Support titled chapter formats (`Chapter N - Title`, `Bk 2, Ch. N—Title`,
  `N: Title`), standalone titled chapter headers, and `Interlude: Subject`
  headers.
- Use strict Roman numeral chapter parsing (including `Book <roman>, Chapter
  <roman>` and `Chapter CM`). When tightening `_ROMAN_RE` to `1–999` by
  dropping leading `m{0,3}`, keep `"m": 1000` in `_ROMAN_VALUES` so subtractive
  `cm` numerals (`900–999`) do not raise `KeyError`.
- Guard bare numeric colon chapter patterns (`r"^(\d{1,3}):\s+(\S.*)$"`) with
  `1 <= num <= 999`, length `<= 100`, no trailing sentence punctuation (`.`,
  `;`), and leading uppercase/quote checks to prevent false positives.
- Format titled prologue/epilogue headers via `_format_special_section_title`
  for consistent title-casing across NCX nav labels, inline headings, and the
  bare `PROLOGUE:` + `paras[1]` fallback. Guard that fallback by excluding
  lines ending in `.`, `!`, `?`, or `;` so opening prose is not treated as a
  subtitle.

## Calibre Split Merging

- Merge `_split_` continuations, but do not merge flat unlabeled
  `index_split_NNN` files.
- For Calibre-split epigraphs and matching headings, guard `_parse_nav_hints`,
  `_parse_chapter_marker`, and `same_section_continuation` inside `if m_prev
  and m_prev.group(1) == m_curr.group(1):`.
- Use `extend(paras[1:])` (not `paras[1:] if len(paras) > 1 else paras`) so
  heading-only continuation splits drop the duplicate lone heading.

## Known Source Quirks

- Some EPUBs (e.g., `Inheritance.epub`) use image drop-caps with empty alt text
  on opening paragraphs (76/79 chapters), losing initial letters in extracted
  text. Record this in `compiled/state.json` instead of modifying `raw/`.
