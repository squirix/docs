# Consistency

<!-- description: Compare when writes become visible, when they are acknowledged, and what survives a node failure. -->

A single-key write executes on the node that owns the key, or on the leader of its replica group. The deployment mode
determines when that node can acknowledge the write and whether another node can continue serving the key after a failure.

## Guarantees

| Deployment | When a write becomes visible | What happens if the owner stops |
| --- | --- | --- |
| RF=1, in memory | The owner applies it to memory. | Its keys are unavailable while it is down. A restart does not recover the in-memory entries. |
| RF=1, persistent | The owner appends to its local journal, waits for the flush, then applies the mutation to memory. | Restart the owner with its data directory to recover the stored entries. |
| RF=2 | The replica group requires both members for synchronous writes. | Losing either member stops writes. The group does not elect a replacement leader. |
| RF≥3 | Replicated writes use the group log for durability and require a majority. Memory apply does not wait for a separate cache-journal flush. | With automatic failover enabled and a majority available, the group can elect a replacement. Without it, the owner's keys remain unavailable until the owner returns. |

See [Clustering and routing](clustering.md) for deployment prerequisites and [Journal group commit](journal-group-commit.md#durability-guarantee)
for the local flush guarantee.

The SDK sends a separate request for each value, entry, or expiration read. This lets a read started after a completed
write ask the owner for current state. Memory pressure may reject a growing mutation before persistence. A journal at its
disk quota can reject a durable append with `JOURNAL_DISK_QUOTA`.

<!-- markdownlint-disable-next-line MD033 -->
<a id="when-a-write-response-is-lost"></a>

## Lost Write Responses

Consider a write that the server applies just before the connection drops. The client did not receive a success response,
but the value may already have changed. `CommitOutcomeUnknownException` reports that uncertainty. A later read shows the
current value. It cannot identify which writer produced it.

The SDK can retain the operation identifier across supported retry attempts in a replica group. A separate application
call starts a new operation. Reconcile the result using application state before repeating a non-idempotent change.
See [client failover](bootstrap-client-failover.md) for retry conditions and deadlines.

## CAP and PACELC

A group without enough replicas to confirm a write refuses it. With quorum reads enabled, the leader checks that a
majority still recognizes its leadership before it serves a read. If it cannot confirm the read, it returns `Unavailable`.
This check adds a group round trip in a healthy cluster and prevents an isolated former leader from serving an
unconfirmed result. See [automatic failover and quorum reads](configuration.md#automatic-failover-and-quorum-reads).

These are the consistency tradeoffs behind the CAP and PACELC labels. The behavior of an individual request still
depends on replica factor, persistence, and the read and failover settings.

## Non-Goals

The public cache API provides single-key operations. It does not offer transactions across owners or automatic
rebalancing for the configured static topology. The [process chaos tests](testing/process-chaos.md) check register
histories for their exercised scenarios. They do not establish a cluster-wide proof.

For a failed deployment, see the [operational runbook](operational-runbook.md).
