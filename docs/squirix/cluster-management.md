# Dynamic cluster management

<!-- description: Read a dynamic cluster, follow changes and manage placement through the .NET client or server. -->

Use `client.Cluster` over the existing binary connection or `server.Cluster` in
the process hosting the server. Both expose the same management methods.
Client models live in `Squirix.Clustering`. Server models live in
`Squirix.Server.Clustering`. Each package owns its types.

For remote access, configure [cluster permissions](cluster-permissions.md).
The HTTP listener serves monitoring and pairing.

## Create the shared manifest

Prepare the [listeners and certificates](architecture/dynamic-cluster.md#prepare-the-listeners).
Set `SquirixServerOptions.Genesis` on each founder using the same options or
write one file with `Genesis.SaveManifestAsync(path, options, token)` and
configure `GenesisManifestPath`. Choose one source. `Genesis.CreateManifest`
returns JSON text. Keep the cluster identity and each volume incarnation
stable across restarts.

Set `EnablePlacementEvaluations` and `EnableLeadershipTransfers` at creation
if operators need these features. Both default to false.

## Read the cluster

`GetCapabilitiesAsync` reports dynamic cluster support, manual controls and
projection limits. Permissions and quorum availability are checked separately.

```csharp
var cluster = client.Cluster;
var read = await cluster.GetConfirmedSnapshotAsync(cancellationToken: token);
if (!read.IsSuccess)
    return;

var snapshot = read.Snapshot;
var revision = snapshot.CatalogRevision;
var policy = snapshot.Placement.Policy;
```

Use `GetSnapshotAsync` or `GetTopologyAsync` for local observations. Confirmed
reads use a fresh catalog quorum barrier. The reporting node supplies local log indexes.
Use `GetMetadataGroupAsync()` for metadata and `GetGroupAsync(groupId)` for a
data group. For large views, page with `GetNodesAsync`, `GetGroupsAsync` or
`GetRangesAsync`. Pass `page.Continuation.ToQuery()` when a continuation exists.
For a `ProjectionTooLarge` result, set `PageQuery.ExpectedCatalogRevision`
to `read.CatalogRevision` and use the same confirmation mode for each page.
Restart with a new snapshot on a revision change.

## Inspect replica progress

`group.LocalReplica` describes the reporting node's own log and election
state. `group.Observation` describes a data group sampled by the catalog
coordinator, including groups hosted entirely on other nodes.

```csharp
foreach (var group in snapshot.Topology.DataGroups)
{
    if (group.Observation is not { } sample)
        continue;

    Console.WriteLine($"{group.GroupId} leader {sample.LeaderId}, term {sample.Term}");
    foreach (var (nodeId, entries) in sample.FollowerBacklog)
        Console.WriteLine($"{nodeId} has {entries} local entries awaiting application");
}
```

`MaxLagEntries` includes the leader's estimate of entries missing from
followers. A follower's local backlog excludes entries still in transit.
A zero backlog alone cannot prove that the replica is caught up.

Use `Member.LastObservedAtUtc` to show when a host contributed to a complete
placement sample. The coordinator samples every 10 seconds. Startup,
missing hosts, catalog changes or samples older than 20 seconds can leave
these fields empty. Show unknown availability in that case. The sampled
leader describes a past election term and cannot authorize a command.
Metadata groups expose only local election evidence.

## Watch for changes

Pass `read.EventCursor` to `cluster.WatchAsync(cursor, token)` after a successful
read or after paging an oversized snapshot. Keep the cursor captured before
the first page so you can observe changes made during the scan. Use the
cursor returned by each processed event to resume. Keep the same configured
endpoints in the same order. Take a new snapshot on `ResyncRequired` or when
the source becomes unavailable. A cursor belongs to one source generation.

## Submit a change

Edit a confirmed policy and submit it with `ApplyPlacementAsync(policy, token)`.
With multiple endpoints the SDK locates the catalog leader before sending
a command if it has no confirmed route. It never replays a write automatically.
The catalog checks the original revisions. Read again before deciding how to
handle a conflict. For a simple pause or resume, call `PauseRebalancingAsync`
or `ResumeRebalancingAsync`.

```csharp
var result = await cluster.RemoveNodeAsync("node-3", token);
if (!result.IsSuccess)
    Console.WriteLine($"{result.Code} {result.OperationId}");
```

Long commands wait for completion. Cancellation stops waiting. A committed
command can still finish. A blocked expansion needs intervention. Inspect
`result.Operation` for the reason and retain its reference to follow progress.

Use `GetPlacementHostAsync(nodeId)` to read a node's budget. Founders have
no join operation, so their `AdmissionId` is null. Only joined nodes can
be enrolled.

## Reconcile a result

For a command that records an operation, check an uncertain outcome without
sending the command again.

```csharp
if (result.Code == CommandCode.Unknown)
{
    var readBack = await cluster.GetOperationAsync(result, token);
    if (readBack.IsSuccess)
        Console.WriteLine(readBack.Operation.Stage);
}
```

`result.RequestId` preserves the caller's original ID. A rebalance can start
a separate placement. In that case `result.OperationRef` identifies the
placement, even if its first progress read failed. When a reply is lost
before a reference arrives, the SDK searches confirmed history for a unique
match. Missing history does not prove that the command failed.

You can also pass an operation or event reference to `GetOperationAsync`.
Set `OperationQuery.Confirmed` to false for a local observation. For recovery
after cancellation or process restart, persist the explicit request and its
operation ID before sending it. Reuse the same request for an exact retry.

Each manual evaluation and leadership history has a separate limit of 128
records and 256 KiB. `HistoryFull` refuses new requests. Existing records
remain available for reconciliation.
