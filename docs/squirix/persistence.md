# Persistence

Enable persistence when a node must recover entries after a restart. In-memory mode keeps entries for the life
of the process. At replica factor one, a node recovers from its own storage. Replicated deployments use the
replica-group log for durable writes.

By default, squirix server nodes run as an in-memory cache without writing journal, manifest, or snapshot files. Enable
persistence explicitly when a node should survive restarts with local durability.

For the proposed Acorin engine's temporary disk usage, see [Acorin Storage Engine](architecture/acorin.md).
Those files are separate from the journal and snapshot data used for recovery.

With RF=1, durability is **per node**: no replication and no automatic failover. For RF>1 replication and the RF>=3
[automatic failover and quorum reads](configuration.md#automatic-failover-and-quorum-reads), see [configuration.md](configuration.md).

Before choosing a configuration, decide which failure you need to recover from.

| Failure | What to check |
| --- | --- |
| Restart of a single persistent node | Reattach its original data directory and check readiness after recovery. |
| Loss of a node's storage | Local recovery needs an intact data directory or a backup. Check the [restore procedure](operational-runbook.md#restore). |
| Loss of a replica-group member | Check the [remaining votes and failover settings](clustering.md#consistency-guarantees). |

## Enable Persistence

Choose a data directory that belongs to this node and remains available across restarts. Enable persistence before writing entries you need to recover.

For an [embedded server](server-mode.md#embedded-server), configure it before startup:

```csharp
options.UsePersistence("data");
await using var server = await SquirixServer.StartAsync(options);
```

For the standalone tool:

```bash
squirix-server run --persist --data-dir data
```

Selecting a directory alone does not enable persistence. Restart with the same identity, compatible version, and data directory to recover existing data.

## Write-Ahead Journal

On an RF=1 persistent node, the server appends the mutation, flushes its journal record, and then applies it to
memory. In a replica group the group log supplies durability. Applying a committed group entry to cache memory does
not wait for another local journal flush.

At startup, the node restores the cache snapshot and replays the journal. Replica recovery can then reapply
committed group entries. Wait for the `journal_recovery` readiness check before routing traffic. See [Group
commit](journal-group-commit.md#durability-guarantee) for the acknowledgement path.

The standard hosting configuration caps the journal tail at 2048 MiB. This is a host default, separate from the
snapshot size and from any replica log. If an append would exceed the quota, the node reports `JOURNAL_DISK_QUOTA`.
Inspect `journalDisk` in `/health/ready/details`. Quota pressure by itself does not make the node unready. See the
[disk-quota procedure](operational-runbook.md#journal-disk-quota).

## Snapshots

A snapshot captures cache entries at a replay boundary so the node can recover without replaying the entire journal.
The background trigger runs while the node serves traffic. Use readiness details to see the snapshot age and whether
a snapshot is in progress.

The journal also requests a snapshot at 80% of the byte or segment-count limit. That request bypasses the minimum
snapshot interval and latency throttle. It requires a closed segment that the previous snapshot did not cover, so
work that cannot free a segment does not repeat indefinitely.

## Journal Retention

The manifest identifies the snapshot and the journal replay floor. Retention removes older snapshots and segments
below that floor after the new manifest has been flushed in both slots. The freed segments immediately reduce the
journal's capacity counters. If a crash interrupts cleanup, startup retries it.

Startup refuses a directory when a segment beyond the manifest's current segment still contains frames. Inspect
`storage_retention_cleanup` and the `retentionCleanup` details if deletion fails. Keep the manifest and retained
files together. See the [manifest publication order](manifest-format.md#man-current).

## On-Disk Layout

Copy the entire stopped node directory for a backup. These files refer to one another and must describe the same recovery point.

| Artifact | What recovery uses it for |
| --- | --- |
| [Journal segments](journal-binary-format.md) | Mutations after the snapshot boundary. |
| [Snapshots](snapshot-format.md) | Cache entries at the recorded boundary. |
| [Manifest](manifest-format.md) | The active journal and snapshot references. |
| `node.lock` | Exclusive access while the server runs. |
| `topology.stamp` and `replication/` | Activated topology and durable replica-group state when RF is greater than one. |

Keep the corresponding configuration and binaries with the copy. Use the [backup
procedure](operational-runbook.md#backup). Restoring an older RF>1 copy into a live group can roll back terms,
votes, or log state; use the [replica recovery guidance](clustering.md#starting-a-replica-group).

## Data Directory Lock

The node holds `node.lock` until it stops. A second process or embedded host using that path normally receives a
startup error. Leave the lock file in place. The OS releases the lock when the process exits.

Some network file systems and `DOTNET_SYSTEM_IO_DISABLEFILELOCKING` prevent the lock from being enforced. Linux NFS
can emulate file locks on a per-process basis, which can miss a second host in the same process. If the node detects
an unenforced lock, it logs event 1023 and starts. Make sure only one instance uses that directory.

## File Permissions

On Unix, new node-owned files use `0600` and directories use `0700`. The host sets file mode through the open
handle. If the filesystem refuses the change for a file the node creates, startup or the file operation fails. On
Windows, files inherit access rules from their parent.

After locking the directory, the node restricts permissions on known journal, snapshot, manifest, topology, lock,
and replica files. It skips symlinks and leaves unrelated files alone. Check events 1024 and 1025 for entries it
changed and directories it could not restrict. If the node cannot set permissions on a file it owns, check the
reported path and run with the expected storage owner. On a shared mount, use a private subdirectory owned by the
node.

## Operator Workflows

If recovery fails, preserve the storage set and capture the startup error. The [storage maintenance
guide](storage-maintenance.md) explains what the CLI can diagnose. Follow the [runbook](operational-runbook.md) to
decide whether to restore an isolated RF=1 copy or investigate replica recovery.
