# fsdba — one-page design scheme (rev 0)

*Status: design / research. This is the working sketch; treat everything as
negotiable. Open questions at the end.*

## 1. Concept
A storage stack where the **metadata layer is a database** instead of inodes +
bitmaps, and **bulk data lives on F2FS**. The result is a userspace, POSIX-facing
filesystem with queryable metadata, per-object redundancy, and crash safety
without copy-on-write — on flash/NVMe hardware.

## 2. Stack
```
app / kernel VFS
       │ FUSE
userspace fs daemon      ← presentation: renames, perms, hardlinks, stat
       │
DBA layer (metadata)     ← WAL + B-tree/KV: inode/dir index, free-space,
       │                    redundancy map, xattrs (SQLite-WAL / LMDB pattern)
chunk store              ← objects/extents stored as files on F2FS
       │
F2FS on NVMe (×2 for redundancy)
```
- **F2FS owns the device problem** (log-structured alloc, GC, TRIM, overprovisioning).
- **DBA owns the logical problem** (org, redundant map, crash safety, queries).

## 3. Design decisions (settled)
| Topic | Decision |
|---|---|
| Boot | Minimal ~100 MB FAT32 ESP (GRUB/systemd-boot + initramfs); no 1 GB boot partition. Userspace fs mounts post-boot. |
| DB engine | B-tree + WAL, **not LSM** — avoids double-GC / write-amplification against F2FS's log-structured allocator. |
| Data path | Hybrid: DB for metadata/index/free-space/redundancy-map; raw extents for bulk data (no row-per-block). |
| FUSE perf | `O_DIRECT`/splice on chunk files; kernel FUSE **passthrough** (≥6.9) for large-file bulk IO. |
| Redundancy | Per-record **class** attribute, e.g. `{hot2: replicas2, checksum crc32c}`, `{hot1}`, `{code: fec}`. |

## 4. Redundancy protocol (no-CoW)
1. Write data to replica set for the record's class.
2. Commit record (metadata + replica map) durably to the WAL.
3. Ack to caller.

Crash = replay WAL. Device loss = rebuild from surviving replica + WAL.
Equivalent to software RAID1 done at **record granularity** — flexible,
queryable, and cheap: redundancy is a property of an object, not a device.

## 5. Crash consistency without CoW
- **WAL ≈ no-CoW crash safety**: small sequential appends on F2FS; B-tree index
  folded from the log. SQLite-WAL / LMDB are the reference patterns.
- Metadata mmap-COW commit (if LMDB) is metadata-only and accepted.
- `fsync(mount)` = FUSE flushed → WAL durable → F2FS `fdatasync`.
- Metadata DB is **rebuildable by scanning chunk extent headers** (or mirrored)
  so DB loss never orphans data.

## 6. Risks we are designing around
1. **Nested log-structured amplification** (F2FS LFS + DB) — mitigated by
   B-tree-over-WAL (no LSM), and zoned F2FS (ZNS) as a future option.
2. **Small-op latency** of a DB-backed fs — mitigated by in-RAM metadata index + WAL.
3. **Large-file record explosion** — avoided by extents-in-DB, blocks-not-records.
4. **Boot/UEFI** — ~100 MB ESP sliver is fixed; fs is userspace-side.

## 7. MVP path (phased)
0. Metadata PoC: SQLite(WAL) as DBA store; prove atomic rename + crash replay.
1. FUSE read-only over the store.
2. Chunk store on F2FS (files-as-objects); wire WAL→fdatasync commit.
3. Redundant classes across two F2FS volumes; crash-kill tests.
4. FUSE passthrough for large-file bulk IO.
5. Minimal ESP + initramfs boot.

## 8. Open questions (want input)
- B-tree/WAL: hand-rolled vs. SQLite vs. LMDB — which for a kernel-adjacent fs?
- Zoned F2FS (ZNS): take now or keep as future GC-avoidance lever?
- Checksums: data-level too (F2FS already CRC's metadata), or metadata-only?
- Encryption ordering vs. replica placement — exact protocol before MVP?
- Is a userspace FUSE layer acceptable for a *root* fs, or is that a lab-only ceiling?

---
*Revisioning: changes go here. First cut from a brainstorm (Nov 2026).*
