---
topic: epub-chapter-extraction
category: knowledge
tags: [knowledge, epub-chapter-extraction]
updated_at: 2026-12-20T07:01:55.020020+00:00
confidence: 0.95
---

# Knowledge: Epub-Chapter-Extraction

- When extracting EPUBs with image-only chapter headers or Calibre `_split_`
files, use NCX TOC fallback for chapter titles, match Roman-numeral part
dividers, merge `_split_` continuations, and stop extraction on image-only
back-matter pages (`words == 0` with an NCX back-matter label).

- Support titled chapter formats (`Chapter N - Title`, `Bk 2, Ch. N—Title`,
`N: Title`), standalone titled chapter headers, and `Interlude: Subject`
headers, and avoid merging flat unlabeled `index_split_NNN` files.
- Guard bare numeric colon chapter patterns (`r"^(\d{1,3}):\s+(\S.*)$"`) with
number range (`1 <= num <= 999`), max length (`<= 100`), exclusion of trailing
sentence punctuation (`.`, `;`), and leading uppercase/quote checks to prevent
false positives.
- In `_parse_nav_hints`, preserve titled NCX chapter labels instead of
overwriting them with subsequent bare repeat labels.

- For Calibre-split epigraphs and matching headings in
`scripts/extract_epub.py`, guard `_parse_nav_hints`, `_parse_chapter_marker`,
and `same_section_continuation` inside `if m_prev and m_prev.group(1) ==
m_curr.group(1):`, and use `extend(paras [1:])` (not
`paras[1:] if len(paras) > 1 else paras`) so heading-only continuation splits
drop the duplicate lone heading.
- Post-start `Contents` entries can be skipped during chapter extraction, with
clean NCX fallback titles when headings are missing.
