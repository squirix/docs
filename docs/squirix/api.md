# API Reference

Use this reference to look up operations on a named, typed cache. A read result carries a presence flag because
a stored null and a missing key are different outcomes. Check that flag before using the value. The SDK sends
cache operations over binary TCP with optional TLS. Health and metrics use HTTP.

The [`IDistributedCache` adapter](distributed-cache.md) for ASP.NET Core and HybridCache is available on NuGet starting with `0.2.0-preview.1`.

## Dynamic cluster management

[Manage a dynamic cluster](cluster-management.md) from a .NET host or a dashboard. Read snapshots, watch changes and track operations.
See [Cluster management permissions](cluster-permissions.md) for read access and command grants.

## Client SDK

Open one session with `SquirixClient.ConnectAsync`, then select a named cache and the type your application uses for its values.
Dispose the session when your application no longer uses it.

```csharp
using System;
using System.Threading;
using Squirix.Client;

using var timeout = new CancellationTokenSource(TimeSpan.FromSeconds(15));
var cancellationToken = timeout.Token;

await using var client = await SquirixClient.ConnectAsync(new Uri("https://localhost:5001"), cancellationToken);
var cache = await client.GetCacheAsync<string>("cache-name", cancellationToken);
```

Choose the operation according to the result you need:

| Method                                   | Purpose                           |
| :--------------------------------------- | :-------------------------------- |
| `AddAsync` / `TryAddAsync`               | Insert if absent                  |
| `SetAsync`                               | Upsert with optional expiration   |
| `UpdateAsync`                            | Update existing entry             |
| `GetValueAsync` / `GetEntryAsync`        | Read with explicit presence       |
| `GetExpirationAsync`                     | Read expiration metadata          |
| `GetOrAddAsync`                          | Read or insert factory value      |
| `RemoveAsync`                            | Delete key                        |
| `TouchAsync` / `RemoveExpirationAsync`   | Expiration management             |

