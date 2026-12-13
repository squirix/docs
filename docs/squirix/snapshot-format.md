# Binary Snapshot Format

<!-- description: Inspect snapshot headers and records, including the replica state used during recovery. -->

Use this reference to inspect a binary snapshot. Read the file header before decoding entries. For recovery and
compatibility work, use the record layout, publication rules, and replica snapshot notes together.

On-disk snapshot files use extension `.bsqx` and filename pattern `snp-NNNNNN.bsqx`.

## File Layout

A cache snapshot uses format version 3. Read the fixed header before processing any records. An unsupported version stops recovery. It is not treated as an absent snapshot.

| Region  | Size     | Value                                      |
| ------- | -------- | ------------------------------------------ |
| magic   | 4        | ASCII `SQSS`                               |
| version | 1        | `3`                                        |
| records | variable | typed records                              |
| fileCrc | 4        | CRC32C over `version` + all record bytes   |

The file has no total-length field. Readers use 64-bit offsets, with a 1 GiB limit for a single record body. CRC32C uses
the reflected Castagnoli polynomial `0x82F63B78`. Allow disk headroom for a new file alongside the published snapshot;
see the [runbook](operational-runbook.md#snapshot-artifacts-and-memory-pressure).

## Record Layout

Decode each record by its kind and body length. Check the record body CRC before decoding it. The file checksum covers the version and record bytes.

| Field     | Size      | Description                        |
| --------- | --------- | ---------------------------------- |
| kind      | 1         | `1` = entry, `2` = idempotency     |
| recordLen | 4         | body length (little-endian `u32`)  |
| body      | recordLen | payload                            |
| crc32c    | 4         | CRC32C over `body` only            |

## Entry Body

The entry record identifies the namespace and key before the encoded cache-entry payload. The namespace must be non-empty.

| Field     | Encoding                                      |
| --------- | --------------------------------------------- |
| namespace | `u16` UTF-8 byte length + UTF-8 bytes         |
| key       | `u16` UTF-8 byte length + UTF-8 bytes         |
| entry     | cache-entry blob (see below)                  |

## Cache-Entry Blob

Read the entry metadata and then decode its value according to the declared kind.

| Field           | Encoding                                           |
| --------------- | -------------------------------------------------- |
| hasExpiresUtc   | `u8` (`0` absent, `1` present)                     |
| expiresUtc      | `i64` Unix milliseconds UTC when present           |
| hasExpiration   | `u8` (`0` absent, `1` present)                     |
| expirationTicks | `i64` `TimeSpan` ticks when present                |
| version         | `i64`                                              |
| tagCount        | `u16`                                              |
| tags            | repeated u16-prefixed UTF-8 key/value pairs        |
| valueKind       | `u8`                                               |
| value           | kind-specific payload                              |

### Value Kinds

Use the kind byte to distinguish native scalar values, opaque binary data, and client JSON bytes.

| Kind    | ID | Payload                                                                 |
| ------- | -- | ----------------------------------------------------------------------- |
| Null    | 0  | (none)                                                                  |
| Bool    | 1  | `u8` (`0`/`1`)                                                          |
| String  | 2  | `u32` length + UTF-8 bytes                                              |
| Bytes   | 3  | `u32` length + raw bytes                                                |
| Int64   | 4  | `i64`                                                                   |
| Double  | 5  | `f64` IEEE little-endian                                                |
| Decimal | 6  | `u16` length + UTF-8 invariant decimal text                             |
| Json    | 7  | `u32` length + client JSON payload bytes                                |

The current source copies the JSON-kind payload bytes into owned storage when it materializes an entry. The reader checks
the length and record structure without parsing those bytes as a JSON document. A client asking for a typed value may
fail later if the payload cannot be decoded. This differs from the JSON validation in the 0.2.0 release. Unknown kinds,
including values 8 and above, fail decoding.

<!-- markdownlint-disable-next-line MD033 -->
<a id="historical-node-outcome-body"></a>

## Historical Node Outcomes

The current cache node snapshot writes entries. Recovery recognizes historical outcome records so it can read the entry
stream. The body starts with a state marker:

| Field       | Encoding                                  |
| ----------- | ----------------------------------------- |
| state       | `u8`: `0` = completed, `1` = started      |
| operationId | `u16` UTF-8 byte length + UTF-8 bytes     |

A completed outcome continues with:

| Field          | Encoding                              |
| -------------- | ------------------------------------- |
| fingerprint    | `u16` UTF-8 byte length + UTF-8 bytes |
| createdUtc     | `i64` Unix milliseconds UTC           |
| responseLength | `i32`, non-negative                   |
| responseBytes  | `responseLength` raw bytes            |

A started record continues with:

| Field          | Encoding                                          |
| -------------- | ------------------------------------------------- |
| hasFingerprint | `u8`: `0` = absent, `1` = present                 |
| fingerprint    | `u16` UTF-8 byte length + UTF-8 bytes, if present |
| createdUtc     | `i64` Unix milliseconds UTC                       |

A zero-length response can still represent a completed operation. Use the state marker to distinguish it from a started
intent. The reader accepts this layout in version 3 and refuses the earlier layout without the state marker.

## Publish Semantics

The writer creates `snp-NNNNNN.tmp` and moves it to `snp-NNNNNN.bsqx` without overwriting a file. It chooses an index
above the manifest's index and all completed snapshot files. The manifest then selects the active snapshot.

If a crash leaves a completed file that the manifest does not name, the next writer skips that name. Retention deletes
snapshots below the published index after the manifest has moved. It keeps files at or above that index. A manifest
without a snapshot does not remove any completed snapshots until a later publication.

## Replica-Group Snapshots

A group checkpoint is a separate image used for compaction, recovery, and state transfer. The generation file is
`group.checkpoint-<generation>.snapshot`. The current source writes version 6; version 5 describes the earlier format.

```text
SQRS | version:u8 | payloadLength:u32 | payload | CRC32C(payload):u32
```

All integers are little-endian. The payload starts with configuration generation, last included term and index, commit
index, and capture time in Unix milliseconds. It then carries length-prefixed group identity, topology fingerprint, and
resolved outcomes covered by the captured boundary. A configured file-size limit applies; the default is 64 MiB.

The `group.snapshot.meta` file has two 4 KiB pointer slots. Each identifies a published generation and local WAL offsets
and includes the publication sequence and CRC32C. An empty generation means recovery starts from the full WAL.

The reader tries slots from newest to oldest and can fall back when a pointer or image is damaged. Compaction verifies
the new image before publishing its pointer and retains WAL from the previous image's boundary. The first compaction
keeps the full WAL. State transfer publishes two independent copies at the incoming boundary before replacing the old WAL.

Outcome age is derived from capture time minus resolution time, then continues on the destination's monotonic clock.
Time at rest or in transit does not shorten that window. An outcome resolved after capture time makes the image invalid.
