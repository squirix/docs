# Why Squirix?

<!-- description: A high-performance CP distributed cache for .NET with automatic leader failover. -->

A player lists a sword for 100 coins. After a network split, the side with a majority elects a leader and commits a
price update to 120 coins. A buyer clicks Buy while their game server can reach only the isolated node, which still
holds the old price. The marketplace can ask the buyer to retry when the cache cannot confirm a read.

The scenarios below use three replicas with automatic failover and quorum reads enabled.

## Network Partitions

Node A loses contact with B and C. It can still accept connections, but without a majority it returns `Unavailable`
for reads it cannot confirm. B and C can elect a leader and resume reads and writes for the affected keys.

![Network partition in a three-replica group. An isolated node returns Unavailable while the side with two replicas elects a new leader.](../assets/why-squirix-network-split.svg)

## Leader Failover

The leader sends success after a majority durably records the write. If that leader goes down, the surviving
majority can elect a new one. The same client session can read the committed listing price and submit the next update.
Requests to the affected group can briefly fail during the election.

![Three stages of failover. A and B record the price of 120 coins, A crashes, and the client reads that price from the new leader B.](../assets/why-squirix-leader-failover.svg)

## Lost Write Responses

The Squirix SDK keeps the same operation ID across automatic retries of a replicated write, even when it switches
endpoints. If a retry reaches the replica group within the replay window, the group can return the committed
operation's original outcome without applying the write again.
If the SDK reports a deadline or an unknown commit outcome, treat the write as potentially committed. A separate
SDK call gets a new operation ID.

![After a lost response, the SDK retries with the same operation ID and receives the original success.](../assets/why-squirix-write-retry.svg)

## Cache Guarantees

| Requirement | What Squirix provides |
| --- | --- |
| A decision needs the current cached value | A successful quorum read reflects writes to that key committed before the read began. |
| Acknowledged updates must survive losing a node | A write is committed after a majority durably records it. With automatic failover, two of three replicas can elect a leader. |
| A cache miss and a cluster failure must be distinguishable | A missing key is a cache miss. An election or loss of quorum can return `Unavailable`. |
| Quorum reads must fit the latency budget | A majority check adds a network round trip. The leader reads the value from memory. |

The guarantees apply per key at the Squirix server. The marketplace still validates and commits purchases in its
transaction store. Use the .NET SDK for shared listing prices, eligibility rules, or
versioned configuration that need quorum reads. Squirix also works as the shared L2 behind Microsoft HybridCache
for services whose application instances can serve an older L1 value until its local expiration.

## Failover Demo

Run the three-node demo from the root of the Squirix source checkout. It writes 96 keys and stops a replica group leader with `SIGKILL`.
After failover, the same client session reads the original values, then updates and verifies all 96 keys.

```shell
dotnet run --file tools/sqr-docker-failover.cs --
```

[Demo prerequisites and expected output](../examples/docker-client/FAILOVER.md)
