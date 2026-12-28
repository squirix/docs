# Cluster management permissions

<!-- description: Configure read access, address visibility, event subscriptions and command grants for the cluster HTTPS API. -->

The embedded [management API](cluster-management.md) trusts the process running the server.
The callbacks below apply to HTTPS requests. If your application exposes embedded calls to other users, enforce access in the application.

## Configure access

Set the callbacks on `SquirixServerOptions` in code before starting the dynamic cluster host.
The server omits them from JSON configuration. Without a callback, the corresponding routes return 404.

| Option | Callback arguments | Return type |
| --- | --- | --- |
| `AuthorizeClusterRead` | Cluster UUID, bearer token, cancellation token | `ValueTask<ClusterReadAccess>` |
| `AuthorizeClusterCommand` | Cluster UUID, command kind, bearer token, cancellation token | `ValueTask<ClusterCommandGrant>` |

Use the cluster UUID supplied by the server to check access. Validate the token's issuer, audience and expiry.
Keep bearer tokens out of logs. Return `Unauthenticated` for invalid credentials (401) or `Forbidden` for insufficient permissions (403).

For a monitoring dashboard, grant `ClusterReadAccess.Read` and leave the command callback unset.
Grant `ReadWithAddresses` only to callers that need the advertised peer, native and RESP origins in the single-node response.

For an administrator, check the exact command and return `ClusterCommandGrant.Administer(actorId)` with a stable, nonempty audit UUID.
Grant read access separately if the caller needs to poll operations. A grant for pausing placement does not authorize resuming it.

## Read routes

All paths below are relative to `/cluster/v1/` on the management HTTPS origin. Use GET with an `Authorization: Bearer` header.

| Path | Result |
| --- | --- |
| `capabilities` | Available features on this server |
| `topology`, `snapshot` | Catalog view or full snapshot with an event cursor |
| `nodes`, `node?nodeId={uuid}` | Member page or one node |
| `groups`, `groups/metadata`, `groups/{uuid}` | Group page, metadata group or one data group |
| `ranges?groupId={uuid}` | Range page for a data group |
| `placement`, `placement/host?nodeId={uuid}` | Placement policy or host enrollment |
| `operations?kind=PlacementEvaluation&operationId={uuid}` | Matching evaluation records |
| `operations/{operationRef}` | One operation by opaque reference |
| `events` | Server-sent events when enabled |

For catalog reads, set `clusterId` to guard against contacting the wrong deployment. Add `consistency=confirmed` for a quorum barrier.
Reads default to local state. Page sizes range from 1 to 500 and default to 100. Pin a page with `expectedCatalogRevision`
and send the returned `continuation` to the same server with the original filters and `limit`.

Set `EnableClusterEvents` and configure the read callback to expose the stream. The server checks authorization when opening the stream
and before each event or idle heartbeat. Resume with `cursor` or `Last-Event-ID`. If both are present they must agree.
Correct malformed cursors (400). For a different source (409), expired cursor (410) or `ResyncRequired`, read a fresh snapshot and use its cursor.

## Command grants

| Method | Path | Required `ClusterCommandKind` |
| --- | --- | --- |
| POST | `groups` | `DeclareGroup` |
| PUT | `placement/host` | `EnrollPlacementHost` |
| PUT | `placement` | `ApplyPlacement` |
| POST | `placement/pause` | `PauseRebalancing` |
| POST | `placement/resume` | `ResumeRebalancing` |
| POST | `replica-assignments` | `MoveReplica` |
| POST | `expansions` | `Expand` |
| POST | `removals` | `RemoveNode` |
| POST | `leadership-transfers` | `TransferLeadership` |
| POST | `placement/evaluations` | `Rebalance` |

Send an HTTP/1.1 request without a query string. Set `Content-Type: application/json` and `Content-Length` for the UTF-8 body (up to 16 KiB).
Use camelCase fields and decimal strings for 64-bit integers. The server rejects unknown or duplicate fields.

For example, to pause new plans, POST the following body to `/cluster/v1/placement/pause`.
Replace the sample values with the cluster ID and revisions from the same snapshot.

```json
{
  "clusterId": "1911325e-2653-4f82-ac9c-0745b22d8cc1",
  "expectedCatalogRevision": "42",
  "expectedPolicyRevision": "3"
}
```

A 200 response indicates an applied, completed or unchanged result. For 202, inspect the outcome and follow the operation URL in
`Location` when present. A blocked evaluation may already have a terminal revision.
For 409, check the leader, capability, revisions and conflicting work before retrying. A 422 indicates a refused change.
If the outcome is unknown or the connection closes, [reconcile the original request](cluster-management.md#reconcile-a-result) before issuing another command.
