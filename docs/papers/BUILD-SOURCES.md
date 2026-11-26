# Sources to learn how to build fsdba

Everything you'd need to go from this design to a working (or at least
prototype) userspace filesystem. Grouped by the layer it empowers. Items with
a local copy are in this folder; the rest are links to consult as you build.

## Foundations — operating systems & file systems (read first)
- **OSTEP — Operating Systems: Three Easy Pieces** (Arpaci-Dusseau), free online:
  https://pages.cs.wisc.edu/~remzi/OSTEP/ — read the file-system chapters
  (FFS, journaling, LFS, flash/SSD, crash-consistency, fsck). The mental model
  for the whole project.
- `log-structured-file-system_rosenblum92.pdf` (local) — log-structured
  allocation & the segment cleaner, the ancestor of F2FS.

## Layer 1 — the F2FS device engine
- `f2fs_fast15_lee.pdf` (local) — core F2FS design (segments, multi-head
  logging, hot/cold separation, GC, checkpoints).
- F2FS kernel documentation (the *actual* on-disk layout you'd target):
  https://docs.kernel.org/filesystems/f2fs.html
- `zns_avoiding_block_interface_tax_atc21.pdf` + `zoned_storage_hdd_ssd_wdc_whitepaper.pdf`
  (local) — zoned-mode future option.

## Layer 2 — the DBA metadata engine (B-tree + WAL)
- **SQLite, WAL mode** — `sqlite_wal_mode.html` (local, official). Why WAL =
  crash safety without CoW; durability ordering; the exact model fsdba's
  commit point follows.
- **SQLite internals/architecture** — `sqlite_architecture.html` (local,
  official sqlite.org). 30k lines of docs on how a battle-tested embedded DB
  is structured (pager, b-tree, VDBE).
- **LMDB** (the comparably-lightweight B+-tree/mmap engine to study):
  - Project + docs: https://symas.com/lmdb/
  - Source (the `mdb.c` inline commentary is a design doc in itself):
    https://github.com/LMDB/lmdb
- **The B-tree** (original paper, why our index is a B-tree not an LSM):
  Bayer & McCreight, *Organization and Maintenance of Large Ordered Indices*,
  Acta Informatica 1972 — https://dl.acm.org/doi/10.1145/361002.361007
- `lsm-tree_oneil96.pdf` (local) — the LSM alternative we rejected (documents
  the write-amplification tradeoff; worth re-reading when tempted).

## Layer 3 — the userspace POSIX layer (FUSE)
- Linux FUSE kernel documentation:
  https://www.kernel.org/doc/html/latest/filesystems/fuse.html
- **libfuse** (reference implementation + high-level API):
  https://github.com/libfuse/libfuse
- Practical FUSE tour (operations you must implement — hardlinks, rename
  atomicity, mmap): https://github.com/terencepasquale/curso-fuse (or any
  libfuse `passthrough`/`hello` example in the tree).
- Kernel FUSE **passthrough** (the perf lever for large-file bulk IO):
  `fuse_passthrough` — see kernel `Documentation/filesystems/fuse.rst`.

## Layer 4 — redundancy (object-class, no mirror)
- `erasure_coding_tutorial_plank13.pdf` (local) — Reed-Solomon & parity-array
  codes for the `{code: fec}` class and per-record parity design.
- RAID/parity pragmatic read for the write-intent/torn-write handling you'll
  need on a non-CoW layer — see the `md` "write-intent bitmap" docs.

## Quick build-ordered reading plan
1. OSTEP file-system + crash-consistency chapters.
2. `f2fs_fast15_lee.pdf` + F2FS kernel doc (device layer).
3. `sqlite_wal_mode.html` then `sqlite_architecture.html` (metadata engine).
4. LMDB source commentary + a libfuse `passthrough` example (the two edges).
5. `erasure_coding_tutorial_plank13.pdf` (redundancy class).
6. Re-read `lsm-tree_oneil96.pdf` when the index tempts you to swap engines.

---
*See `PAPERS.md` for the offline paper set with citations and sources.*
