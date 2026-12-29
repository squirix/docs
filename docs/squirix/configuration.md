# Configuration

Start with the settings file the node actually loads. A change in the wrong file has no effect, and an invalid
combination can stop startup. Check [file discovery](#file-discovery), then look up a setting together with its
default and the modes where it applies.

Squirix 0.3 uses a shared genesis manifest to bootstrap initial voters and seed addresses to admit new nodes.
See [dynamic cluster setup](architecture/dynamic-cluster.md) for the settings and a fresh-volume walkthrough.

## File Discovery

The SDK and host look for `appsettings.json` in the working directory, then `AppContext.BaseDirectory`. Use
`--settings PATH` on the standalone host when the path is part of the installation. Validate the same file before
starting. Mount that file read-only in containers.

Keep `Squirix:Client` in the application settings. Put `Squirix:Cluster` and optional node sections in the selected
base server file. Environment-specific settings override logging. When migrating `Squirix.settings.json`, move its
`Squirix` object into the base file and update the CLI or mount path.

Run `squirix-server validate-config --settings appsettings.json --strict` and address the first reported failure.

## Background TTL Cleanup

Set `Squirix:Cluster:ExpirationSweepIntervalMilliseconds` to a positive number of milliseconds to enable the sweep.
The default, `-1`, disables background cleanup. Reads and writes still apply their expiration rules. See [replicated
expiry](architecture/replication-consensus.md#expiry) for the cluster path.

## Server Logging

The default console threshold is Warning. Use `Logging:LogLevel:Default` in the server settings to change it, for
example to `Information` while investigating an incident. Record environment-specific overrides when comparing logs
between nodes.

<!-- markdownlint-disable-next-line MD033 -->
<a id="remote-client-squirixclientoptions"></a>

## Remote Client Options

List reachable addresses of the same deployment in the application's settings:

```json
{
  "Squirix": {
    "Client": {
      "Endpoints": ["https://cache-a.example.internal:5001", "https://cache-b.example.internal:5001"]
    }
  }
}
```

Connect using that file:

```csharp
await using var client = await SquirixClient.ConnectAsync();
```

Use `ConnectFromSettingsAsync` when you also need to supply a serializer or a token provider. For an entirely code-based configuration, use a URI or callback with `ConnectAsync`.

| Member                   | Purpose                                                                                                                                              |
| ------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------- |
| `Endpoints`              | Bootstrap server URLs (HA front door, not shards). See [bootstrap client failover](bootstrap-client-failover.md).                                    |
| `BearerTokenProvider`    | Supplies a JWT when a new physical cache connection authenticates; reconnect and renewal can invoke it again.                                        |
| `Serializer`             | Per-session `ISquirixSerializer`; null uses default JSON for that client. See [serialization](serialization.md).                                     |
| `JsonSerializerContexts` | Source-generated metadata for application value types used by the default serializer. See [Serialization](serialization.md#application-value-types). |

This example reads a token from the environment. For a long-running client, replace that lookup with a provider that can refresh credentials on reconnect.

```csharp
using System;
using System.Threading;
using System.Threading.Tasks;
using Squirix.Client;

using var timeout = new CancellationTokenSource(TimeSpan.FromSeconds(15));
var cancellationToken = timeout.Token;

await using var client = await SquirixClient.ConnectAsync(
    options =>
    {
        options.Endpoints.Add(new Uri("https://cache-a.example.internal:5001"));
        options.Endpoints.Add(new Uri("https://cache-b.example.internal:5002"));
        options.BearerTokenProvider = static _ =>
        {
            var token = Environment.GetEnvironmentVariable("SQUIRIX_CLIENT_JWT");
            if (string.IsNullOrWhiteSpace(token))
                throw new InvalidOperationException("SQUIRIX_CLIENT_JWT is not set.");

            return new ValueTask<string>(token);
        };
    },
    cancellationToken);
```

<!-- markdownlint-disable-next-line MD033 -->
<a id="memory-pressure-squirixsettingsjson"></a>

<!-- markdownlint-disable-next-line MD033 -->
<a id="memory-pressure-appsettingsjson"></a>

## Memory Pressure

[Acorin](architecture/acorin.md) uses a shared resident value budget and temporary files even when memory accounting is disabled.
The accounting switch controls cache memory accounting independently of those storage budgets.

Cache memory accounting is disabled by default. Enable it with `squirix-server run --memory-accounting` or
set `SquirixServerOptions.MemoryAccountingEnabled` before starting an embedded node. An explicit host option takes
precedence over `SQUIRIX_MEMORY_PRESSURE_ACCOUNTING_ENABLED`, which overrides `memoryAccountingEnabled` in the
`Squirix:MemoryPressure` section in the selected settings file. Restart the node to apply the setting. Enable accounting on each node
that should participate in memory pressure admission. The `--metrics` flag controls metrics collection independently.
Use `squirix-server doctor --settings PATH --cache-eviction memory` to check the same file and eviction settings as
`run`. Include `--memory-accounting` in both commands when enabling accounting from the command line.

With accounting enabled, the node may reject **growing** writes under critical estimated memory usage before
durable journal append. Cache calls return **`ResourceExhausted`** with pressure details. The binary transport
applies its payload and concurrent extended-request buffer limits in both modes.

| Field                              | Type  | Default                        | Validation                                                                                          |
| ---------------------------------- | ----- | ------------------------------ | --------------------------------------------------------------------------------------------------- |
| `memoryAccountingEnabled`          | bool  | `false`                        | JSON boolean                                                                                        |
| `MaxEstimatedCacheBytes`           | long? | `80%` of available process RAM | unset uses the RAM default; when set must be `> 0` and `<= 80%` of available process RAM at startup |
| `HighPressureThresholdPercent`     | int   | `80`                           | `(0, 100]`                                                                                          |
| `CriticalPressureThresholdPercent` | int   | `95`                           | `(0, 100]`, must be `>` `HighPressureThresholdPercent`                                              |

Available process RAM is read from `GC.GetGCMemoryInfo().TotalAvailableMemoryBytes` at startup (in containers this is
usually the pod memory limit). Legacy JSON fields such as `enabled` and `rejectWritesOnCriticalPressure` are ignored.

The pressure percentages are relative to `MaxEstimatedCacheBytes`, not to process RAM. With the defaults, high pressure
starts at 64% of available process RAM (`80%` of the `80%` budget), and critical pressure at 76% (`95%` of that budget).
Admission also checks the estimated size after a growing write: it may reject a write that would reach critical pressure
even when current usage is below the threshold. With key-count eviction, admission checks the incoming entry before the
cache removes the eviction victim. An insertion can therefore be refused even if the two entries have the same size.
The budget applies to estimated cache entries. Process memory also includes the runtime and other server components.

The estimated bytes and the entry count cover every entry the node holds: the groups it leads, the copies it holds as a
follower, and the entries recovered at start. `MaxEstimatedCacheBytes` bounds all of it, so a node that holds several
copies admits less led data for the same value; raise it for the replication factor. Only client writes for led groups are
refused, and only when they grow memory. A follower always applies a committed entry, and recovery always inserts, even
past the limit; removes and writes that shrink an entry always pass.

A node at critical pressure also reports it to the leaders of the groups it follows, which refuse growing writes for those
groups while the report is less than an election timeout old, because every copy of a group holds the same entries.
With metrics collection enabled, these `ResourceExhausted` responses count under `squirix_memory_rejections_total` with
`reason="replica_pressure"`; see [operational-runbook.md](operational-runbook.md#memory-pressure).

The estimate of an entry includes the cache's own bookkeeping for it, the index of expiration deadlines too: an entry with
an expiration counts about 64 bytes more than the same entry without one.

Example fragment:

```json
{
    "Squirix": {
        "MemoryPressure": {
            "memoryAccountingEnabled": true,
            "maxEstimatedCacheBytes": 1073741824,
            "highPressureThresholdPercent": 80,
            "criticalPressureThresholdPercent": 95
        }
    }
}
```

## Cluster Settings

Configure the same topology on all peers, with a local node ID and URI for each server. The CLI and embedded
file-based host read the `Squirix:Cluster` section into the same options model.

| Field                      | Type     | Default                                | Validation                                                                                                                                                                            |
| -------------------------- | -------- | -------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `NodeId`                   | string   | loader fallback                        | Required, non-empty, maximum 128 characters; with `ReplicaCount` above 1 also at most 125 UTF-8 bytes (it names a replica group directory)                                            |
| `ClusterId`                | string   | loader fallback                        | Required, non-empty, maximum 128 characters                                                                                                                                           |
| `Uri`                      | URI      | loader fallback                        | Absolute `tcp` (with port) or `https` origin URI (max 2048); rejects `http://`; no credentials, path, query, or fragment                                                              |
| `VirtualNodes`             | int      | `128`                                  | `> 0` and `<= 16384`                                                                                                                                                                  |
| `ReplicaCount`             | int      | `1`                                    | `1..5`, at most the peer count; RF>1 needs persistence, cluster mTLS, and `ReplicationEnabled`; see the [topology stamp](#activated-topology-stamp-topologystamp)                     |
| `ConfigurationGeneration`  | ulong    | `1`                                    | `> 0`; recorded in the [activated topology stamp](#activated-topology-stamp-topologystamp) on the first RF>1 start                                                                    |
| `ForwardConnectTimeout`    | TimeSpan | `00:00:00.500`                         | `>= 00:00:00.010` and `<= 00:00:00.500`, half of the leader refusal margin; see [forward connect timeout](#forward-connect-timeout-forwardconnecttimeout)                             |
| `AutomaticFailoverEnabled` | bool     | `false`                                | Elects a new group leader when the leader goes silent; requires `ReplicaCount` of at least 3 and `QuorumReadsEnabled`; see [automatic failover](#automatic-failover-and-quorum-reads) |
| `QuorumReadsEnabled`       | bool     | `false`                                | Confirms each read with a majority of its replica group; requires `AutomaticFailoverEnabled`; see [automatic failover](#automatic-failover-and-quorum-reads)                          |
| `Peers`                    | array    | runtime local-peer fallback when empty | When non-empty: must include local `NodeId`; peer ids and URIs must be unique; local peer `Uri` must match `Uri`; maximum 1024 peers                                                  |
| `Peers[].NodeId`           | string   | none                                   | Required, non-empty, maximum 128 characters; with `ReplicaCount` above 1 also at most 125 UTF-8 bytes (it names a replica group directory)                                            |
| `Peers[].Uri`              | URI      | none                                   | Same validation as `Uri`                                                                                                                                                              |
| `Backpressure`             | object   | see below                              | Optional; keys and validation are listed in [Backpressure](#backpressure)                                                                                                             |
| `Journal`                  | object   | see below                              | Optional; keys and validation are listed in [Journal](#journal)                                                                                                                       |

```json
{
    "Squirix": {
        "Cluster": {
            "ClusterId": "dev-cluster",
            "NodeId": "node-a",
            "Uri": "https://localhost:5001",
            "VirtualNodes": 128,
            "Peers": [
                { "NodeId": "node-a", "Uri": "https://localhost:5001" },
                { "NodeId": "node-b", "Uri": "https://localhost:5002" }
            ]
        }
    }
}
```

Validate the settings for each node before first startup. Use `--strict` to check the optional supported sections as well.

<!-- markdownlint-disable-next-line MD033 -->
<a id="hosting-options-squirixserveroptions"></a>

## Server Hosting Options

Pass these settings to `SquirixServer.StartAsync(options)` or load the equivalent `Squirix:Cluster` file section.

| Field                      | Type     | Default                  | Validation                                                                                                                                                                            |
| -------------------------- | -------- | ------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `ClusterId`                | string   | `cluster`                | Non-empty; validated with topology                                                                                                                                                    |
| `NodeId`                   | string   | `node`                   | Non-empty; validated with topology                                                                                                                                                    |
| `Uri`                      | `Uri`    | `tcp://localhost:5001`   | Absolute TCP or HTTPS URI                                                                                                                                                             |
| `Peers`                    | peers    | empty (local added)      | `SquirixServerPeerOptions` `NodeId` / `Uri` topology rules                                                                                                                            |
| `VirtualNodes`             | int      | `128`                    | `1..16384`                                                                                                                                                                            |
| `ReplicaCount`             | int      | `1`                      | `1..5`, at most the peer count; RF>1 needs persistence, cluster mTLS, and `ReplicationEnabled`; see the [topology stamp](#activated-topology-stamp-topologystamp)                     |
| `ConfigurationGeneration`  | ulong    | `1`                      | `> 0`; recorded in the [activated topology stamp](#activated-topology-stamp-topologystamp) on the first RF>1 start                                                                    |
| `ForwardConnectTimeout`    | TimeSpan | `00:00:00.500`           | `>= 00:00:00.010` and `<= 00:00:00.500`, half of the leader refusal margin; see [forward connect timeout](#forward-connect-timeout-forwardconnecttimeout)                             |
| `AutomaticFailoverEnabled` | bool     | `false`                  | Elects a new group leader when the leader goes silent; requires `ReplicaCount` of at least 3 and `QuorumReadsEnabled`; see [automatic failover](#automatic-failover-and-quorum-reads) |
| `QuorumReadsEnabled`       | bool     | `false`                  | Confirms each read with a majority of its replica group; requires `AutomaticFailoverEnabled`; see [automatic failover](#automatic-failover-and-quorum-reads)                          |
| `Backpressure`             | options  | see below                | `SquirixServerBackpressureOptions`; see [Backpressure](#backpressure)                                                                                                                 |
| `Journal`                  | options  | see below                | `SquirixServerJournalOptions`; see [Journal](#journal)                                                                                                                                |
| `PersistenceEnabled`       | bool     | `false`                  | Any boolean                                                                                                                                                                           |
| `ReplicationEnabled`       | bool     | `false`                  | Opt-in for RF>1 replication; RF>1 without it refuses startup                                                                                                                          |
| `WaitForRecovery`          | bool     | `true`                   | Any boolean; applies when persistence is enabled                                                                                                                                      |
| `DataDirectory`            | string?  | `null`                   | Optional path when persistence is enabled; requires `UsePersistence()`                                                                                                                |

Enable persistence with `UsePersistence("data")` or `--persist --data-dir data`. `--data-dir` on its own does not enable
persistence. Set replica count, configuration generation, and read/election options through the settings model; there
are no direct CLI overrides for those fields.

```csharp
var options = new SquirixServerOptions
{
    NodeId = "node-a",
    Uri = new Uri("https://localhost:5001"),
};
options.UsePersistence("data");
await using var server = await SquirixServer.StartAsync(options);
```

Once activated, a replicated directory verifies these settings against its
[topology stamp](#activated-topology-stamp-topologystamp).

<!-- markdownlint-disable-next-line MD033 -->
<a id="replication-opt-in-replicationenabled"></a>

### Enable Replication

Set `Squirix:Cluster:ReplicationEnabled` or `--enable-replication` for RF greater than one. The default is false.
Persistence and mTLS are also required; validation may report those first. RF=1 does not need this opt-in.

<!-- markdownlint-disable-next-line MD033 -->
<a id="automatic-failover-and-quorum-reads"></a>

### Failover and Quorum

Both switches default to false. With them off, the configured owner leads its group and serves from local state. If
that owner stops, there is no election to take over its range. With both on, eligible members can elect a new leader,
and a read must be confirmed by a majority.

Set both switches to the same value on every node. Enabling either requires RF of at least three and the usual
persistence, mTLS, and replication opt-in. The switches affect the fingerprint, so enable them on empty data
directories. Use `Squirix:Cluster:AutomaticFailoverEnabled` and `Squirix:Cluster:QuorumReadsEnabled`:

```json
{
    "Squirix": {
        "Cluster": {
            "ReplicaCount": 3,
            "ReplicationEnabled": true,
            "PersistenceEnabled": true,
            "AutomaticFailoverEnabled": true,
            "QuorumReadsEnabled": true
        }
    }
}
```

See [Clustering](clustering.md#automatic-failover) for the failure and readiness behavior.

<!-- markdownlint-disable-next-line MD033 -->
<a id="forward-connect-timeout-forwardconnecttimeout"></a>

### Forward Connect Timeout

Set `Squirix:Cluster:ForwardConnectTimeout` to bound the dial of a new peer connection, including resolution and each
resolved address but excluding the TLS handshake. The default is 500 ms, and the accepted range is 10–500 ms.

The call's remaining deadline still applies. A leader wait leaves a margin before the deadline; at most half that
margin is available to dial. A refused dial can report `owner_unreachable` before any peer request was sent. Repeated
forwards to a peer whose dial timed out can fail immediately during a short interval. A stalled TLS handshake or a
call with less time remaining can still end as a deadline.

<!-- markdownlint-disable-next-line MD033 -->
<a id="activated-topology-stamp-topologystamp"></a>

### Activated Topology Stamp

The first start of an RF>1 node with persistence enabled writes `topology.stamp` into the data directory. The stamp
records the activated topology:

- `ConfigurationGeneration`;
- `ReplicaCount`;
- the topology fingerprint, a SHA-256 digest over the cluster id, replica count, virtual nodes, configuration
  generation, the peer set (each peer's node id, client URI, and internode URI), the minimum cluster package version,
  the `AutomaticFailoverEnabled` and `QuorumReadsEnabled` switches, and the replication policy constants of the build.

Only RF>1 activation writes the stamp, and nodes without persistence never read it. Nothing rewrites the stamp after
the first RF>1 start: every later RF>1 start compares the configured topology with it and refuses startup on any
difference. An RF=1 start with persistence refuses any data directory that carries a stamp, because an RF=1 node would
ignore the replica group logs in it.

Changing the activated topology of an existing data directory is not supported in this release. That covers a new
`ConfigurationGeneration` or `ReplicaCount`, a changed peer set, cluster id, or virtual node count, a change to
`AutomaticFailoverEnabled` or `QuorumReadsEnabled`, and an upgrade to a
release whose minimum cluster package version or replication policy constants differ. Moving existing RF=1 data to
RF>1, or starting an RF>1 data directory as RF=1, is not supported either.

Startup errors:

- `Data directory holds durable cache journal state but no activated topology stamp, so it was last used by an RF=1
  node; moving existing RF=1 data to RF>1 is not supported in this release. Start the RF>1 node on an empty data
  directory, or migrate the data at the application level.` An RF>1 start found cache journal segments but no stamp.
  Point the RF>1 node at an empty data directory and reload the data through the client API, or keep running the
  directory as RF=1.
- `Configured topology does not match the activated topology stamp in the data directory: {changes}. Changing the
  activated topology of an existing data directory is not supported in this release; start the node with the
  configuration and package version the directory was activated with, or on an empty data directory.` `{changes}`
  names each changed field with its stamped and configured values: `generation changed (stamped 1, configured 2)`,
  `replica count changed (stamped 2, configured 3)`, or, when both of those match, `topology fingerprint changed
  (stamped {hex}, configured {hex})` followed by the inputs that can cause it. Restore the settings and package version
  the directory was activated with, or start the node on an empty data directory.
- `Data directory was activated for replica count {n} (generation {g}); starting it as RF=1 is not supported in this
  release. Start the node with the replica count the directory was activated with, or on an empty data directory.` An
  RF=1 start found a stamp, so the directory was activated as RF>1 and holds replica group logs. Restore the replica
  count the directory was activated with, or start the RF=1 node on an empty data directory.
- `Data directory '{dir}' is in use by another node (another process or another host in this process): its lock file
  'node.lock' is held. Stop the other node or give this node its own data directory.` Another node holds the data
  directory. Stop it, or point this node at its own directory.
- `Replica group '{group}' log was written for a different topology (stored fingerprint {hex} generation {g},
  configured fingerprint {hex} generation {g}); applying it could write keys this node no longer owns. Run
  'squirix-server doctor' to inspect the data directory.` The stamp matched, but a group log records another topology,
  for example a group directory copied from another node. Run `squirix-server doctor`, then start the node on an empty
  data directory.

`squirix-server doctor` reports the stamp next to the configured topology, a stamp under an RF=1 configuration, and
RF=1 journal state under an RF>1 configuration, without starting the node; it exits with code 1 when it reports a mismatch. Without `--data-dir` or
`DataDirectory`, it checks the default data directory the node would use. See
[operational-runbook.md](operational-runbook.md#activated-topology-stamp).

<!-- markdownlint-disable-next-line MD033 -->
<a id="recovery-startup-waitforrecovery"></a>

### Startup Recovery

With persistence on, the default `true` waits for recovery before startup completes. With `false`, replay runs in the
background, but reads and mutations still wait on the recovery gate. `/health/live` can answer while
`/health/ready` remains unhealthy with `journal_recovery`.

Fatal maintenance failure, such as a latched journal flush error, makes the node unready. A retriable snapshot failure
or a journal operation that crosses the stall threshold can report `Degraded` (HTTP 200) while the process continues.
See [Diagnostics](diagnostics.md#readiness-details) for check names. Use background recovery only when traffic routing
honors readiness or callers can tolerate waiting.

<!-- markdownlint-disable-next-line MD033 -->
<a id="node-settings-file-appsettingsjson"></a>

## Node Settings File

These server sections configure features beyond node identity and peer placement. Keep the settings in the same base file and pass that file to startup and validation.

| Section | Loaded from `appsettings.json`? | Notes |
| --- | --- | --- |
| `CacheEviction` | Yes | Disabled by default. See [Cache eviction](#cache-eviction) for key-count and memory modes. |
| `MemoryPressure` | Yes | Configures optional cache memory accounting and pressure limits |
| `Snapshot` | Yes | Merged when present |
| `PrometheusMetrics` | Yes | Enables HTTP export when metrics collection is on. Disabled by default |
| Persistence knobs (`PersistenceOptions`) | No | Host defaults when `--persist` / `UsePersistence()`; not a JSON section today |
| Backpressure | Yes, as `Squirix:Cluster:Backpressure` | A property of `SquirixServerOptions`, see [Backpressure](#backpressure) |
| Journal group commit | Yes, as `Squirix:Cluster:Journal` | A property of `SquirixServerOptions`, see [Journal](#journal) |
| Journal metrics exporter interval | No | Fixed at 5 seconds |

Use `squirix-server validate-config --settings appsettings.json --strict` to catch invalid combinations before replacement.

<!-- markdownlint-disable-next-line MD033 -->
<a id="persistence-host-defaults"></a>

### Persistence Defaults

The host selects its storage defaults when persistence is enabled. `Squirix:Persistence` is not a public JSON
settings section. Select the data directory with `DataDirectory` or `--data-dir`, and configure group commit through
the [public journal options](#journal).

| Field                         | Type   | Default in node host                                       | Validation                                                                                                                                 |
| ----------------------------- | ------ | ---------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| `DataDir`                     | string | `%LocalAppData%/squirix/<cluster>/<node>` or temp fallback | Required, non-empty when persistence is enabled                                                                                            |
| `JournalMaxSegmentMb`         | int    | `514` without replication, `64` with replication           | At least `514` without replication or `34` with replication, to fit the largest journal frame                                              |
| Journal group commit wait     | span   | `2 ms`                                                     | Set through `SquirixServerOptions.Journal`, see [Journal](#journal)                                                                        |
| Journal group commit batch    | int    | `32`                                                       | Set through `SquirixServerOptions.Journal`, see [Journal](#journal)                                                                        |
| `JournalMaxSegmentCount`      | int    | `32`                                                       | `> 0` (Pipelined journal segment count cap)                                                                                                |
| `JournalMaxTotalBytesMb`      | int    | `2048`                                                     | At least `514` without replication or `34` with replication, to fit one full journal frame                                                 |
| `ReplicaLogCompactionMb`      | int    | `64`                                                       | `> 0` (RF>1: group log size of each served replica group that triggers its compaction)                                                     |
| `ReplicaLogCompactionEntries` | int    | `100000`                                                   | `> 0` (RF>1: entries in each served replica group log that trigger its compaction)                                                         |
| `ReplicaLogRetentionMaxMb`    | int    | `1024`                                                     | `>= ReplicaLogCompactionMb` (RF>1: group log size of a led group past which followers not ready or behind stop holding it)                 |

The journal write coalescer can grow to 16 MiB. Larger frames bypass it. An individual write or flush that stays in
progress for five seconds can degrade readiness. Retention cleanup tracks consecutive failures and a rolling window
of failures.

Journal high water is 80% of the configured host quota. The hard cap rejects a durable append with
`JOURNAL_DISK_QUOTA`. Quota pressure alone does not make the node unready. Follow the
[quota runbook](operational-runbook.md#journal-disk-quota) to check snapshot and retention progress.

### Cache Eviction

Omitting `Squirix:CacheEviction` disables eviction. The same default applies to an explicit
`{"mode":"disabled"}`. To enable eviction, add one of these objects under `Squirix` and restart the node.

| CacheEviction object | Behavior |
| --- | --- |
| `{"mode":"keyCount","maxKeys":10000}` | Keeps up to 10,000 entries per named cache per original replication group. The limit must be a positive 32-bit integer. |
| `{"mode":"memory"}` | Starts reclaiming entries when estimated cache memory on the node reaches its high pressure threshold (80% by default). Requires memory accounting. |

The standalone host accepts the same modes without a settings file:

```sh
squirix-server run --cache-eviction keyCount --max-keys 10000
squirix-server run --cache-eviction memory --memory-accounting
squirix-server run --cache-eviction disabled
```

The eviction flags also apply to `doctor`. Command-line values override file settings for this process.
With an existing `keyCount` configuration, `--max-keys` alone changes the limit.
With no file and no eviction flags, eviction is disabled.

Key-count eviction works independently of memory accounting. The server rejects memory eviction at startup if accounting
is disabled. Memory eviction runs in the background while admission can still reject writes at critical pressure.
In a replicated cluster, a node evicts from groups it leads and followers apply the committed removals.
Use the same mode and key limit on all nodes so that a leadership change preserves the policy.
Upgrade every replica to a version supporting capacity eviction before enabling `keyCount`; older servers cannot read its compound eviction records.
For persistent single-copy caches, the journal stores the put and its eviction in one frame. Use a server version that
supports those [journal frames](journal-binary-format.md) when reopening the data directory.

### Snapshot

Set trigger thresholds under `Squirix:Snapshot`. Omit the section to use the default triggers. The options have no separate `Enabled` flag.

| Field                        | Type            | Default in node host | Validation     |
| ---------------------------- | --------------- | -------------------- | -------------- |
| `SnapshotInterval`           | TimeSpan string | `00:05:00`           | `> 0`          |
| `SnapshotEveryNOps`          | long            | `250000`             | `>= 0`         |
| `SnapshotEveryNBytes`        | long            | `134217728`          | `>= 0`         |
| `MinGapBetweenSnapshots`     | TimeSpan string | `00:01:00`           | `>= 0`         |
| `JournalGrowthThrottleBytes` | long            | `0`                  | `>= 0`         |
| `LatencySloMilliseconds`     | double          | `0`                  | finite, `>= 0` |
| `LatencyThrottleDuration`    | TimeSpan string | `00:00:10`           | `>= 0`         |

Inspect snapshot age, active capture, and consecutive failure counts rather than inferring success from a trigger
interval. Journal pressure can trigger a snapshot under [separate rules](persistence.md#snapshots).

### Journal

Configure shared durability flushes under `Squirix:Cluster:Journal` or through `SquirixServerOptions.Journal` on embedded nodes.

```json
{
    "Squirix": {
        "Cluster": {
            "PersistenceEnabled": true,
            "Journal": {
                "GroupCommitMaxWait": "00:00:00.002",
                "GroupCommitMaxBatch": 64
            }
        }
    }
}
```

| Field                 | Type     | Default        | Validation                                                |
| --------------------- | -------- | -------------- | --------------------------------------------------------- |
| `GroupCommitMaxWait`  | TimeSpan | `00:00:00.002` | `0..100` whole milliseconds. Zero adds no batching delay. |
| `GroupCommitMaxBatch` | int      | `32`           | `1..4096`; reaching the batch threshold triggers a flush  |

Zero wait makes pending writes immediately eligible; writes already pending can still share a flush. Compare p99
latency and throughput at a fixed workload before changing the thresholds.

### Backpressure

Backpressure is configured through `SquirixServerOptions.Backpressure` (`SquirixServerBackpressureOptions`) or the
`Squirix:Cluster:Backpressure` settings object; every key is optional and keeps the default listed below. Limits apply
before logical reads and writes under load. Cache transport adapters still enforce transport-level limits (auth, payload
size, deadlines, cancellation). Memory pressure is a separate policy. Node-wide admission control is always on and
cannot be switched off from public options.

```json
{
    "Squirix": {
        "Cluster": {
            "Backpressure": {
                "PerClientMaxInFlight": 32,
                "PerClientRateLimitPerSecond": 200,
                "PerClientRateLimitBurst": 400,
                "MaxQueueWait": "00:00:00.250"
            }
        }
    }
}
```

Invalid values fail host startup, `validate-config`, and settings loading with the matching message from
[Validation failures](#validation-failures). Unknown keys in the `Backpressure` object (for example a misspelled name)
fail loading too. `TimeSpan` values are strings in `[d.]hh:mm:ss[.fffffff]` form, for example `"00:00:00.250"`.

Per-client limits (`PerClientMaxInFlight`, `PerClientRateLimit*`) key off a **backpressure client
id** resolved for each cache operation:

| Source | Client id | When |
| ------ | --------- | ---- |
| JWT bearer principal | `jwt:{subject}` | Authenticated request with a non-empty `sub` / `NameIdentifier` claim |
| Binary connection | `conn:{connectionId}` | Request has a connection identity and no usable JWT subject |
| Internal owner RPC | `internal` | Trusted owner-routed call from another cluster node (peer mTLS on the internal listener). Admitted only to a free slot: no per-client limits, slowdown or queueing; the node rate limit applies |
| In-process / missing context | `runtime` | No `HttpContext` (host bootstrap, some tests, non-HTTP callers). All such callers share one bucket |

Setting `PerClientMaxInFlight` or `PerClientRateLimitPerSecond` turns on per-caller client ids; without either, all callers
share one bucket and no caller identity is computed per request; internal owner calls forwarded from another node are still
told apart.

External authentication is JWT-only; there is no API-key principal. A request forwarded to its key owner is admitted on the
entry node under the caller's own client id, including the slowdown delay and queue wait, and holds that admission for
the whole hop. The owner treats it as an internal owner call (mTLS on the internal listener): it skips per-client limits,
the slowdown delay and the queue, so a forwarded request waits in at most one queue and traffic is not pooled into one
bucket per peer connection. The owner admits it only to a free slot and refuses it at once with `forwarded_no_slot` when
none is free; the entry node does not retry that refusal, so the client retries it with backoff. The node rate limit
still applies to it, and it never overtakes requests already queued on the owner.

The entry node also limits forwarded calls per owner to half of `MaxInFlight` (at least one) concurrent calls. A call
that finds all of them taken is refused at once with `peer_busy` and does not wait while holding its admission slot, so a
slow or hung owner cannot pin more than that many slots. The entry node sends each forwarded call once and does not
retry it against the owner; the Squirix client retries transient failures (`Unavailable`, `Internal`, `ResourceExhausted`
and deadline expiry) for eligible requests. On replicated hosts, mutating retries carry the same operation ID. A raw
binary caller that does not use the Squirix client must retry them
itself.

| Field                         | Type            | Default        | Validation                                       |
| ----------------------------- | --------------- | -------------- | ------------------------------------------------ |
| `MaxInFlight`                 | int             | `256`          | `> 0`                                            |
| `PerClientMaxInFlight`        | int?            | `null`         | unset or `1..MaxInFlight`                        |
| `MaxQueue`                    | int             | `128`          | `>= 0`                                           |
| `SlowdownThreshold`           | int             | `192`          | `1..MaxInFlight`                                 |
| `NodeRateLimitPerSecond`      | int?            | `null`         | unset or `> 0` with `NodeRateLimitBurst`         |
| `NodeRateLimitBurst`          | int?            | `null`         | needs `NodeRateLimitPerSecond`; `>=` that rate   |
| `PerClientRateLimitPerSecond` | int?            | `null`         | unset or `> 0` with `PerClientRateLimitBurst`    |
| `PerClientRateLimitBurst`     | int?            | `null`         | needs the rate; `>= PerClientRateLimitPerSecond` |
| `MaxSlowdownDelay`            | TimeSpan string | `00:00:00.025` | `0` to `00:00:05`                                |
| `MaxQueueWait`                | TimeSpan string | `00:00:00.250` | `> 0` and at most `00:01:00`                     |

Defaults are retained independently when fields are omitted. For example, setting only `MaxInFlight` to `64` fails
validation because the default `SlowdownThreshold` is `192`. A smaller concurrency cap needs a matching threshold,
for example `"MaxInFlight": 64` with `"SlowdownThreshold": 48`. Keep `PerClientMaxInFlight` within the new cap too.

A request is admitted while a slot is free. Once all `MaxInFlight` slots are taken, requests wait in a first-in,
first-out queue of up to `MaxQueue` requests, each for at most `MaxQueueWait`; a request that finds the queue full is rejected
with `queue_full`, and one that waits too long with `queue_wait_timeout`. From `SlowdownThreshold` in-flight requests on,
each new request is first delayed by up to `MaxSlowdownDelay`, growing linearly to the full delay when `MaxInFlight` slots are
taken, so admission can consume up to `MaxSlowdownDelay` plus `MaxQueueWait` (275 ms with the defaults). This bounds
the slowdown and queue wait, not total RPC latency: execution, replication, and storage work happen after admission.
A shorter caller deadline or cancellation can end the wait sooner.
`PerClientMaxInFlight` counts a caller's admitted and queued requests together; a request over that limit is rejected,
never queued. Forwarded owner calls are never queued on the owner (see above). A burst is meaningless without a rate, so setting a burst alone is rejected.

### Journal Metrics Exporter

With persistence and metrics enabled, the exporter reads segment count and size every five seconds. This interval is
fixed. Use the resulting gauges with `journalDisk` in readiness details to track retained bytes.

<!-- markdownlint-disable-next-line MD033 -->
<a id="prometheus-metrics-squirixsettingsjson"></a>

<!-- markdownlint-disable-next-line MD033 -->
<a id="prometheus-metrics-prometheusmetrics"></a>

### Prometheus Metrics

Enable server collection with `--metrics` or `MetricsEnabled`. Then enable HTTP export through
`Squirix:PrometheusMetrics:enabled` or `PrometheusMetricsEnabled`. Both switches must be on. The HTTP path is
configurable through the hosting options.

| Field     | Type   | Default in node host | Validation                                              |
| --------- | ------ | -------------------- | ------------------------------------------------------- |
| `Enabled` | bool   | `false`              | Any boolean                                             |
| `Path`    | string | `/metrics`           | Non-empty, must start with `/` when `Enabled` is `true` |

```json
{
    "Squirix": {
        "PrometheusMetrics": {
            "enabled": true,
            "path": "/metrics"
        }
    }
}
```

```yaml
scrape_configs:
  - job_name: squirix
    scheme: https
    tls_config:
      insecure_skip_verify: true   # use proper CA trust in production
    authorization:
      type: Bearer
      credentials: your-jwt-bearer-token
    static_configs:
      - targets: ["node.example:5001"]
    metrics_path: /metrics
```

Scrape the management endpoint. Remote clients need a valid JWT; processes on loopback can scrape anonymously even
when JWT is configured. There is no option to require JWT for loopback scrapes or expose identifying cache and
exception labels over HTTP. See [Diagnostics](diagnostics.md#metrics-route) for the full access model.

## Environment Variables

The server loads security settings from the process environment. Docker images set
`SQUIRIX_TLS_CERTIFICATE_PATH` for the bundled development PFX; see [containerization.md](containerization.md#https-in-containers).

| Variable                                             | Purpose                                                                                                                                                                                                            |
| ---------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `SQUIRIX_TLS_CERTIFICATE_PATH`                       | PFX certificate for the client, management, and optional [RESP](resp.md) TLS listeners.                                                                                                                            |
| `SQUIRIX_TLS_CERTIFICATE_PASSWORD`                   | Optional PFX password.                                                                                                                                                                                             |
| `SQUIRIX_MANAGEMENT_URI`                             | Explicit HTTPS management origin. The default uses loopback HTTP for TCP and HTTPS for TLS. See [listener defaults](server-mode.md).                                                                               |
| `SQUIRIX_CLUSTER_MANAGEMENT`                         | Enable [remote cluster management](cluster-permissions.md) over the binary listener. Defaults to false. Requires TLS and a JWT with a cluster role.                                                                |
| `SQUIRIX_JWT_AUTHORITY`                              | JWT authority for bearer authentication. Requires `SQUIRIX_JWT_AUDIENCE`.                                                                                                                                          |
| `SQUIRIX_JWT_AUDIENCE`                               | JWT audience validation value. Required whenever JWT authentication is enabled.                                                                                                                                    |
| `SQUIRIX_JWT_ISSUER`                                 | JWT issuer. Required when using `SQUIRIX_JWT_SIGNING_KEY` without authority.                                                                                                                                       |
| `SQUIRIX_JWT_SIGNING_KEY`                            | Symmetric JWT signing key: base64 of at least 32 bytes. Requires `SQUIRIX_JWT_AUDIENCE`.                                                                                                                           |
| `SQUIRIX_JWT_ALLOW_HTTP_METADATA`                    | Allows non-HTTPS authority metadata for JWT in dev/test.                                                                                                                                                           |
| `SQUIRIX_MEMORY_PRESSURE_ACCOUNTING_ENABLED`         | Overrides `MemoryPressure.memoryAccountingEnabled`. Accepts `true`, `false`, `1`, or `0`.                                                                                                                          |
| `SQUIRIX_MEMORY_PRESSURE_MAX_ESTIMATED_CACHE_BYTES`  | Overrides `MemoryPressure.MaxEstimatedCacheBytes` (must be positive and within the 80% RAM cap at startup).                                                                                                        |
| `SQUIRIX_MEMORY_PRESSURE_HIGH_THRESHOLD_PERCENT`     | Overrides `MemoryPressure.HighPressureThresholdPercent`.                                                                                                                                                           |
| `SQUIRIX_MEMORY_PRESSURE_CRITICAL_THRESHOLD_PERCENT` | Overrides `MemoryPressure.CriticalPressureThresholdPercent`.                                                                                                                                                       |
| `SQUIRIX_TEST_ROOT`                                  | Test-only root for generated node data directories.                                                                                                                                                                |

For the `SQUIRIX_CLUSTER_MTLS_*` variables, including certificate paths and the internal port, see
[Internode mTLS configuration](security/internode-mtls.md#configuration).

Moving existing data to an activated replicated topology requires an empty data directory. See
[activated topology stamps](#activated-topology-stamp-topologystamp) and the
[operational runbook](operational-runbook.md#activated-topology-stamp).

## Security Notes

### Loopback Trust Model

The listen address decides whether the server can start without JWT. A loopback bind can start without it; a remote
bind requires configuration. Once JWT is enabled, binary cache connections authenticate even from loopback.

The management access policy is separate. Same-host scrapes of details and metrics are anonymous. Remote scrapes
need bearer credentials, and basic health probes remain anonymous. Use an IP literal to select a specific address
family. `localhost` requests loopback and can tolerate an unavailable IPv6 loopback interface.

### External Authentication

Choose `SQUIRIX_JWT_AUTHORITY` or configure a valid `SQUIRIX_JWT_SIGNING_KEY`. An audience alone does not turn
authentication on. Symmetric validation also needs an issuer and audience; authority mode needs an audience.
Validation allows two minutes of clock skew.

JWT applies to external cache connections and protected remote management calls. A node with remote peers also
needs separate [internode mTLS](security/internode-mtls.md). Use a node certificate whose CN matches its identity
and provide the cluster root. Peer connections do not use the application's JWT.

## Sample `appsettings.json`

Use this example as a starting point. Give each node its own identity. Keep peer and replication settings in agreement, then validate the resulting file on each node.

```json
{
    "Squirix": {
        "Cluster": {
            "ClusterId": "prod-cache",
            "NodeId": "cache-a",
            "Uri": "https://cache-a.example.internal:5001",
            "VirtualNodes": 256,
            "Peers": [
                { "NodeId": "cache-a", "Uri": "https://cache-a.example.internal:5001" },
                { "NodeId": "cache-b", "Uri": "https://cache-b.example.internal:5002" },
                { "NodeId": "cache-c", "Uri": "https://cache-c.example.internal:5003" }
            ]
        }
    }
}
```

## Validation Failures

Typical examples from options validators (host composition / `validate-config`). Backpressure messages are also
returned by `SquirixServerOptions.TryValidate` and settings loading, as are the `Journal` messages. Persistence messages apply when that option object
is constructed or overridden in a custom host — they are **not** produced by merging a JSON section that public
hosting ignores:

- `Backpressure SlowdownThreshold must be in the range [1, MaxInFlight].`
- `Backpressure PerClientMaxInFlight cannot exceed MaxInFlight.`
- `Backpressure NodeRateLimitBurst must be greater than zero when configured.`
- `Backpressure NodeRateLimitBurst requires NodeRateLimitPerSecond.`
- `Backpressure MaxQueueWait cannot exceed 00:01:00.`
- `Journal GroupCommitMaxBatch must be between 1 and 4096.`
- `Journal GroupCommitMaxWait must be zero or between 1 and 100 whole milliseconds (for example "00:00:00.005").`
- `Persistence DataDir is required.`
- `ReplicaCount greater than 1 requires the replication opt-in. Enable Squirix:Cluster:ReplicationEnabled (or pass --enable-replication).`
- `AutomaticFailoverEnabled requires ReplicaCount of at least 3: groups of one or two replicas never elect a leader.`
- `AutomaticFailoverEnabled requires QuorumReadsEnabled: a cluster that elects leaders fences its reads. Set both
  Squirix:Cluster:AutomaticFailoverEnabled and Squirix:Cluster:QuorumReadsEnabled, or neither.`
- `QuorumReadsEnabled requires AutomaticFailoverEnabled: quorum reads are served by elected leaders only. Set both
  Squirix:Cluster:AutomaticFailoverEnabled and Squirix:Cluster:QuorumReadsEnabled, or neither.`
- `Persistence JournalMaxSegmentMb must be at least 514: a journal segment must hold the largest journal frame.`
- `MemoryPressure HighPressureThresholdPercent must be less than CriticalPressureThresholdPercent.`
- `MemoryPressure MaxEstimatedCacheBytes must be positive when set.`
- `MemoryPressure MaxEstimatedCacheBytes ({configured}) exceeds the 80% RAM cap ({cap}).`
- `MemoryPressure cannot resolve RAM budget: available process memory is zero.`
