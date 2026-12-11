# Diagnostics and Health

<!-- description: Use readiness responses, metrics, and traces to find out why a node cannot serve a request. -->

If a process is running but a request fails, check readiness before investigating request latency or application
code. Use this reference to interpret health responses, metrics, and traces. See
[Observability](observability.md) for an overview of the signals.

## Health Routes

Read these endpoints from the HTTP or HTTPS management listener. Use the URL reported by the server.

| Route | Question it answers |
| --- | --- |
| `/health` | Does the management listener answer its compatibility probe? |
| `/health/live` | Is the process alive? |
| `/health/ready` | Can this node serve traffic now? |
| `/health/ready/details` | Which recovery, replica, or resource measurements explain its state? |

The detail endpoint has its own access check. See [Security](#security) and use the [runbook](operational-runbook.md#diagnostics)
when a probe fails.

## Readiness Details

`GET /health/ready/details` returns a JSON payload with:

- `journalBacklogOps` (persistence enabled): journal operations not covered by the latest snapshot watermark
- `snapshotAgeSeconds` (persistence enabled): age of the latest snapshot, or `null` if no snapshot exists
- `snapshotInFlight` (persistence enabled): whether a snapshot is currently running
- `clientPool.configured`: currently always `true` (client pool wiring is always present in the node host)
- `clientPool.peers`: configured peer count from topology (`Peers.Length`)
- `coordination.leases`: `configured`, `active`, `pendingGrants`, `pendingReleases`
- `coordination.watches`: `configured`, `active`, `droppedEvents`, `bufferedEvents`
- `memoryPressure.state`: `normal`, `high`, or `critical`, based on configured limits and the estimated bytes the node holds.
  The `memoryPressure` section appears when [memory accounting](configuration.md#memory-pressure-squirixsettingsjson) is enabled.
- `memoryPressure.maxEstimatedCacheBytes`: resolved estimated byte limit (explicit setting or 80% RAM default); it bounds
  every copy the node holds
- `memoryPressure.estimatedCacheBytes`: current approximate bytes of every entry the node holds, follower copies and
  recovered entries included
- `memoryPressure.entryCount`: current number of those entries
- `memoryPressure.rejectedWriteCount`: number of memory admission rejections recorded since process start for this
  accounting instance
- Metric `squirix_memory_rejections_total` (tags `node`, `operation`, `reason`) counts the refusals. `reason` is
  `critical_pressure` when this node is already under critical pressure, `estimated_limit` when the write itself would
  bring it there, `unknown_size` for a write whose growth cannot be bounded, and `replica_pressure` when a member of the
  group that owns the key reported critical pressure to this leader.
- `memoryPressure.writeRejectionActive`: currently always reported as `true` (not gated on critical pressure).
  Use `memoryPressure.state` (`critical`) plus `rejectedWriteCount` / client `MEMORY_PRESSURE` signals for admission
  state; do not treat this boolean as a live rejection latch.
- `journalDisk` (persistence enabled): journal on-disk size pressure for the configured `JournalMaxTotalBytesMb` cap —
  `state` (`normal` / `high` / `critical`), `maxBytes`, `usedBytes`, `highWaterBytes` (80% soft mark), and
  `writeRejectionActive`. At the soft mark, ordinary writes that fit under the hard cap can continue. The node
  can trigger a snapshot and pause incoming replica state transfer. A durable append that would exceed the hard
  cap fails with `JOURNAL_DISK_QUOTA`. Quota pressure alone does not change `/health/ready`. See
  [Journal disk quota](operational-runbook.md#journal-disk-quota) for thresholds and operator actions.
- `retentionCleanup` (persistence enabled): retention cleanup readiness aggregates —
  `degraded`, `consecutiveWriteFailures`, `recentFailureCount`, `lastFailureUtc`.
- `replicaGroups` (RF>1): one entry per member group log (a replica group this node belongs to) — `groupId`, `logBytes` (size of the active group log file),
  `retainedEntries` (entries in the group log), and `snapshotIndex` (last index the group snapshot covers, `0` without
  one) — and `copies`: on the leader of the group while its commit coordinator runs, one entry per other copy — `nodeId`, `state` (`recovering`,
  `catching-up`, or `ready`; only `ready` counts toward the write quorum), and `lagEntries` (how far the copy is behind
  the leader's last log index, by the highest index it acknowledged to the running commit coordinator or reported when it was admitted). `copies` is empty on a node that does not
  lead the group, and on a leader whose commit coordinator has not started. Observability only: a growing log or a lagging copy does not change `/health/ready`. See
  [group log compaction](architecture/replication-consensus.md#group-log-retention-and-compaction).

Readiness behavior (`GET /health/ready`):

- The route is the machine readiness probe for schedulers and load balancers.
- When persistence is enabled, `journal_recovery` is **Unhealthy** until journal startup recovery opens the gate.
  Ephemeral nodes omit journal recovery checks.
- `journal_maintenance` is **Unhealthy** while the journal pipeline is latched as failed (for example after a failed
  fsync or flush; the node cannot commit until restart), or after a fatal
  snapshot trigger failure (a snapshot failure the node cannot recover from; the service stops taking snapshots and the
  description asks for a restart). The check description names the latched failure type and message.
- `journal_maintenance` is **Degraded** while snapshots keep failing with a failure that can pass (for example a full
  disk): the description reads `snapshots failing: <n> in a row, last <Type>: <message>`. The node stays up and serves,
  logs one `Error` line per failed attempt, and retries with an exponential backoff of up to 60 seconds; a successful
  snapshot returns the check to **Healthy**. The gauge `squirix_snapshot_consecutive_failures{node}` reports the same
  count and is `0` while snapshots succeed.
- `journal_maintenance` is **Degraded** while one journal segment I/O call (a write or a flush) has been in progress
  for at least 5 seconds (for example a stalled disk): commits wait until it returns. The check description names the
  operation and how long it has been running; the check returns to **Healthy** once the call completes. A latched
  failure (**Unhealthy**) takes precedence. A **Degraded**
  readiness answers HTTP `200` with the body `Degraded` (**Healthy** answers `200` with `Healthy`, **Unhealthy** `503`
  with `Unhealthy`): a probe that checks only the status code does not see it.
- `ring_agreement` is **Unhealthy** once the node detected a cluster ring mismatch with a peer and refuses cache operations until it is restarted. The check
  description, which names the peer and the side that detected the mismatch, appears in the health-check log entry
  (repeated at `Error` on each probe), not in the HTTP body. See [clustering.md](clustering.md#ring-agreement).
- **Normal** and **high** memory pressure do **not** fail
  readiness by themselves.
- **Critical** memory pressure does **not** flip readiness to unhealthy in the current host: operators rely on
  `/health/ready/details` (`memoryPressure`) and metrics for visibility. Treat **critical** plus rising
  `rejectedWriteCount` as a capacity incident; see [operational-runbook.md](operational-runbook.md).
- Check `journalDisk` on `/health/ready/details` when durable writes fail with `JOURNAL_DISK_QUOTA`. See
  [Journal disk quota](operational-runbook.md#journal-disk-quota) for cleanup steps.

Privacy and bounds:

- This payload intentionally exposes **only aggregates** produced from `IMemoryUsageAccounting`, which reads the
  totals the node's local cache records. It does **not** include raw keys, values, serialized
  value previews, or per-cache/per-entry listings.
- User-controlled cache names are **not** enumerated here.

Current limitation:

- `coordination.leases` and `coordination.watches` both report `configured = false` and zero counters because lease and
  watch coordination metrics are not exposed by the squirix node host. Do not treat the nested counters as live
  coordination state.

This route is a readiness/diagnostics payload, not a complete observability surface.

Access control matches `/metrics`: loopback clients may scrape anonymously; remote clients must authenticate with
a valid JWT bearer token accepted by the server. A remote unauthenticated request receives `401`, including when JWT
authentication is not configured. `/health`, `/health/live`, and `/health/ready` stay anonymous for probes.

## Logical Operation Tracing

Use the `Squirix` activity source to correlate logical cache calls. An activity name such as `squirix.cache.get` or
`squirix.cache.try_add` identifies the operation. The tracing decorator wraps validation, so a rejected invalid request
can still produce a span. Trace data does not change cancellation or write behavior.

The operation and result tags are intended for bounded grouping. Do not infer that a trace contains the application value
or the exact key. Follow the transport and owner spans to see where a routed request spent its time.

## Metrics Ownership

Generic logical cache operation metrics (`squirix_ops_total`, `squirix_op_latency_seconds`) are recorded by
`MetricsCacheDecorator<T>`. Operation names and result categories use shared server classifiers (`CacheOperationNames`,
`CacheOperationResults`, `CacheOperationClassifier`). `MetricsCacheDecorator<T>` bridges `ILogicalNamespacedCache<T>` to
`CacheMetrics.RecordOperation` using those types.

These instruments describe logical cache operations only and use bounded `operation` / `result` labels on the
`Squirix` meter. They also record a `cache` tag internally for debugging through OpenTelemetry and other
`MeterListener` exporters. The HTTP `/metrics` public scrape profile strips `cache` and `exception_type` before export.

Missing reads are reported as `not_found` when the API shape can distinguish them (`GetValueAsync`, `GetEntryAsync`, and
remove paths). Use `GetValueAsync` or `GetEntryAsync` when metrics need miss classification.

Replica group log metrics are owned by `ReplicationMetrics`. The readiness probe refreshes the per-group gauges
`squirix_replication_log_bytes`, `squirix_replication_log_retained_entries`, and `squirix_replication_snapshot_index`
(labels `node`, `group`). The owner's maintenance pass counts `squirix_replication_log_compactions_total` with a
closed `outcome`: `compacted`, or `compacted_past_follower` when the log reached `ReplicaLogRetentionMaxMb` and was
compacted while a follower is not ready or stayed behind the commit index, which takes that follower out of the write
quorum. A pass whose outcome changes to the latter also logs `4071` (warning); that follower is repaired by catch-up or a
state transfer. Past the limit, `follower_behind` means that dropping the follower would cost the write majority, or that it
was behind only under the commit gate. When its group log reached a threshold but was not compacted, the pass counts
`squirix_replication_log_compaction_skipped_total` with a closed `reason`: `follower_not_ready`, `follower_behind`, `pending_apply`, `uncommitted_tail`, `unresolved_outcome`,
`not_ready`, `snapshot_too_large`, or `busy`. The owner counts the entry catch-up sessions it runs for lagging followers in
`squirix_replication_catch_up_sessions_total` with a closed `outcome`: `caught_up`, `compacted`, `diverged`,
`stale_term`, `refused`, `unreachable`, `corrupt`, `aborted`, `incomplete`, or `unseeded`.
A replica group log record whose effect contradicts its outcome, or that cannot be decoded, is never applied; each refusal
is logged at error level and counted by `squirix_replication_inconsistent_records_total` (labels `node`, `group`).
The readiness probe also refreshes `squirix_replication_idempotency_capacity_evictions_total` (labels `node`, `group`):
the group idempotency outcomes the node gave up to make room, by count or by bytes, before they expired, since the group log was opened. Outcomes
that expire are not counted. Under the default policy the minimum retention equals the 30-second retry window and expiry runs before room is made,
so this count stays 0: an overloaded group shows only in `squirix_replication_idempotency_refusals_total`. The count grows only when the minimum retention is
set below the retention.
The gauge `squirix_replication_idempotency_outcome_bytes` (labels `node`, `group`) reports the bytes the group
idempotency outcomes and the writes in flight are charged against their 48 MiB bound.
The counter `squirix_replication_idempotency_refusals_total` (labels `node`, `group`) counts the new operations a led group refused
retryably (`TOO_MANY_REQUESTS`, `replica_idempotency_capacity`) because its idempotency state was full of outcomes younger than the 30-second retry window.

The leader of a group also reports its view of the other copies, refreshed by the readiness probe; a node that does not lead
a group reports no peer series for it:

- `squirix_replication_lag_entries` (labels `node`, `group`, `peer`): how many entries each other copy is behind the last
  log index of the leader, by the highest index the leader knows the copy holds. A copy that is recovering or catching up
  counts from its last verified report, or from zero when it has none, which makes its lag the whole log.
- `squirix_replication_quorum_available` (labels `node`, `group`): `1` while a majority of the copies, the leader's own
  included, are ready and count toward the write quorum, `0` when the group cannot commit a write. A group at `1` with exactly
  a majority ready is one failure away from `0`. It says a ready majority exists; the group takes writes only while
  `squirix_replication_leader_authority` is also `1`.
- `squirix_replication_leader_authority` (labels `node`, `group`): `1` only while the node leads the group and holds write
  authority, `0` otherwise, including a leader whose leader-term entry is not committed yet.

The histogram `squirix_replication_commit_batch_size` (labels `node`, `group`) records, for each commit round of a group the node leads, how
many writes it carried. Writes that arrive while a commit runs are submitted together with one local append and one majority, so under load
the size grows; a write that commits alone records `1`. A round refused before its append is recorded too, so the histogram describes how
writes were grouped, not how many committed.
The counter `squirix_replication_unknown_commit_total` (labels `operation`, `scope="replication"`) counts the commits that
ended with an unknown outcome (`COMMIT_OUTCOME_UNKNOWN`) after the local append, by the kind of record: `user_mutation` or
`expiration`. An expiry run counts once; of a batch of writes, each write whose outcome is unknown counts once. The affected operation may
still commit. On a replicated deployment, a raw binary client can retry the identical request under the same operation identifier within the
[documented replay window](api.md). The public SDK does not expose an operation-id parameter: repeating an `ICache<T>`
mutation creates a new identifier, and `COMMIT_OUTCOME_UNKNOWN` is not automatically retried or failed over.
Reconcile the outcome with application state before deciding whether to issue another mutation; do not blindly repeat it.

<!-- markdownlint-disable-next-line MD033 -->
<a id="state-transfer-metrics-and-events"></a>

### State Transfer Telemetry

The leader counts every state transfer it attempts, and every capture it declines, in
`squirix_replication_state_transfers_total` (labels `node`, `group`, `outcome`, `reason`). `outcome` is `transferred`,
`capture_not_leading`, `capture_pending_apply`, `capture_unresolved_outcome`, `capture_nothing_applied`,
`capture_not_ready`, `capture_snapshot_too_large`, `follower_refused`, `unreachable`, `superseded`, `aborted`, or
`ceiling_unavailable` (a follower that lost its disk, and too few members answered with their term), or `yielded` (the follower
stalled on a busy journal while other followers waited for their repair; no cooldown, and it is tried again on a later pass);
`reason` is the refusal code of the follower for `follower_refused` and empty otherwise; `journal-full` means the follower journal
stayed at its high-water mark for the whole stall budget (5 minutes without an accepted reply), or its snapshots failed for good.
The leader then waits before it tries that follower again: 30 seconds, doubling up to 10 minutes, and starting over after a
completed transfer.

Log events, in the `Squirix.Server` categories of the sender and the receiver:

- `4068` (information): the leader starts a transfer to a follower.
- `4069` (information): the leader ended the transfer, with the outcome, the duration, the entries and the bytes.
- `4070` (debug): the leader did not start a transfer and retries on the next pass.
- `4072` (information): before repairing a follower that lost its disk, the leader read the term ceiling: how many
  members answered with their term, how many it needs, and the highest term.
- `4083` (information): the leader paused a transfer because the journal of the follower is at its high-water mark; it sends the
  same step again until the journal has room. Logged once per pause.
- `4064` (information): the follower began receiving a transfer.
- `4065` (information): the follower completed the copy at the transferred index.
- `4066` (warning): the follower dropped the transfer; the copy stays as it is.
- `4067` (debug): the follower refused a transfer message, with the refusal code.
- `4084` (debug): the follower refused a transfer step as journal-busy, because its node journal is at the high-water mark.

See the [runbook](operational-runbook.md#state-transfer) for what to do when transfers keep failing.

Memory-pressure metrics require both metrics collection and [memory accounting](configuration.md#memory-pressure-squirixsettingsjson).
`MemoryPressureMetricsService` and the admission policy produce them. Journal, snapshot, recovery,
manifest, and storage health metrics remain owned by the storage layer (`JournalCoordinator`, `JournalReader`,
`Coordinator`, `JournalMetricsExporterService`, and related storage services).

Backpressure metrics are owned by `Gate` and exposed through the `Squirix` meter as runtime cache-operation
admission diagnostics. `BackpressureCacheDecorator<T>` applies this policy before logical reads and writes enter memory
admission, clustered routing, journal append, memory mutation, memory accounting, or idempotency outcome updates.
Cache transport adapters keep transport-specific protection and map runtime backpressure failures to
`ResourceExhausted`; they do not own duplicate logical cache-operation backpressure. Keep these signals separate from
memory-pressure metrics: backpressure describes request concurrency, queueing, slowdown, and rate-limit pressure, while
memory pressure describes estimated cache working-set capacity.

Runtime validation is owned by `ValidationCacheDecorator<T>` in the hosted cache pipeline. **Cache names** from clients
follow the same boundary: invalid names fail before memory admission, generic operation metrics, journal append, memory
accounting, and local mutation. `LocalCache<T>` may still keep defensive invariants for direct construction,
recovery/trusted replay, and internal data-structure correctness, but it is not the hosted validation policy owner.

<!-- markdownlint-disable-next-line MD033 -->
<a id="metrics-route"></a>

## Metrics Route

Serve Prometheus metrics from the management listener by enabling collection and the exporter separately. Use
`squirix-server run --metrics` plus [Prometheus settings](configuration.md#prometheus-metrics-squirixsettingsjson).
The default route is `/metrics`. Use the same authentication rules as readiness details.

If a scrape is empty or missing, check that collection and the exporter are both enabled, that the path and origin
match the management listener, and that remote requests present a valid bearer token.

<!-- markdownlint-disable-next-line MD033 -->
<a id="metrics-loopback-trust"></a>

<!-- markdownlint-disable-next-line MD033 -->
<a id="loopback-trust-and-multi-tenant-hosts"></a>

### Loopback and Tenancy

A process on the same host can scrape a loopback management address without credentials. This can expose operational
state to another local tenant. Use that profile only when local processes are trusted.

If you need per-scraper access control, disable HTTP metric export and use an authenticated telemetry path. If the
exporter is enabled, control reachability and use the configured bearer credentials for remote requests. A separate
bind address changes reachability but does not give different loopback processes separate identities.

<!-- markdownlint-disable-next-line MD033 -->
<a id="scrape-privacy-model"></a>

### Scrape Privacy Model

The HTTP scrape aggregates away `cache` and `exception_type`. It retains bounded dimensions such as operation and
result. The HTTP profile is fixed. Use the local meter through an appropriate exporter for the richer instrument
view.

## Security

The compatibility, live, and ready probes are anonymous on the management listener. Readiness details and metrics
also allow same-host loopback access. Remote requests to those protected routes receive 401 without a valid JWT.
Application cache connections use their own [authentication exchange](security/connection-authentication.md).

Review [loopback trust](#metrics-loopback-trust) before enabling export on a shared host.
