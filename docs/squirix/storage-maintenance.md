# Storage Maintenance

<!-- description: Inspect a persistent node that fails to start and choose a recovery procedure before changing its files. -->

If a persistent node fails to start, capture its startup error and run configuration diagnostics with the same
settings. The node handles snapshots and journal retention online. Choose a recovery procedure before changing
files in the data directory.

Acorin also uses working files on the server process's temporary volume.
See [Acorin disk pressure](architecture/acorin.md#temporary-files-and-disk-pressure) to identify which volume is filling.

## Automatic Journal Retention

First establish whether disk usage comes from the journal tail, snapshots, or replica logs. The local journal quota
applies to retained journal segments. After publication, retention can remove the segments covered by the new replay
floor; it does not count snapshots against that journal quota.

If `/health/ready/details` reports `retentionCleanup`, check the error and filesystem access before attempting
recovery. See [Journal disk quota](operational-runbook.md#journal-disk-quota) for the admission symptoms and
[Persistence](persistence.md#journal-retention) for the cleanup order.

<!-- markdownlint-disable-next-line MD033 -->
<a id="inspect-a-startup-failure"></a>

## Diagnose Startup Failures

1. Save the startup error, logs, package version, and effective settings.
2. Stop the process and copy the complete directory. Preserve the original. Keep an RF>1 copy isolated from the live group.
3. Check that `data-copy` exists and points to the intended copy. Then use the same settings for both checks.

```bash
squirix-server validate-config --settings appsettings.json --strict
squirix-server doctor --settings appsettings.json --persist --data-dir data-copy
```

Read the data path, port checks, access-probe result, and replica-state diagnostics. `doctor` may create a missing
directory and writes then deletes a small probe file. An access failure can appear in the output even if the process
returns success.

Neither command reads every journal frame or snapshot record. A passing result confirms the checks it ran, not an end-to-end recovery.

## Recovery Boundaries

Use the [RF=1 restore procedure](operational-runbook.md#restore) for an isolated single-node backup. For a
replicated node, preserve its failed state and follow the [replica
procedure](clustering.md#starting-a-replica-group). An older directory can contain votes or a log that are no longer
valid for the live group.

The public CLI has no `inspect`, `compact`, or `repair` commands for rewriting storage. Keep the manifest, log,
snapshots, and persisted election state intact until you know which recovery procedure applies.

## Data Directory Contents

Inventory the [persistence files](persistence.md#on-disk-layout) and include them all in the
[backup](operational-runbook.md#backup). To identify an artifact without changing it, use the
[journal](journal-binary-format.md), [manifest](manifest-format.md), and [snapshot](snapshot-format.md) references.
