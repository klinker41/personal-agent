---
topic: epub-chapter-extraction
category: knowledge
tags: [knowledge, epub-chapter-extraction]
updated_at: 2026-12-18T07:01:47.545290+00:00
confidence: 0.95
---

# Knowledge: Epub-Chapter-Extraction

- When extracting EPUBs with image-only chapter headers or Calibre `_split_`
files, use NCX TOC fallback for chapter titles, match Roman-numeral part
dividers, merge `_split_` continuations, and stop extraction on image-only
back-matter pages (`words == 0` with an NCX back-matter label).
