# fsdba

**Filesystem with a Database Abstraction (DBA) layer — userspace POSIX over F2FS.**

A project exploring a storage architecture where metadata, free-space, and the
redundancy map live in a database engine instead of classic inodes/bitmaps,
while bulk data flows through F2FS as the flash-optimized device layer.

## Design goals
- **Whole-purpose storage** without bloated dedicated partitions — only a
  minimal (~100 MB) FAT32 ESP is kept for firmware/boot; everything else is one slab.
- **Database abstraction** for organization: queryable metadata, indexed free
  space, and per-object redundancy records in one transactional store.
- **No copy-on-write for data** — crash safety via a write-ahead log (WAL),
  not CoW snapshots.
- **Object-class redundancy** — replication/checksum is a per-record property
  (hot data ×2, cold ×1) instead of whole-device RAID.
- **Userspace POSIX layer** (FUSE) over a chunk store on F2FS — exploit F2FS's
  flash/NVMe throughput without writing a kernel allocator.

Full design in [`docs/design.md`](docs/design.md).

## References
- **[`docs/papers/PAPERS.md`](docs/papers/PAPERS.md)** — curated papers &
  white papers (F2FS, LFS, LSM-tree, erasure coding, ZNS) with offline PDFs.
- **[`docs/papers/BUILD-SOURCES.md`](docs/papers/BUILD-SOURCES.md)** — reading
  list for actually building it (SQLite/LMDB internals, FUSE, F2FS kernel docs,
  OSTEP).

## Status
Design / research phase. No code committed yet — this repo is open for
brainstorming, comments, and contributions before an MVP.

## Contribute
Issues and discussions are open. See [docs/design.md](docs/design.md) for the
open questions we'd love input on.

## License
[MIT](LICENSE).
