# Binary Journal Format

<!-- description: Decode the headers, frames, and operation payloads in a binary journal segment. -->

Use this layout to read a `.jsqx` journal segment. Start with the fixed file header, then consume
length-prefixed frames in order. The opcode determines how to decode each payload.

## File Header

The header identifies the format before the reader considers any frame. Decode its multi-byte fields in little-endian order.

| Offset | Size | Value        |
|--------|------|--------------|
| 0      | 4    | ASCII `SJRN` |
| 4      | 1    | `5`          |

## Frame Layout (Little-Endian)

Read the frame length, then the encoded body and checksum. Use the declared length to find the next frame.

```text
u32 frameLength      // body length only
[body bytes]
u32 crc32c           // CRC32C over body
```

### Binary Frame Body

The body identifies a mutation with an opcode and the target namespace and key. Mutation frames require a non-empty namespace.
Idempotency outcome and start records may have an empty namespace. Decode the remaining bytes from the opcode's format.

```text
u64 sequence
i64 unixMs
u8  opcode           // see payload table
u16 namespaceLen
u16 keyLen
u32 payloadLen       // per opcode, see below
[namespace utf8]
[key utf8]
[payload bytes]      // Put: binary cache-entry blob (see snapshot-format.md)
```

## Payload by Opcode

The current writer uses Put, Remove, and Put with eviction for ordinary cache changes. The eviction variant records the selected victim in the same checksummed frame as the put.

| Opcode   | Name                                  | Payload                                                   |
| -------- | ------------------------------------- | --------------------------------------------------------- |
| 1        | Put                                   | cache-entry blob (`CacheEntryCodec`)                      |
| 2        | Remove                                | empty (`payloadLen = 0`)                                  |
| 3        | IdempotencyOutcome                    | structured idempotency outcome                            |
| 4        | PutWithMutationOperationId            | mutation prefix, then the cache-entry blob                |
| 5        | RemoveWithMutationOperationId         | mutation prefix only                                      |
| 6        | IdempotencyStarted                    | structured write-ahead idempotency intent                 |
| 7        | PutWithEviction                       | eviction key, then the cache-entry blob                   |
| 8        | PutWithEvictionAndMutationOperationId | mutation prefix, eviction key, then the cache-entry blob  |

A recorded victim is a `u16` length followed by its UTF-8 key in the put's namespace. If it is the incoming key, the
eviction policy declined the insertion. For opcodes 4, 5, and 8, decode the operation ID and fingerprint prefix as
two `u16`-length-prefixed UTF-8 strings. Replay skips historical outcome-only and intent records and applies the
mutation records.

## Cache-Entry Frames

Replay a Put as the complete resulting entry. Touch, TTL removal, and update record that same post-mutation shape,
including version, tags, and the absolute expiration in whole milliseconds. A Remove drops the key regardless of
TTL.

With RF=1 and local expiration, an already expired Put supersedes the previous value and removes the key. With
replicated expiration, replay retains it until the leader removes it through a committed mutation. If an eviction is
recorded, replay removes the victim even when the incoming entry has expired. Snapshot and journal recovery use the
same expiry model.

## File Format Version

The current header version is 5. An unsupported nonzero version under the journal magic fails recovery without
repair or truncation. An unknown opcode fails decoding. Use the matching server version to inspect older
directories.
