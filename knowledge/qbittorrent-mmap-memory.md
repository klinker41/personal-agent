---
topic: qbittorrent-mmap-memory
category: knowledge
tags: [knowledge, qbittorrent-mmap-memory]
updated_at: 2026-12-09T07:02:40.520742+00:00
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

- Switching libtorrent v2 `Session\DiskIOType` from `MMap` to `Posix` eliminates
massive unreclaimable kernel page table overhead without hurting sustained
seeding throughput below 10 Gbps NVMe workloads, because `pread`/`pwrite` still
uses the Linux OS page cache for hot pieces while preventing `kswapd`
memory-reclaim thrashing.
- Under `DiskIOType=Posix`, high `FilePoolSize` (e.g., 5000) and
`AsyncIOThreadsCount` (e.g., 50) incur negligible RAM overhead since open file
descriptors only use a few KB each, unlike `MMap` where thousands of
simultaneously mapped files balloon `VSZ` and kernel page tables.
- Stop the qBittorrent container before modifying `qBittorrent.conf` so the
running process does not overwrite the config file on exit.
