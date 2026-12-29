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
reads use a fresh catalog quorum barrier. Replica observations remain local.
Use `GetMetadataGroupAsync()` for metadata and `GetGroupAsync(groupId)` for a
data group. For large views, page with `GetNodesAsync`, `GetGroupsAsync` or
`GetRangesAsync`. Pass `page.Continuation.ToQuery()` when a continuation exists.
Restart on a revision change.

## Watch for changes

Pass `snapshot.EventCursor` to `cluster.WatchAsync(cursor, token)`. Use the
cursor returned by each processed event to resume. Keep the same configured
endpoints in the same order. Take a new snapshot on `ResyncRequired` or when
the source becomes unavailable. A cursor belongs to one source generation.

## Submit a change

Edit a confirmed policy and submit it with `ApplyPlacementAsync(policy, token)`.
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

## Reconcile a result

When the outcome is unknown, avoid submitting a new change. Look up
`Operation.OperationRef` or `ChangeEvent.OperationRef` with `GetOperationAsync`.
Both overloads default to confirmed reads. Set `OperationQuery.Confirmed` to
false for a local observation.

If the reply was lost, query `GetOperationsAsync` with a `PageQuery` containing
`Confirmed = true`, the operation kind and `result.OperationId`. For recovery
after cancellation or process restart, persist the explicit request and its
operation ID before sending it. Reuse the same request for an exact retry.

Each manual evaluation and leadership history has a separate limit of 128
records and 256 KiB. `HistoryFull` refuses new requests. Existing records
remain available for reconciliation.
