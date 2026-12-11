# Related Projects

<!-- description: Compare caching systems by client API, wire protocol, and behavior during failures. -->

Use this comparison to decide which systems to evaluate. Compare programming models, protocols, and failure
guarantees against your workload. The comparison reflects upstream documentation available in October 2026. See
[Sources](#sources) for details.

## Squirix in Brief

Squirix provides a typed .NET cache API, single-key operations, static routing, and optional persistence and replication.
Evaluate the deployment mode you need: a loopback process, a persistent standalone node, and an automatically failing over
replica group have different guarantees. See [Consistency](consistency.md) and the [API reference](api.md).

## Overview

Use this table to shortlist systems. Check the upstream docs for the exact operation and topology you will deploy.
A server may expose more than one consistency model or replication mode.

| Project                                                     | Server runtime | Replication                                             | Consistency of the main key-value path               |
|-------------------------------------------------------------|----------------|---------------------------------------------------------|------------------------------------------------------|
| squirix                                                     | .NET           | Majority commit per replica group, leader election      | CP; quorum reads with automatic failover (RF>=3)     |
| [Kahuna](#kahuna)                                           | .NET           | Raft group per partition                                | Strong; transactions with snapshot isolation         |
| [Slik.Cache](#slikcache)                                    | .NET           | Raft (dotNext)                                          | Leader-based; model not documented                   |
| [NCache](#ncache)                                           | .NET           | Synchronous or asynchronous replica updates             | Depends on topology and replication mode             |
| [Apache Ignite 3](#apache-ignite-3)                         | JVM            | Raft                                                    | ACID transactions, snapshot isolation                |
| [Hazelcast](#hazelcast)                                     | JVM            | Raft for the CP Subsystem; partition backups elsewhere  | CPMap linearizable; `IMap` and other structures AP   |
| [Garnet](#garnet)                                           | .NET           | Asynchronous leader-follower log shipping               | Async replicas can lag                               |
| [Redis Cluster](#redis-cluster-and-redisraft)               | C              | Asynchronous                                            | Not CP; can lose acknowledged writes                 |
| [RedisRaft](#redis-cluster-and-redisraft)                   | C (module)     | Raft                                                    | Strong; not production-ready per its README          |
| [etcd, Consul, ZooKeeper](#etcd-consul-and-zookeeper)       | Go / Java      | Raft / ZAB                                              | Read guarantees depend on API and mode               |

## .NET Projects

### Kahuna

Evaluate Kahuna when coordination primitives or transactions are part of the same workload as key/value access.
Compare lease and fencing behavior, transaction isolation, and failure recovery. Squirix's typed cache operations do
not provide those transaction or lock APIs.

### Slik.Cache

Compare its .NET integration, Raft topology, and supported deployment modes. In particular, check what a reader is
promised after a leader change and how the project documents recovery.

### dotNext Raft (DotNext.Net.Cluster)

DotNext Raft is a coordination component rather than a complete cache deployment. Consider it if the application owns the surrounding server, persistence policy, and public API.

### NCache

Compare the chosen NCache topology and replication mode with the failure behavior you need. Check support for the
.NET APIs and operator tools that matter to your application as well as package and deployment choices.

### Garnet

Compare the RESP operations your clients already use, along with the replication and durability of the selected
Garnet mode. A Redis-compatible command surface does not establish the same acknowledgement or failover behavior.

## JVM Data Grids

### Apache Ignite 3

Consider the data model and transactions as well as the platform. If the workload needs a database rather than a
typed single-key cache, evaluate its transaction and placement model directly.

### Hazelcast

Identify the particular data structure first. The CP subsystem and partitioned maps have different guarantees.
Compare the structure your application uses rather than assigning a single consistency label to the platform.

## Other Key-Value Systems

<!-- markdownlint-disable-next-line MD033 -->
<a id="redis-cluster-and-redisraft"></a>

### Redis Clustering

Compare the stock cluster's asynchronous replication with the specific Raft integration and release you are
evaluating. Check acknowledged-write loss, operation coverage, and maintenance status in the upstream docs.

<!-- markdownlint-disable-next-line MD033 -->
<a id="etcd-consul-and-zookeeper"></a>

### Coordination Systems

These systems commonly hold coordination or service-discovery state. For an application cache workload, compare
object sizes, throughput, and latency separately from strong reads, watches, and membership behavior.

## Sources

- Kahuna: [Kahuna.Server on NuGet](https://www.nuget.org/packages/Kahuna.Server), [kahunakv/kahuna](https://github.com/kahunakv/kahuna),
  [Kommander on NuGet](https://www.nuget.org/packages/Kommander)
- Slik.Cache: [Insvald/Slik](https://github.com/Insvald/Slik)
- dotNext: [.NET Foundation project page](https://dotnetfoundation.org/projects/dotnext)
- NCache: [product page](https://www.alachisoft.com/ncache/), [partition-replica replication
  modes](https://www.alachisoft.com/resources/docs/ncache/admin-guide/partitioned-topologies.html)
- Garnet: [cluster replication](https://microsoft.github.io/garnet/docs/cluster/replication)
- Apache Ignite: [transactions](https://ignite.apache.org/features/transactions.html), [Apache.Ignite on NuGet](https://www.nuget.org/packages/apache.ignite)
- Hazelcast: [CP Subsystem](https://docs.hazelcast.com/hazelcast/5.5/cp-subsystem/cp-subsystem)
- Redis: [Jepsen analyses](https://jepsen.io/analyses), [jepsen-io/redis](https://clojars.org/io.jepsen/redis), [redislabs/redisraft](https://github.com/redislabs/redisraft)
