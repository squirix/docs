# Journal Manifest Format

<!-- description: Read the two manifest slots and check their checksums to inspect persistent storage metadata. -->

Inspect the current storage manifest in the single `man-current` file. Each of its two slots holds a full
manifest. The tables below give the byte offsets used by the reader.

## `man-current`

Read exactly two 4096-byte slots in an 8192-byte file. Each slot begins with this 64-byte little-endian record. The remainder is padding.

| Offset | Size | Value                                                             |
| ------ | ---- | ----------------------------------------------------------------- |
| 0      | 4    | ASCII `SQMP`                                                      |
| 4      | 1    | slot version `4`                                                  |
| 5      | 8    | `u64` sequence, at least 1, increasing with every write           |
| 13     | 4    | `i32` current journal segment, at least 1                         |
| 17     | 8    | `u64` next journal sequence, at least 1                           |
| 25     | 1    | `u8` has snapshot, `0` or `1`                                     |
| 26     | 4    | `i32` snapshot index, at least 1 when present, otherwise `0`      |
| 30     | 8    | `u64` snapshot last applied sequence, `0` when absent             |
| 38     | 4    | `i32` replay-from journal segment, `0` when absent                |
| 42     | 8    | `i64` snapshot creation time as UTC ticks, `0` when absent        |
| 50     | 10   | zero                                                              |
| 60     | 4    | CRC32C over bytes 0–59                                            |

The snapshot index identifies `snp-NNNNNN.bsqx`. The writer uses one open handle and updates slots in place:

1. Write and flush the slot that does not contain the latest record. From that point a reader can select the new manifest.
2. Write the same manifest with the next sequence to the other slot and flush it. Only then does publication return success and retention remove covered artifacts.

On startup, validate each slot independently. A slot needs the correct magic, version, CRC and field bounds, and a
nonzero sequence. Select the highest valid sequence. Equal sequences must identify byte-identical records. If the
new record is torn, the older valid slot remains available.

A missing file or two zero slot records represent a directory with no publication yet: segment 1, next sequence 1,
and no snapshot. Other files without a valid slot fail recovery and are left in place. The reader refuses older
`SQMC` manifests and checksum-valid `SQMP` versions 1 through 3.

## CRC32C

Use CRC32C with the reflected Castagnoli polynomial `0x82F63B78`. This is the same polynomial used for journal frames and cache snapshots.
