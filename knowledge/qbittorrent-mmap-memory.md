---
topic: qbittorrent-mmap-memory
category: knowledge
tags: [knowledge, qbittorrent-mmap-memory]
updated_at: 2026-12-08T07:03:52.677222+00:00
confidence: 0.95
---

# Knowledge: Qbittorrent-Mmap-Memory

- qBittorrent with libtorrent v2 using `Session\DiskIOType=MMap` and high limits
(e.g., `Session\FilePoolSize=5000`, `MemoryWorkingSetLimit=32000` exceeding host
RAM) can map terabytes of virtual address space (`VSZ`) during long-running
seeding, causing tens of GiB of unreclaimable Linux kernel page-table bloat
(`pagetables` in cgroup `memory.stat`) even while anonymous RSS remains low
(~400–500 MiB).
- When diagnosing high memory usage in a qBittorrent container, inspect cgroup
`memory.stat` for `pagetables` vs `anon` and `file` cache; restarting the
container immediately reclaims the page-table memory.
