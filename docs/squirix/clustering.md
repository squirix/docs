# Clustering and Routing

Choose a replica factor based on which failures the deployment must tolerate. A fixed topology assigns each key
to one owner. Replication gives the owner a group that can retain its writes. Whether those keys stay available
through a failure depends on the group size and failover settings.

For Squirix 0.3 preview, see [dynamic cluster setup](architecture/dynamic-cluster.md) for Redis-compatible slot routing,
node admission, and automatic failover. The static topology described below applies to the 0.2 deployment.

## Static Topology

Every node builds its ring from the configured cluster ID, virtual-node count, and peer identities. The ring maps keys
to owners. Replication places copies of an owner's log, so it does not change the client key space. Update topology only
through a supported deployment or migration procedure. See [Configuration](configuration.md#cluster-settings).

## Client Bootstrap Endpoints

Give the SDK addresses drawn from the same deployment. If it cannot reach one, it can try another within its operation
budget. It does not use that list to assign keys. Start from the [connection example](getting-started.md#3-connect-and-use-a-typed-cache)
and check [retry rules](bootstrap-client-failover.md) before choosing client timeouts.

## Consistency Guarantees

Use replica factor to decide which failures the cluster should tolerate.

| Replica factor | Availability |
| --- | --- |
| RF=1 | Each node owns its own keys. Persistence, when enabled, is per node. Its keys are unavailable while it is down. |
| RF=2 | Synchronous mirror. Writes require both members. Losing either member stops writes, and no replacement leader is elected. |
| RF>=3 | With persistence and mTLS, writes require a majority. Automatic failover is opt-in. With it off, the owner's keys are unavailable while that owner is down. |

Persistence, write acknowledgement, and read confirmation are separate decisions. See [Consistency](consistency.md) for
the guarantees an application can rely on.

<!-- markdownlint-disable-next-line MD033 -->
<a id="starting-a-replica-group"></a>

## Replica Group Startup

An empty directory holds an unseeded copy. It does not vote, campaign, lead, or take entries. The same state occurs on a
new node and on a node that lost its disk; the group must determine which case it is.

**First start.** Start the members together. The owner asks the other members whether they have unseeded copies of the
same topology. Once all accept, it completes its own copy and the group can start. Do not wait for one new node to become
ready before starting the next: every member of each new group must be reachable.

**One member lost its directory.** On a running group the current leader can repair the empty copy. Before transferring
state, it checks terms from a majority drawn from members that kept their copies, counting itself and excluding the
wiped member. A higher term makes it step down. On successful transfer, the repaired member records the current term and
its vote for the leader before it starts accepting entries.

**Too many members lost state.** Without enough surviving copies, that repair cannot proceed. If every member loses its
state, startup cannot distinguish the result from a new group, and it starts empty. With failover disabled, nobody else
can take over a wiped owner. Do not put an older RF>1 backup into a live cluster; restoring an old vote or term can
invalidate the election assumptions.

Check `replica_readiness` in logs when `/health/ready` returns 503. `doctor` reports `member unseeded offered` or
`member unseeded not-offered`. Use the [recovery runbook](operational-runbook.md#state-transfer) for the next checks.

## Automatic Failover

Use RF of at least three with replication, persistence, and internode mTLS. On empty directories enable both
`AutomaticFailoverEnabled` and `QuorumReadsEnabled` on every node. Their values are part of the topology fingerprint.
A running directory cannot adopt different values by editing its settings. See
[configuration and compatibility](configuration.md#automatic-failover-and-quorum-reads).

1. Heartbeats stop when an owner fails. After an election timeout and jitter, an eligible follower seeks a majority.
2. A winning candidate must commit an entry in its own term before serving. Without a majority or an authorized leader,
   the group returns `Unavailable`. With quorum reads enabled, the leader needs a fresh confirmation before returning a read.
3. The receiving node can reroute once after a stale-leader refusal; waits and forwards use the same remaining attempt and
   operation budgets. A longer outage can surface as `Unavailable` or `DeadlineExceeded`.
4. A former leader with its directory intact rejoins as a follower. If it needs entries already compacted, a
   [state transfer](operational-runbook.md#state-transfer) repairs the copy.

A graceful stop relinquishes leadership as draining begins. An append or apply stall can also make an electable leader
give up authority when another majority can take the group. See the [protocol rules](architecture/replication-consensus.md)
for election timers, stuck apply or log conditions, latched failures, and follower eligibility.

A refusal that establishes nothing was written is different from an unknown result. If the client loses confirmation of
a write, see [When a write response is lost](consistency.md#when-a-write-response-is-lost). The SDK retains an operation
identity across retries where the protocol allows it. A read that cannot confirm leadership or wait for apply fails
instead of returning an unconfirmed value.

Watch per-group `squirix_replication_role` and `squirix_replication_term`, and check readiness during a transition.
`doctor` reports directory state; it does not tell you which peer currently leads a live group.

## Multi-Node Deployment

Use the [Compose deployment](containerization.md) to see three persistent RF=3 nodes with mTLS. Use matching versions,
topology settings, and peer identities. The external client endpoint and the dedicated peer endpoint have different
certificate and authentication requirements.

```bash
squirix-server validate-config --settings docker/node-a/appsettings.json --strict
squirix-server validate-config --settings docker/node-b/appsettings.json --strict
squirix-server validate-config --settings docker/node-c/appsettings.json --strict
```

Use host ports for clients outside Compose and service DNS names for clients on the Compose network. See
[Internode mTLS](security/internode-mtls.md) before replacing the development trust material.

## Ring Agreement

The ring fingerprint covers the cluster ID, virtual-node count, and set of peer node IDs. Peer order and addresses
do not change key placement. The broader replication topology has additional inputs such as replica factor and generation.

Each forwarded call carries the sender's ring fingerprint. The receiving node compares it before executing the owner
operation. Investigate a ring mismatch by comparing effective settings on both nodes. Do not fix it by retrying the
same write against an inconsistent peer. See
[Activated topology stamp](configuration.md#activated-topology-stamp-topologystamp) for the durable check.
