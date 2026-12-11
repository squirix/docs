# Microsoft Distributed Caching

Use the Squirix adapter when an ASP.NET Core application expects `IDistributedCache` or needs a shared
HybridCache L2. The adapter sends byte payloads and their expiration policy to the server. Keep the adapter,
client, and server on matching versions.

<!-- markdownlint-disable-next-line MD033 -->
<a id="switch-from-redis-or-garnet-to-squirix"></a>

## Migrating to Squirix

Keep `AddHybridCache` and switch the distributed provider registration from `AddStackExchangeRedisCache` to
`AddSquirixCache`. Install the provider version that matches the server:

```shell
dotnet add package squirix.extensions.caching --prerelease
```

Point it to the binary cache listener:

```csharp
using Microsoft.Extensions.DependencyInjection;

builder.Services.AddSquirixCache(options =>
    options.ClientOptions.Endpoints.Add(new Uri("https://cache.example.com:7443")));
builder.Services.AddHybridCache();
```

This changes where the application stores shared bytes. Entries in the previous backend stay there.

## Expiration and Errors

A miss returns `null`. A stored empty payload returns an empty byte array. Backend failures and cancellation reach the
caller, and a cancelled wait can leave a mutation committed.

| Operation | Effect |
| --- | --- |
| `Set` | Replaces the payload and its expiration policy. The owner computes relative TTL against its clock. With both absolute options, the earlier deadline wins. |
| `Get` | Returns the current bytes and renews sliding expiration on the same entry when applicable. A retry reads again and can return newer bytes or a miss. |
| `Refresh` | Renews sliding expiration up to the absolute deadline. Missing and absolute-only entries are unchanged. |

Empty expiration options produce an entry without a TTL. If a caller times out, check the application state before
retrying a mutation whose outcome is unknown.

## Upgrading

Upgrade the server, SDK, and adapter as a compatible set. Before switching versions, check wire and data format
compatibility. For an incompatible version with no migration, use empty directories and retain the previous packages
and directories for rollback. See the [upgrade procedure](operational-runbook.md#upgrade).

## HybridCache Across Processes

Each app process owns an L1 cache. Squirix stores the serialized shared L2 payload. A remote removal or update can leave
an old value in another process's L1 until `LocalCacheExpiration` expires. Set it to the longest staleness the
application can tolerate. Use the [two-process sample](examples/hybrid-cache/README.md) to verify an L2 hit from a fresh process.
