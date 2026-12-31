---
topic: resvg-napi-memory
category: knowledge
tags: [knowledge, resvg-napi-memory]
updated_at: 2026-12-31T07:01:13.554946+00:00
confidence: 0.95
---

# Knowledge: Resvg-Napi-Memory

- In Bun, synchronous main-thread `@resvg/resvg-js` rendering can leak massive
RSS (21–25+ GiB during test suites) because NAPI finalizers do not drain between
synchronous calls.
- Moving rendering into a persistent `.unref()`'d `Worker` bridged with
`SharedArrayBuffer` + `Atomics` lets Bun drain NAPI finalizers each macrotask
turn; pairing it with `Bun.gc(false)` every 16 renders cuts peak RSS
dramatically (~243 MiB for a single suite, ~468 MiB for the full suite).
- Expose a dedicated PNG-only helper (`renderSvgPng`) instead of routing
`.asPng()` callers through an RGBA pixel helper to avoid double-rasterizing SVGs
and copying unused buffers.
