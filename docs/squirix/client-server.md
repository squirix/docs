# Client–Server Model

Two application processes can share cached values by connecting to the same deployment and opening the same
named cache. The client turns .NET values into payloads. The server owns the entries and decides where each
operation runs.

```text
application -> Squirix client SDK -> squirix server node(s)
```

<!-- markdownlint-disable-next-line MD033 -->
<a id="who-is-it-for"></a>

## Use Cases

Use this model if several .NET processes need to read and write the same named cache. Application processes run the
SDK. A node runs the server and owns cache state. It can run independently or be hosted through the server library.

## Why Squirix?

Use the SDK when application code wants typed values and expiration, while another process owns placement and storage.
Start with one node for a shared in-memory cache. Add persistence if the same node must recover entries after restart.
If another node must serve those keys after a failure, read the [replica-factor and failover rules](clustering.md).

The server offers single-key operations through the [SDK](api.md) and a limited [RESP command set](resp.md).

## Packages

Install according to the role the process owns. NuGet package IDs are lowercase; C# namespaces retain their declared casing.

| NuGet package | Role |
| --- | --- |
| [`squirix`](https://www.nuget.org/packages/squirix/) | Client SDK — `SquirixClient`, `ICache<T>`, serialization, connectivity |
| [`squirix.server`](https://www.nuget.org/packages/squirix.server/) | Server runtime — routing, durability, cache host (library) |
| [`squirix.server.tool`](https://www.nuget.org/packages/squirix.server.tool/) | Standalone `squirix-server` executable as a .NET global tool |
| `squirix.extensions.caching` | Microsoft `IDistributedCache` provider and HybridCache L2 |

```bash
dotnet add package squirix --prerelease
```

```bash
dotnet tool install --global squirix.server.tool --prerelease
```

```bash
dotnet add package squirix.server --prerelease
```

Use matching versions when the server tool, SDK, or adapter are installed separately.

## Responsibilities

The application chooses cache names, value types, serializer settings, and the client's bootstrap addresses. The node
owns routing, admission, and persistence. Moving durability to the server keeps application packages independent of the
storage runtime.

| Layer | Owns |
| --- | --- |
| **`Squirix` (client)** | `SquirixClient`, `ICache<T>`, serializers, bootstrap connectivity and transport failover |
| **`Squirix.Server` (runtime)** | Key placement, journal/snapshot/recovery, binary cache hosting, health/metrics |
| **`squirix-server` (host)** | Standalone process lifecycle and CLI |

<!-- markdownlint-disable-next-line MD033 -->
<a id="features-in-01"></a>

<!-- markdownlint-disable-next-line MD033 -->
<a id="choose-a-starting-point"></a>

## Getting Started

Choose features by what the application or operator needs to do.

| Need | Where to start |
| --- | --- |
| Share typed values between .NET processes | [Read and write a typed cache](getting-started.md#3-connect-and-use-a-typed-cache) |
| Add a shared tier to HybridCache | [Microsoft distributed caching](distributed-cache.md) |
| Connect a Redis client for supported single-key commands | [RESP endpoint](resp.md) |
| Recover entries after a restart | [Persistence](persistence.md) |
| Decide what remains available when a node fails | [Clustering and routing](clustering.md#consistency-guarantees) |
| Check whether a node can serve traffic | [Observability](observability.md#health-routes) |

## Further Reading

Follow [Getting started](getting-started.md) for a first round trip, [Architecture](architecture.md) for request boundaries, or [API reference](api.md) for an operation's result.
