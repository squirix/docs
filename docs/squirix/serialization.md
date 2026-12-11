# Serializer Customization

<!-- description: Choose how the SDK serializes cache values and keep existing values readable as application types evolve. -->

Register a source-generated JSON context for each application type you plan to cache, or supply your own
serializer. The context controls the JSON contract, including property names and converters. Consider what
existing readers can decode before changing the stored format.

The default serializer is `SystemTextJsonSerializer`. It uses the `System.Text.Json` metadata registered by the
application, including its naming and converter settings. See [Value encoding](api.md#value-encoding) for the
distinction between native values, JSON, and opaque bytes.

Client and server packages keep **separate** serializer hosts:

- **Client:** each `SquirixClient.ConnectAsync` session gets its own serializer from `SquirixClientOptions.Serializer`
  (or the built-in default when unset). The serializer instance is session-local; application JSON metadata registration is additive and process-wide.
- **Server:** keeps structured values as the validated UTF-8 JSON bytes the client sent and uses a built-in JSON encoder for
  the rare values it has to serialize itself. `SquirixServer.StartAsync`
  do not expose a serializer hook on `SquirixServerOptions`.

## Application Value Types

Create a client project and a named application type. Register a source-generated context for that type before the
connection is opened.

```bash
dotnet new console --framework net10.0 -o TypedCacheDemo
dotnet add TypedCacheDemo/TypedCacheDemo.csproj package squirix --prerelease
```

Use the following example to write and read the same type:

```csharp
using System;
using System.Text.Json.Serialization;
using System.Threading;
using Squirix.Client;

using var timeout = new CancellationTokenSource(TimeSpan.FromSeconds(15));
var cancellationToken = timeout.Token;

await using var client = await SquirixClient.ConnectAsync(
    static options =>
    {
        options.Endpoints.Add(new Uri("https://localhost:5001"));
        options.JsonSerializerContexts.Add(DocumentJsonContext.Default);
    },
    cancellationToken);

var cache = await client.GetCacheAsync<MyDocument>("documents", cancellationToken);
await cache.SetAsync("doc:1", new MyDocument { Id = 1 }, null, cancellationToken);

var result = await cache.GetValueAsync("doc:1", cancellationToken);
Console.WriteLine(result.Found ? $"Read document: {result.Value!.Id}" : "<missing>");

public sealed class MyDocument
{
    public int Id { get; init; }
}

[JsonSerializable(typeof(MyDocument))]
internal partial class DocumentJsonContext : JsonSerializerContext
{
}
```

The default serializer expects registered metadata for application types and throws `InvalidOperationException` if
none matches. Native strings and other directly encoded scalars do not need an application context.

## Remote Client Serializer

Set `SquirixClientOptions.Serializer` when opening a session that uses a custom representation.
Implement `ISquirixSerializer` and produce UTF-8 JSON for values that go through it.

```csharp
using System;
using System.Threading;
using Squirix;
using Squirix.Client;

using var timeout = new CancellationTokenSource(TimeSpan.FromSeconds(15));
var cancellationToken = timeout.Token;

await using var client = await SquirixClient.ConnectAsync(
    static options =>
    {
        options.Endpoints.Add(new Uri("https://localhost:5001"));
        options.Serializer = new MyCustomSerializer();
    },
    cancellationToken);

ICache<MyDocument> cache = await client.GetCacheAsync<MyDocument>("docs", cancellationToken);

await cache.SetAsync(
    "doc:1",
    new MyDocument { Id = 1 },
    new CacheEntryOptions { Expiration = TimeSpan.FromHours(1) },
    cancellationToken);
```

A session without a custom serializer uses the built-in default. Selecting a serializer for one session does not
rewrite existing entries or change the server's journal and snapshot frame formats.

<!-- markdownlint-disable-next-line MD033 -->
<a id="what-travels-on-the-wire"></a>

## Wire Format

The SDK maps supported scalars to native wire kinds. Other values, including decimals and structured objects, use the
JSON encoding path. With the default serializer, a typed `byte[]` is Base64 in JSON; the distributed-cache adapter sends
its bytes as an opaque binary payload. These encodings are distinct even when the original data is the same.

See [Value encoding](api.md#value-encoding) for how the client interprets an incoming value kind.

<!-- markdownlint-disable-next-line MD033 -->
<a id="compatibility-and-version-tolerance"></a>

## Version Compatibility

Treat a serializer change as a change to the payload contract. A stored entry can outlive the writer that produced it.
The current source preserves JSON and opaque binary values as bytes through journal and snapshot storage. Readers must
be able to decode values already in the cache, including after recovery.

1. Test a new reader with representative payloads written by the old deployment.
2. If old and new processes will overlap, test each reader with values produced by the other writer.
3. If either direction fails, migrate the entries or use a different cache name during the transition.

## Thread Safety

A session can use its serializer on overlapping calls. Custom implementations must be safe for that concurrency or
serialize their own access. The default serializer is stateless. Separate sessions can use different
implementations.

## Server Nodes

Server processes store the value kind and bytes. They do not need the application's DTO assemblies to handle
ordinary cache requests. The HTTP management listener uses its own JSON context. Keep readers and writers compatible
when sharing one cache name.

## Diagnostics

Investigate type or schema mismatches in the client first. Export `squirix_serializer_*` from the client-side
`Squirix` meter to see serializer activity. A journal or snapshot framing failure is a storage event and requires
the [recovery runbook](operational-runbook.md#recovery).

## Further Reading

See the [typed SDK reference](api.md#client-sdk) for read results, the [adapter](distributed-cache.md) for opaque
bytes, and the [snapshot reference](snapshot-format.md#value-kinds) for the stored representation.
