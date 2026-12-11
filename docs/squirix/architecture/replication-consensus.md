# Replication Consensus

<!-- description: Understand when a replica group can serve requests, elect a leader, and recover a lagging member. -->

A replica group keeps the committed history for the slots it owns. In [a Squirix 0.3 cluster](dynamic-cluster.md), the metadata catalog
tracks membership and slot ownership. The metadata group and each data group have separate quorums.

## Replica Group Bootstrap

A new member catches up as a learner before it can vote. A group changing its voting membership requires a majority of both the old and new
voter sets until the final configuration commits.

| Voters in the group | Majority |
| --- | ---: |
| 3 | 2 |
| 4 | 3 |
| 5 | 3 |

## Automatic Leader Election

When the leader becomes unreachable, a reachable majority can elect a member whose log includes the required history. The new leader applies
committed changes before those changes can be observed by clients. A former leader isolated from its quorum cannot continue acknowledging writes
or serving quorum reads.

A missing data quorum affects the slots assigned to that group. A missing metadata quorum blocks membership and ownership changes.
A data group that still has its own quorum can continue serving slots it owns and that are available for requests. A transfer fence that was
already committed stays in effect until the handoff can resume.

## Current-Term Commit

A new leader commits an entry in its own term before advancing the commit index over inherited log entries.
The server acknowledges a write after a durable majority commits it and the leader applies it. A surviving quorum can recover an acknowledged write
after leader replacement. If the client loses its response, the write may have committed. Follow the
[client retry rules](../bootstrap-client-failover.md) before resubmitting it.

## Quorum Reads

The leader confirms its authority with a majority and waits until the confirmed history has been applied locally. If it cannot establish that
authority, it refuses the read. A successful read reflects the latest committed value at the read's position in the group history, including a
subsequent removal or expiry.

## Replica-Group Snapshots

Snapshots let replicas recover and catch up after older log entries have been compacted.
Keep a stopped backup together with the deployment settings and identity that produced it. See
[backup and recovery](../operational-runbook.md#backup).

<!-- markdownlint-disable-next-line MD033 -->
<a id="group-log-retention-and-compaction"></a>

## Group Log Compaction

A group retains log entries needed by its replicas within the configured retention rules. A lagging or unavailable follower can delay
compaction. If the leader has already compacted the required entries, the follower needs a state transfer.

Use [readiness details](../diagnostics.md#readiness-details) to compare follower lag and retained log size.
See [persistence host defaults](../configuration.md#persistence-host-defaults) for compaction and retention settings.

## State Transfer

A follower that cannot catch up from the retained log receives a snapshot and the group's cache entries at the same applied index.
It then applies the remaining log entries. That copy does not count toward the write quorum until it becomes ready.

Monitor the copy's state and lag in [readiness details](../diagnostics.md#readiness-details). Keep the existing quorum available while
the transfer runs. If catch-up stalls, follow the [state transfer runbook](../operational-runbook.md#state-transfer).

## Replicated Mutation Effects

Replacement, removal, and expiry follow the same committed history as writes. Squirix checks an observed entry version and applies the
conditional update as a single operation. A slot transfer can temporarily refuse operations on the interval being moved.
Follow the [cluster routing and retry rules](../resp.md#redis-cluster-clients) for RESP clients.

## Expiry

The leader uses its clock to decide when a replicated key has expired. The removal becomes visible after it commits. If the leader cannot
commit expiry, a read that encounters the key can return `Unavailable` with `replica_expiration_pending` until a retry succeeds.
Synchronize member clocks to limit expiry timing differences after leadership changes.

## Capacity Eviction

When a replicated write selects an eviction victim, the victim and the write are recorded in the group's committed history.
See [server configuration](../configuration.md) for the available cache eviction settings.
