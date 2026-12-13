# Operational Runbook

<!-- description: Diagnose failed writes, pressure on disk or memory, and startup failures before choosing a recovery procedure. -->

Start with the symptom. If a server is unavailable, capture startup or readiness output before changing files.
For failed writes, establish whether the node rejected admission, reached a journal quota, or could not confirm
the write. Use the recovery procedure that matches the evidence.

Related documents:

- [diagnostics.md](diagnostics.md)
- [containerization.md](containerization.md)
- [configuration.md#memory-pressure-squirixsettingsjson](configuration.md#memory-pressure-squirixsettingsjson)
- [storage-maintenance.md](storage-maintenance.md)

Treat upgrades between Squirix **0.x** releases as potentially breaking unless the target release documents compatibility.

## First Response

Protect the data before trying to restore traffic.

1. Pause nonessential writes if integrity is in doubt. Identify whether the incident affects one node, one owner range, or the cluster.
2. Save readiness details, logs, active settings, package and serializer versions, node ID, and peer list before any restart.
3. Preserve the complete stopped data directory before a restore or upgrade.

Validate settings before restarting a changed container deployment. `Cluster.Uri` must match the local peer entry.

```bash
squirix-server validate-config --settings appsettings.json --strict
```

Use [Containerization](containerization.md) for the Compose profiles.

## Diagnostics

Start with the management listener endpoints in this order:

1. `/health/live` determines whether the process can answer a probe.
2. `/health/ready` determines whether the node can serve its configured work. An unready node can still be alive.
3. `/health/ready/details` identifies checks and measurements that explain readiness. A remote caller needs a valid JWT.

| Symptom | Inspect first |
| --- | --- |
| Node answers HTTP but won't take cache traffic | Readiness checks, replication state, and recovery logs. |
| Writes rejected while reads work | `memoryPressure`, `journalDisk`, and logical admission counters. |
| Slow or failed requests on a ready node | Correlation IDs, call deadlines, and traces from the receiving node and owner. |
| Recovery repeatedly stops | Earliest storage error, directory permissions, active topology stamp, and package versions. |

Use the [diagnostics reference](diagnostics.md) to interpret fields and instrument names. Loopback details and scrapes are
anonymous where enabled. See [Loopback trust](diagnostics.md#metrics-loopback-trust) when processes share the host.

## Memory Pressure

Read `memoryPressure` in readiness details when [memory accounting is
enabled](configuration.md#memory-pressure-squirixsettingsjson). Compare estimated bytes and entry count with the
resolved limit, then check whether the node is rejecting writes. Critical memory pressure rejects growing writes
before journal append.

The estimate includes local leader and follower copies and recovered entries. A change in replica factor can
increase the memory needed for the same application workload. Followers continue to apply committed writes and
transfers past the admission limit. Investigate the amount of replicated data before raising the limit.

Use the `Squirix` meter and logs to distinguish a limit reached by live data from repeated admission failures.
Reduce the pressure at its source, then confirm growing writes are admitted again.

## Journal Disk Quota

Inspect `journalDisk` in `/health/ready/details`, including the used bytes, high-water mark, quota, and active write
rejection. The public host defaults to 2048 MiB of journal segments. The segment size and count limits can also
refuse an append.

| Field | Meaning |
| --- | --- |
| `state` | `normal`, `high` (≥ 80% of max), or `critical` (at hard limit) |
| `maxBytes` | Configured hard cap |
| `usedBytes` | Current on-disk journal total |
| `highWaterBytes` | Soft mark at 80% of `maxBytes` |
| `writeRejectionActive` | `true` when `usedBytes >= maxBytes` |

At `high`, writes that fit can still proceed. The node asks for an immediate snapshot when a closed segment can be
reclaimed. Incoming state transfer may pause there. When writes are rejected with `JOURNAL_DISK_QUOTA`, inspect the
latest snapshot outcome and `retentionCleanup`. The quota applies to segments, so freeing space elsewhere on the
file system does not change a full journal's accounting.

If snapshots or retention fail, fix the disk access, space, or I/O error and verify that the replay floor advances.
Do not remove segments by hand. Check that usage falls and a representative write succeeds before reopening traffic.

## Runtime Backpressure

Distinguish an overloaded operation queue from a full journal or a memory admission rejection. Runtime backpressure
limits in-flight operations and queued operations before the logical cache request reaches local or clustered
mutation paths. A request rejected at that gate has not appended a journal record or changed cache state.

Check rejection counts, queue wait, and operation latency together. Reduce the offered concurrency or rate first. If
adjusting limits, change one setting at a time and check whether queue growth, p99, and rejection rate improve.
Larger queues can move the failure from admission to request deadlines.

See [Backpressure settings](configuration.md#backpressure) for scope and defaults, [Metrics
ownership](diagnostics.md#metrics-ownership) for instruments, and [client retry rules](bootstrap-client-failover.md)
for what callers observe.

## Backup

A recoverable backup contains one stopped node's complete persistence set. Copy the journal, snapshots, manifest,
and, for a replicated node, the topology stamp and replica-group storage together. Keep the node settings, package
versions, and serializer configuration with the copy.

1. Drain or stop traffic to the node and let in-flight work finish.
2. Stop the process. Verify the data directory is no longer held by that node.
3. Copy the whole directory to separate storage and verify the expected files are present.
4. Record the backup time and node identity. Test an RF=1 restore in isolation.

An RF>1 backup is useful for diagnosis and preservation. It is not a procedure for rolling an individual live replica back.

<!-- markdownlint-disable-next-line MD033 -->
<a id="snapshot-artifacts-and-memory-pressure"></a>

## Snapshot Memory Pressure

Background snapshots still run under critical memory pressure. Snapshot capture holds entry references, so it
requires transient memory proportional to the number of entries. The snapshot gives retention a newer replay floor
and can unblock a full journal.

A `.tmp` file is an unpublished artifact. Check that the node is stopped before cleaning an orphaned temporary file.
A completed `.bsqx` can also be left behind by an interrupted manifest update; it is not the active recovery
snapshot unless the manifest names it. Leave completed snapshots and journal segments to the normal retention pass.

Reserve disk space for the snapshot being built as well as the published one and the journal tail. See [Publish semantics](snapshot-format.md#publish-semantics).

## Restore

Use this procedure for RF=1. A restore returns the node to the state at backup time. Keep the node identity, package format, and serializer compatible with the backup.

1. Stop the node and move the current directory aside without deleting it.
2. Copy the complete backup into place and verify ownership and write access.
3. Start with the matching persistence and serialization settings. Inspect recovery logs and wait for readiness.
4. Read known keys before reopening application traffic.

On failure, preserve both copies and the logs. For RF>1, do not join an older backup to the live group. Keep the
failed directory and follow [replica-group startup](clustering.md#starting-a-replica-group) and [state
transfer](#state-transfer). Those procedures require enough surviving state; they do not promise recovery after a
majority loses its data.

## Recovery

Capture the first recovery failure rather than only the final startup exit. Preserve `man-current`, the journal
segments, and their snapshot references. Inspect a stopped copy with the [startup
procedure](storage-maintenance.md#inspect-a-startup-failure).

Recovery stages snapshot entries before publishing them in memory. An unsupported snapshot version stops startup.
For other snapshot load failures, the node can replay from a clean state only if the required journal range remains.
If it does not, startup fails. Do not change the manifest to skip a snapshot or remove a damaged segment to force
recovery.

Check recent package or serializer changes and the [format rules](snapshot-format.md). For a single node, restore a
known compatible copy. For a replicated node, investigate group readiness and recover through the replica protocol.

## State Transfer

If a follower needs log entries the leader has compacted, the leader can send the group state and resume catch-up at
its log boundary. It repairs one follower at a time. See the [protocol
sequence](architecture/replication-consensus.md#state-transfer).

During an incomplete copy, `/health/ready` returns 503, `replica_readiness` identifies the group, and `doctor`
reports `member incomplete`. A seeded incomplete copy can still vote; it neither campaigns nor accepts entries until
repaired. An unseeded copy on a lost disk is different and does not vote.

| Signal | What to inspect |
| --- | --- |
| Leader events 4068, 4069, and 4070 | Transfer start, completion or refusal to capture. Compare group, follower, index, and term. |
| Follower events 4064–4067 | Receive, completion, drop reason, or message refusal. |
| `squirix_replication_state_transfers_total` | Filter by group and inspect `outcome` and `reason`. See [Diagnostics](diagnostics.md#state-transfer-metrics-and-events) for categories. |
| `follower_refused` | Check `reason` for a busy transfer, unavailable log, topology mismatch, checksum failure, or journal space. |
| `ceiling_unavailable` or `superseded` | Check the other members and their terms. After disk loss the leader must obtain enough answers before repairing the unseeded copy. |

At the follower's 80% journal high-water mark the leader can retry the same step while snapshots free space. Event 4083
identifies this wait. If the wait ends with `journal-full`, inspect snapshot failures and follow [Journal disk quota](#journal-disk-quota).
A transfer can also leave the follower in critical memory pressure: replica apply does not shed already committed data
through normal write admission. See [Memory pressure](#memory-pressure).

## Acorin Backing Store Pressure

If the server reports that Acorin has no space for a write, check free space and write access on the server process's temporary
volume. Compaction can temporarily charge both the old and replacement files against the backing store budget.
See [Acorin storage engine](architecture/acorin.md#temporary-files-and-disk-pressure) for the quota and recovery behavior.

## Activated Topology Stamp

Read the mismatch named in the error. The activated directory records replica count, configuration generation, and
topology fingerprint. A stamped RF>1 directory cannot be opened as an RF=1 node.

1. For an unintended change, restore the matching configuration and compatible binaries.
2. For an intended topology change, follow a documented migration. If none is supported, use separate empty directories and preserve the original ones.
3. Run `doctor` on a stopped copy to compare the stamp against the effective settings.

See the [stamp reference](configuration.md#activated-topology-stamp-topologystamp) for its inputs and startup checks.

## Upgrade

Read the release notes for the source and target versions. Treat a rolling upgrade as unsupported unless the release
documents compatibility. Back up every node before replacing packages.

- **RF=1:** validate recovery using an isolated backup copy and the target version. Verify representative reads and writes.
- **RF>1:** run the target `doctor` against a stopped copy. Do not start the copy with a live node's identity. Treat
  a topology fingerprint mismatch as an incompatibility until you have a documented migration.
- **Supported rolling upgrade:** change one node at a time. Wait for readiness, check backlog and snapshot age, and
  inspect transport and serializer errors before moving to the next node.
- **Incompatible version without migration:** plan a stopped cutover to an empty deployment. Preserve the old binaries and directories for rollback.

After startup, verify health on the management listener and required JWT behavior on remote cache and diagnostics connections. Reopen traffic after the checks pass.

### Move to a 0.3 dynamic deployment

Bootstrap the Squirix 0.3 deployment on fresh volumes. Preserve the 0.2 binaries and volumes so the original deployment can
be brought back with its original data. Confirm that clients connect and can write and read through both configured
protocols before switching traffic. Follow the [0.3 breaking changes](release-notes/v0.3.0.md) and
[single-slot failover procedure](architecture/dynamic-cluster.md#verify-catch-up-promotion-and-failover).

## Escalation Checklist

Attach the node and package versions, OS and runtime, serializer, node ID, peer list, and relevant [effective settings](configuration.md).
Include readiness details, the storage file inventory, the earliest recovery or transport error, request IDs, and actions already taken.
Keep the original directory available for diagnosis.
