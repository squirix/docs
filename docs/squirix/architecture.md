# Architecture

<!-- description: Follow a cache request from the .NET client to the node that owns the key. -->

A key has one place where its operation is decided. A client can reach a different node, so the request can cross a
server-to-server boundary before any mutation runs. This page follows a request through those boundaries.

<!-- markdownlint-disable-next-line MD033 -->
<a id="packages-and-process-boundaries"></a>

## Packages and Processes

| Package | Responsibility |
| --- | --- |
| `squirix` | Opens client sessions, provides typed caches, and encodes and decodes application values. |
| `squirix.server` | Hosts cache, peer, and management listeners and owns placement, admission, execution, and recovery. |
| `squirix.server.tool` | Runs a standalone server process through the `squirix-server` command. |
| `squirix.extensions.caching` | Adapts Squirix to `IDistributedCache` for applications such as HybridCache. |

The client and server compile shared C# cache messages and codecs. Neither runtime assembly references the other.
An application can install a client without the server hosting and durability dependencies. See
[Client and server model](client-server.md) for package selection.

## Follow a Request

1. The SDK opens a TCP connection with optional TLS and authenticates it if required. It sends a cache name, key, and
   operation using the binary cache contract.
2. The receiving node validates the request and resolves the owner from its configured ring. For a replicated group,
   that may require finding its current leader.
3. If needed, the entry node forwards to a peer through the dedicated mTLS transport. The peer checks the routing
   context before executing the operation.
4. The owner executes the cache operation. In ephemeral mode the entries last for the life of the process. With local
   persistence it applies after the journal flush. In replica mode it executes through the group's commit and apply
   pipeline.
5. A response carries an operation result or error. A missing response is not evidence that a mutation was rolled back.

See [Consistency](consistency.md) for acknowledgement, failover, and unknown outcomes. Use [Observability](observability.md)
to separate listener health from logical operation and replication behavior.

## Values and Protocols

The SDK controls application serialization. Encoded values have a kind, so one cache can store numbers, text, binary
payloads, JSON bytes, or null. Names identify server caches independently of CLR type. Clients sharing one name must
agree on a payload contract. The server's journal and snapshot encode stored values without application assemblies.

The cache client negotiation uses `SQB3`. The codec can negotiate extended lengths for large payloads, and ingress
checks declared sizes against the relevant limits. Peer traffic uses versioned frames over the `squirix-peer/2` ALPN
listener. Owner forwarding, quorum operations, and state transfer share this authenticated peer transport.
Management HTTP and the optional RESP listener are separate surfaces.

See the [API reference](api.md#wire-contract) for cache operations and [Serialization](serialization.md) for application
types. The binary frames are internal to the SDK and server; coordinate package versions before upgrading.

## Server Ownership

The cluster layer owns ring placement, membership inputs, owner routing, and group leadership. Node orchestration
connects those components to the listeners, local storage, admission, and diagnostics. The CLI owns process startup and
shutdown, and the hosting package exposes those lifecycle boundaries to embedded .NET applications.

[Acorin Storage Engine](architecture/acorin.md) describes the proposed local storage engine and its RAM and disk
behavior.

## Replica Sets

Each configured replica group keeps an ordered history for its owner range. With automatic failover enabled and enough
votes, a follower can take leadership. A follower missing compacted history receives a state transfer before it
resumes normal apply. Read [Clustering and routing](clustering.md) for deployment behavior and
[Replication consensus](architecture/replication-consensus.md) for elections, quorum reads, and replica recovery.
