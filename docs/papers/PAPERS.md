# Reference papers & white papers

Curated reading for the fsdba design. Each file is the source PDF (verified);
click through/source links noted below. Grouped by what they inform.

## Core — flash filesystem (why F2FS is the device layer)
- **`f2fs_fast15_lee.pdf`** — Changman Lee, Dongho Sim, Joo-Young Hwang, Sangyeun Cho.
  *F2FS: A New File System for Flash Storage.* USENIX FAST 2015 (Samsung). The
  canonical F2FS design: log-structured segments, multi-head logging, hot/cold
  separation, GC, checkpoint. Our device engine.
- **`log-structured-file-system_rosenblum92.pdf`** — Mendel Rosenblum, John
  Ousterhout. *The Design and Implementation of a Log-Structured File System.*
  ACM TOCS 1992. The LFS ancestor F2FS is built on — segments, segment cleaner,
  why log-structured allocation is fast on write-heavy flash. Explains where
  fsdba's "LFS GC under a DB" risk comes from.

## Metadata engine (the "DBA layer")
- **`lsm-tree_oneil96.pdf`** — Patrick O'Neil et al. *The Log-Structured
  Merge-Tree (LSM-tree).* Acta Informatica 1996. The write-optimized DB index.
  We deliberately chose **B-tree + WAL over LSM** to avoid double-GC against
  F2FS — this is the paper that documents the LSM alternative and its cost.
- **`ffs_unix_mckusick84.pdf`** — Marshall K. McKusick, William N. Joy, Samuel
  J. Leffler, Robert S. Fabry. *A Fast File System for UNIX.* ACM TOCS 1984.
  The classic block-group-inode filesystem — the baseline fsdba's
  DB-abstracted metadata is deliberately diverging from (no fixed inode maps;
  metadata as queryable records).

## Redundancy without CoW (object-class redundancy)
- **`erasure_coding_tutorial_plank13.pdf`** — James S. Plank. *Tutorial on
  Erasure Coding for Storage Applications, Part 1.* USENIX FAST 2013. Reed-
  Solomon/parity-array/RAID-6 codes — the math behind fsdba's `{code: fec}`
  redundancy class and per-record parity (vs whole-device mirror).

## Zoned / NVMe (future GC-avoidance + flash endurance)
- **`zns_avoiding_block_interface_tax_atc21.pdf`** — Matias Bjørling et al.
  *ZNS: Avoiding the Block Interface Tax for Flash-based SSDs.* USENIX ATC 2021.
  How host-managed Zoned Namespaces eliminate the SSD's write-amplification
  tax — the roadmap for fsdba's zoned-mode allocator option.
- **`zoned_storage_hdd_ssd_wdc_whitepaper.pdf`** — Western Digital, *Zoned
  Storage for HDD and SSD Technologies* (white paper). Industry primer on ZNS,
  zoned device models, and software requirements.

---
*Sources verified at download time (Nov 2026). If a mirror dies, re-fetch from
the citation above.*
