# Acorin Storage Engine

<!-- description: Learn how Acorin stores cache entries in RAM and on local disk, and what happens when a node restarts. -->

Acorin is the local storage engine for Squirix Server. Each node uses it to look up entries by cache name and key.
Applications keep using the same cache API. This page describes the implementation proposed in
[PR #1946](https://github.com/squirix/squirix/pull/1946).

## Where a Value Lives

Acorin keeps values in RAM while they fit in its memory budget. It can move values to temporary files on local disk
to make room. A read of a value on disk takes the disk path. Acorin can bring the value back into RAM when it has room.

A read from RAM can share the stored bytes with the response. An overwrite publishes a new value, so a response already
being sent still has the bytes it read. Squirix checks the entry's expiration before returning it.

## What Happens on Restart

With ephemeral storage, entries are lost when the process stops, including entries Acorin moved to disk. A persistent
node rebuilds its cache from the snapshot and journal. In a replicated deployment, the replica-group log also supplies
committed changes. See [Persistence](../persistence.md) for recovery and backup procedures.

## Temporary Storage and Disk Pressure

Acorin creates working files under the server process's temporary directory. That directory needs write access and
free space even when persistence is disabled. The temporary files have their own budget, separate from the journal
quota. Acorin compacts these files by copying live records and reclaiming space occupied by deleted or replaced records.

If Acorin reaches its backing budget, an ephemeral write can fail with a resource exhaustion error. During recovery
or application of an already committed write, Squirix can keep the value in RAM when the temporary backing store
cannot accept it. Check the process's temporary volume as well as the [persistent data directory](../storage-maintenance.md#data-directory-contents)
when investigating storage pressure.
