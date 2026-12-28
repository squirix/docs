# Dynamic cluster management

<!-- description: Read a consistent catalog, watch for changes and track placement work from a .NET host or an HTTPS client. -->

Use `SquirixServer.Cluster` in the process that owns a running server. For a dashboard in a separate process, enable
[HTTPS management](cluster-permissions.md) and connect to the server's management origin.

This guide requires a server build that exposes `SquirixServer.Cluster` and a dynamic range catalog.
Check `server.Cluster.Capabilities` before offering commands. A standalone server returns `DynamicClusterDisabled` for catalog reads.
A capability describes what the server supports. The current leader, the caller's permissions and the state of the cluster determine whether a request succeeds.

## Create the shared manifest

For a new deployment, prepare the [listeners and certificates](architecture/dynamic-cluster.md#prepare-the-listeners) on each host.
Call `ClusterGenesis.CreateManifest` once with the founding identities and their resource budgets. Distribute the same UTF-8 bytes
to the path configured in `SquirixServerOptions.GenesisManifestPath` on each founding host. The method validates placement without starting any hosts.

The founding set contains three to five data replicas. Exactly three vote on metadata. Each volume needs a distinct, persistent incarnation UUID.
Choose the manual controls before creating the manifest. Each control defaults to disabled and requires compatible binaries on every node.

| Genesis option | Capability | Effect |
| --- | --- | --- |
| `EnableLeadershipTransfers` | `SupportsLeadershipTransfer` | Request a normal election with a preferred data voter. |
| `EnablePlacementEvaluations` | `SupportsRebalance` | Request one pass through the placement planner. |

Existing manifests keep their original format. Editing the genesis file on a running cluster cannot enable these features.
Each enabled control retains up to 128 accepted requests within a separate 256 KiB budget.
When a budget fills, the catalog refuses new identities and keeps the existing results available. Poll by reference instead of submitting new requests.

## Read the cluster

The following C# methods use `Squirix.Server`, `System`, `System.Threading` and `System.Threading.Tasks`.
Pass the cluster ID from trusted configuration to avoid operating on another deployment.

```csharp
static async Task<ClusterSnapshot> ReadAsync(
    SquirixServer server, Guid clusterId, CancellationToken token)
{
    var query = new ClusterSnapshotQuery
    {
        ExpectedClusterId = clusterId,
        RequireCatalogQuorum = true,
    };
    var result = await server.Cluster.GetSnapshotAsync(query, token);
    if (!result.IsSuccess)
        throw new InvalidOperationException($"Snapshot unavailable ({result.Status}).");

    return result.Snapshot;
}
```

A snapshot includes topology, placement settings, active range changes and an event cursor.
Use `GetTopologyAsync` when you only need membership, groups and routing. A null group ID identifies the metadata group.
Local reads are the default. They can lag the leader and contact no peers. A confirmed read requires a fresh barrier on the catalog leader.
If it returns `NotCatalogLeader`, route the request to that leader. Replica observations still describe the reporting node.

A full projection can return `ProjectionTooLarge`. Use the returned catalog revision to page through `GetNodesAsync`,
`GetGroupsAsync` and `GetRangesAsync`. Keep the same cluster ID, filters, consistency and page size. Pass the previous
`Continuation` unchanged until it is null. A revision conflict invalidates the partial list.

```csharp
static async Task<int> CountMembersAsync(
    SquirixServer server, Guid clusterId, ulong revision, CancellationToken token)
{
    ClusterContinuation? next = null;
    var count = 0;
    do
    {
        var page = await server.Cluster.GetNodesAsync(new ClusterPageQuery
        {
            ExpectedClusterId = clusterId,
            ExpectedCatalogRevision = revision,
            RequireCatalogQuorum = true,
            Continuation = next,
            Limit = 100,
        }, token);
        if (!page.IsSuccess)
            throw new InvalidOperationException($"Restart the list ({page.Status}).");

        count += page.Members.Count;
        next = page.Continuation;
    }
    while (next != null);

    return count;
}
```

## Watch for changes

Read a snapshot, render it, then subscribe on the same server with its `EventCursor`. Treat events as signals to refresh the affected data.
A node can combine short-lived changes. Its observation history is bounded and local to that node.

```csharp
static async Task WatchAsync(
    SquirixServer server, Guid clusterId, Action<ClusterSnapshot> render, CancellationToken token)
{
    while (true)
    {
        var snapshot = await ReadAsync(server, clusterId, token);
        render(snapshot);
        var query = new ClusterWatchQuery { Cursor = snapshot.EventCursor };
        await foreach (var change in server.Cluster.WatchAsync(query, token))
        {
            if (change.Kind == ClusterEventKind.ResyncRequired)
                break;

            render(await ReadAsync(server, clusterId, token));
        }
    }
}
```

The example refreshes the whole view on each event. For a busy dashboard, coalesce refreshes and save the last processed cursor only after
the view has updated. On `ResyncRequired`, discard the cursor and read a fresh snapshot. A change of reporting node also requires a fresh snapshot.

## Submit a change

Send commands to the catalog leader. A pause prevents new plans and preserves already accepted work.
Use the catalog and policy revisions from the same snapshot. On a conflict, read the current policy and decide whether the change still applies.

```csharp
static Task<ClusterCommandResult> PauseAsync(
    SquirixServer server, ClusterSnapshot snapshot, CancellationToken token)
{
    var topology = snapshot.Topology;
    if (topology.CatalogRevision is not { } revision || snapshot.Placement is not { } policy)
        throw new InvalidOperationException("Placement is not ready.");

    return server.Cluster.PauseRebalancingAsync(new PauseRebalancingRequest
    {
        ClusterId = topology.ClusterId,
        ExpectedCatalogRevision = revision,
        ExpectedPolicyRevision = policy.PolicyRevision,
    }, token);
}
```

| Goal | Method | What to check |
| --- | --- | --- |
| Resume planning | `ResumeRebalancingAsync` | Observation mode and permitted actions stay unchanged. |
| Replace policy | `ApplyPlacementAsync` | Supply the full policy and both expected revisions. |
| Enroll a host | `EnrollPlacementHostAsync` | Bind capacity and demand to the admitted volume and its admission ID. |
| Add a group | `DeclareGroupAsync` | Wait for readiness before expanding into the group. |
| Replace a replica | `MoveReplicaAsync` | The learner must catch up and reach committed promotion. |
| Expand ownership | `ExpandAsync` | Track the empty target group until the catalog publishes ownership. |
| Retire a node | `RemoveNodeAsync` | Match the node ID and incarnation. Evacuation precedes retirement. |
| Request an election | `TransferLeadershipAsync` | Supply the current term, voting configuration index and target incarnation. Check the actual winner. |
| Evaluate placement | `RebalanceAsync` | Keep the original operation ID and both revisions on retries. Track a proposed action separately. |

## Reconcile a result

`ClusterCommandResult.IsSuccess` includes acceptance. A policy edit can succeed without an operation.
For work that returns an operation, save its opaque `OperationRef` and read it again after a timeout or disconnect.

```csharp
static Task<ClusterOperationResult> LookupAsync(
    SquirixServer server, Guid clusterId, string reference, CancellationToken token)
{
    return server.Cluster.GetOperationAsync(new ClusterOperationQuery
    {
        ExpectedClusterId = clusterId,
        OperationRef = reference,
        RequireCatalogQuorum = true,
    }, token);
}
```

If the response was lost before you saved a reference, use `GetOperationsAsync` with `OperationKind` and `OperationId`.
For expansion, filter by `TargetGroupId`. Missing evidence leaves the outcome uncertain. For requests with an operation UUID,
persist it before dispatch and retry with the original arguments. Changing the arguments can produce `OperationConflict`.

For leadership transfer, only `Elected` confirms the preferred voter won. Inspect `WinnerNodeId`, `ElectionTerm` and
`VotingConfigurationIndex` for the recorded outcome. A different winner, withdrawal or timeout can still carry useful evidence.

For a placement evaluation, poll until `TerminalRevision` is present. A blocked evaluation is terminal even when the command returned HTTP 202.
Inspect `Reason` to see why it stopped. `Unknown` means the worker could not establish the outcome. A successor will not rerun that pass.
`Proposed` records a distinct action. Use `PlacementOperationRef` to track its progress.

A manual pass can return `NoAction` even under load. Recording the request changes the catalog revision and resets the planner's sample history.
One fresh window alone cannot meet the current threshold of three hot windows or twelve cold windows. Repeated submissions restart that history
and can delay automatic placement.
