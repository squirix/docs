# Bootstrap Client Failover

<!-- description: Configure multiple entry points so a client can reconnect when its current node is unavailable. -->

Give a client more than one bootstrap endpoint if a single node should not be its only route into the cluster.
Use addresses for the same deployment. Moving to another endpoint may restore connectivity. It cannot tell the
client whether an earlier write committed.

<!-- markdownlint-disable-next-line MD033 -->
<a id="what-bootstrap-endpoints-are"></a>

## Bootstrap Endpoints

Use `SquirixClientOptions.Endpoints` to give a client multiple routes into one deployment. A node or TLS
pass-through endpoint must be able to reach the same owners. Key placement belongs to the cluster. A list of
independent shards does not form a cluster.

## Direct routing in a dynamic cluster

In Squirix 0.3 preview, set `SquirixClientOptions.ClusterRoutingEnabled` to `true` and provide reachable native HTTPS
seed URLs. The SDK discovers the slot map and sends supported single-key operations to the advertised leader.
The receiving node checks the group, slot epoch, and Raft term. An explicit redirect can refresh the route and permit
one retry with the same operation ID. A write whose transport outcome is ambiguous is reported to the caller without replay.

Redis hash tags select the slot. The cache name still scopes the stored key. See [dynamic cluster setup](architecture/dynamic-cluster.md).

## Connect Semantics

The SDK tries addresses in configuration order. It needs one reachable address, then probes remaining addresses before returning.

| Stage | Attempt timeout | Budget per address |
| --- | --- | --- |
| Before finding a reachable address | 5 seconds | 30 seconds |
| After finding one | 500 milliseconds | 2 seconds |

Set a caller cancellation token to bound the entire sequence. If an endpoint succeeds and a standby fails, look for
`squirix_client_pool_bootstrap_warmup_skipped_total` or `client.bootstrap.warmup.peer_skipped`.

Warm-up checks TCP reachability. It does not establish cache readiness or leadership, and does not finish TLS or JWT
authentication. A subsequent physical connection calls `BearerTokenProvider` during authentication. See [Connection
authentication](security/connection-authentication.md).

<!-- markdownlint-disable-next-line MD033 -->
<a id="per-operation-failover-v01-exported-client"></a>

## Per-Operation Failover

Each exported `ICache<T>` operation maps to one binary cache operation. The SDK can retry that request on the same
bootstrap endpoint or send it to another endpoint.

The transport status and remaining time determine what the SDK does next.

| Result | SDK behavior |
| --- | --- |
| `Unavailable`, `Internal`, `ResourceExhausted`, or an attempt timeout | The SDK can retry within the attempt limit. After that it can try another endpoint while time remains. |
| `DeadlineExceeded` | The SDK can try another endpoint if the overall operation budget has time left. |
| `FailedPrecondition` with `stale-term` | The SDK can try another endpoint once. |
| `NotFound`, `InvalidArgument`, or rejected credentials | The result does not trigger endpoint failover. |
| `PAYLOAD_TOO_LARGE` or `COMMIT_OUTCOME_UNKNOWN` | The SDK stops. Change the payload or reconcile the operation outcome before sending another request. |

Some capacity refusals use `ResourceExhausted`. If the same refusal keeps occurring, check server admission limits and
journal quota. Repeating the call does not increase either limit.

A node without replica groups can return `CommitOutcomeUnknownException` if the SDK cannot confirm whether a sent
mutation took effect. A replica-group retry retains its operation identifier across endpoints and owner routing.
See [API reference](api.md#wire-contract) for replay rules and [Consistency](consistency.md#when-a-write-response-is-lost)
for how to handle an unknown outcome.

## Operation Deadline

One 15-second deadline spans retry, failover, and forwarding. Ordinarily the SDK has up to three attempts of at most
three seconds on one endpoint. Additional endpoints do not extend the budget. The remaining timeout follows the request
to the owner.

An expired budget can surface `DeadlineExceeded` or the last transport failure; caller cancellation surfaces
`OperationCanceledException`. A request already sent can have changed state. See
[When a write response is lost](consistency.md#when-a-write-response-is-lost).

For `GetOrAddAsync` the deadline starts after the value factory returns. Concurrent callers on one cache instance can
share a factory for the same key. A canceled caller stops waiting; the factory token cancels only once all waiters cancel.

Overall budget expirations increment `squirix_rpc_timeouts_total` with `scope=overall` and `kind=deadline_budget`.

## Testing

The public client tests cover a reachable endpoint with an unavailable standby, warm-up without a reachable peer,
and an operation whose endpoints hang. Forwarding tests check that the owner receives no more time than the entry
node has left.

<!-- markdownlint-disable-next-line MD033 -->
<a id="what-this-is-not"></a>

## Failover Limits

A client can switch which node it talks to. The server determines key ownership and changes leaders. Configure
[automatic failover](clustering.md#automatic-failover) when a group must replace a failed leader.