Use `GetValueAsync` to distinguish a missing entry from a stored default value. Register [JSON metadata](serialization.md#application-value-types)
before creating a session that reads or writes application types.

<!-- markdownlint-disable-next-line MD033 -->
<a id="lookup-and-conditional-results"></a>

### Lookup and Conditions

A stored null is a hit. A missing value type can also have a default value such as zero. Use `Found` to distinguish these states.

| Entry state | `Found` | `HasExpiration` | `Expiration` |
| --- | --- | --- | --- |
| Missing or expired | `false` | `false` | `null` |
| Live, without TTL | `true` | `false` | `null` |
| Live, with TTL | `true` | `true` | Remaining `TimeSpan` |

`UpdateAsync`, `TouchAsync`, and `RemoveAsync` report false for a missing or expired key. `TryAddAsync` reports false for
an existing live key, even if its value is null. Use `AddAsync` when the same conflict should raise `CacheConflictException`.

### GetOrAdd Factory Execution

The SDK prepares a proposed value on the client, then sends a get-or-insert operation. The owner returns the live value
or inserts the proposal atomically. The factory can run when the key already exists. Keep effects that must happen exactly
once out of the factory.

Calls using the same cache instance and key can share an in-flight factory invocation. Canceling one wait does not cancel
the others. See [Operation deadline](bootstrap-client-failover.md#operation-deadline) for timing and cancellation.

### Expiration

Choose `Expiration` for a relative lifetime or `ExpiresAt` for an absolute deadline. Passing both to a write is invalid.
A relative lifetime starts when the server processes the write. The SDK converts an absolute client deadline to time
remaining; a deadline in the past is rejected. A lookup converts the server's remaining lifetime back to the client
clock when it reports `ExpiresUtc`.

`SetAsync` replaces the value and expiration together. Without an expiry option it clears any previous TTL.
`UpdateAsync` preserves expiration. `TouchAsync` sets it explicitly; `RemoveExpirationAsync` clears it.
Reading a typed cache does not renew expiration. Use the [distributed adapter](distributed-cache.md#expiration-and-errors)
if you need its sliding expiration policy.

<!-- markdownlint-disable-next-line MD033 -->
<a id="errors-returned-to-applications"></a>

### Client Errors

A cache miss belongs to the result. A transport failure, rejected write, or canceled operation follows an error path.

| Server response | SDK exception |
| --- | --- |
| Required operation id is missing | `OperationIdRequiredException` |
| Operation id is reused with a different fingerprint | `OperationIdReuseMismatchException` |
| `COMMIT_OUTCOME_UNKNOWN` | `CommitOutcomeUnknownException` |

For other transport failures, inspect `SquirixTransportException.StatusCode` and `Message`. Fix validation and
authentication errors before trying again. Read [client retry rules](bootstrap-client-failover.md) and
[unknown write outcomes](consistency.md#when-a-write-response-is-lost) before building application-level retries.

## Wire Contract

The SDK and server share a versioned binary codec. Use matching SDK and server packages. Application code normally
calls the SDK rather than constructing internal frames. The current codec exposes these operations:

| Wire RPC | SDK API | Notes |
| :-------------------------------- | :-------------------------- | :-------------------------------------------------------------------------------------------------------------------- |
| `SetEntry` | `SetAsync` | Upsert via `CacheEntryWire` |
| `TryAddEntry` | `TryAddAsync` / `AddAsync` | Insert-if-absent via `CacheEntryWire`; `AddAsync` throws when the key exists |
| `GetValue` | `GetValueAsync` | Value-only read; returns `found` + value |
| `GetEntry` | `GetEntryAsync` | Full entry read; returns `found` + entry (missing key → `found=false`, not an error) and the time left (`remaining`) |
| `GetExpiration` | `GetExpirationAsync` | Expiration metadata only; handler reads via runtime `GetEntry` |
| `GetOrAdd` | `GetOrAddAsync` | Single RPC with `CacheEntryWire`; client runs factory locally, server get-or-insert atomically; no value on add |
| `Update` | `UpdateAsync` | Update value if key exists via `CacheEntryWire` (value field only) |
| `Remove` | `RemoveAsync` | Removes an entry and reports whether it was present. |
| `Touch` | `TouchAsync` | Relative expiration in .NET ticks |
| `RemoveExpiration` | `ICache<T>.RemoveExpirationAsync` | Clears an existing expiration. |
| `SetDistributed` | `IDistributedCache.SetAsync` | Stores opaque bytes and their expiration policy. |
| `GetDistributed` | `IDistributedCache.GetAsync` | Reads the current value and renews sliding expiration when applicable. |
| `RefreshDistributed` | `IDistributedCache.RefreshAsync` | Renews sliding expiration without returning the value. |

Set and TryAdd send the resulting entry payload. The SDK uses a single cache RPC per exported operation; for example,
it does not implement GetOrAdd as a remote read followed by a separate remote insert. The server can compose runtime
calls inside one request. See [Architecture](architecture.md) for the client and peer protocol boundaries.

### Value Encoding

Presence is separate from the value kind. The encoded kind lets the receiver tell a present null from an empty binary
payload and reconstruct native scalars without treating them as JSON strings.

| Kind | Used for |
| :--- | :------- |
| `null_value` | `null` |
| `string_value` | `string` |
| `int64_value` | `int` and `long` |
| `double_value` | `double` |
| `bool_value` | `bool` |
| `json_utf8` | JSON values such as objects, arrays, `decimal`, and numbers of a JSON element |
| `binary_value` | opaque bytes, including an empty byte array (since `0.1.0-preview.11`) |

A serializer should produce one UTF-8 JSON value. After 0.2.0, the current server source stores those bytes without
parsing the JSON at admission or recovery. A client can report a decode error if the stored payload is malformed or
does not match its requested type. `ICache<object>` reads native integers as `long`, JSON as `JsonElement`, and binary
values as `byte[]`. A typed `ICache<byte[]>` can also receive binary values.

The replica-group retry path retains the request's operation ID. The SDK generates it once per call; a caller using the
wire must meet the operation's identity rules. A reused ID with different mutation content is rejected. A fresh SDK call
has a fresh identity. On a node without groups, an unconfirmed sent mutation can throw `CommitOutcomeUnknownException`.

A distributed-cache read may renew sliding expiration atomically with the observed value. If retried, it reads the entry
again and may return a newer value or a miss.

### Entry Limits (v0.1)

Compare requests using encoded value size. The SDK's serialization can expand a value. The distributed adapter
sends its byte payload directly. Ingress checks the declared size before allocating the full request body.

| Limit | Value |
| :---- | :---- |
| Serialized value without replication | 512 MiB |
| Serialized value with replication | 32 MiB |
| Tags per entry | 32 |
| Tag key UTF-8 size | 256 bytes |
| Tag value UTF-8 size | 1024 bytes |

The typed SDK does not expose tag assignment. Raw entry writes that contain invalid tags yield `INVALID_ENTRY_TAGS`;
oversize payloads yield `PAYLOAD_TOO_LARGE`. Other admission failures include `TOO_MANY_REQUESTS`,
`MEMORY_PRESSURE`, and `JOURNAL_DISK_QUOTA`. Treat these separately from a cache miss.

Replica groups can replay a committed outcome over retries, restart, or leader change. The window is at least 30 seconds
by the answering node's clock. If node clocks differ by no more than 10 seconds, it is at least 20 seconds after the
leader decided the write. A conditional operation that produced no committed result may be evaluated against current state
again. See [client failover](bootstrap-client-failover.md) for the shared 15-second operation budget.

## Cache Keys

Measure a key with `string.Length`, which counts UTF-16 code units. The limit is 1024. Null, empty, whitespace-only,
and control-character keys throw `ArgumentException` at the SDK boundary. A malformed wire key returns
`InvalidArgument` with `INVALID_CACHE_KEY`. Unlike cache names, valid keys are not limited to ASCII.

## Cache Names

Two clients that open the same name address the same server namespace even if they use different CLR types. The type
parameter controls serialization in each client. Agree on a payload schema across those clients or use different names
for incompatible values. See [Cache name validation](cache-name-validation.md) for accepted names and error mapping.
