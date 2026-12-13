# Acorin storage engine

<!-- description: Learn why Squirix uses Acorin, where cache values live, and how disk pressure affects a node. -->

Acorin is the storage engine for the local cache on each Squirix Server node. The node shares one `NodeCache`, which delegates to Acorin for operations such as reading and
replacing values, deleting keys, and changing expiration. A record belongs to a cache name and key. Applications continue to use the existing SDK
and RESP interfaces.

Acorin keeps frequently accessed data in RAM and can use local SSD for values that do not fit in its resident budget. This lets a node serve a
working set larger than RAM. Accessing a value stored on SSD can take longer than reading a resident value.

## RAM, SSD, and expiration

All named caches on a node share one Acorin instance. Its resident payload store has a shared 128 MiB budget. The process also
needs memory for metadata, buffers and runtime allocations. See [Memory Pressure](../configuration.md#memory-pressure) for
admission settings.

| Event | What a later read returns |
| --- | --- |
| A live value moves from RAM to SSD | The same value. Acorin reads it from SSD and may bring it back into RAM when space permits. |
| The cache evicts a key to free capacity | A miss. |
| The key expires under the cache's expiry policy | A miss, even if its bytes have yet to be reclaimed. |

A read of a resident value can share the stored bytes with the response. A later overwrite publishes replacement bytes, so the original response
can finish using the value it acquired.

## Temporary files and disk pressure

Acorin uses working files under the server process's temporary directory. Give that volume write access and free space even when persistence is
disabled. Acorin reclaims space in its backing files by compacting records that were deleted or replaced.

The default backing write budget is 1 GiB per node. Compaction needs space for replacement records while readers finish using older files. A
burst of overwrites can therefore exhaust the write budget even when the live values occupy less space. Free space on the volume alone cannot
rule out this condition.

The temporary backing files and the journal have separate budgets. A write can briefly wait for compaction to free space. If an
ephemeral write cannot be admitted, Squirix can return a resource
exhaustion error. When applying an already committed write, Squirix can use resident storage if the temporary backing store cannot accept the
value. Check the process's temporary volume and the [persistent data directory](../storage-maintenance.md#data-directory-contents) separately
when investigating disk pressure.

## Restart and recovery

On an ephemeral node, stopping the process discards its local cache, including values moved to SSD. A persistent node rebuilds its cache from the
existing snapshot and journal. A replicated node can also recover committed changes from its replica group. See [Persistence](../persistence.md)
for recovery and backup procedures.
