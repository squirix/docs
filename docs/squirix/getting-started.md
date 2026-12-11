# Quick Start

Start a local server, write a string from a .NET client, and read it back. The loopback setup uses memory and
plain TCP. Use it to check your integration before configuring TLS, authentication, or persistence.

Already using ASP.NET Core HybridCache? See [switching from Redis or Garnet to Squirix](distributed-cache.md#switch-from-redis-or-garnet-to-squirix)
for the Squirix adapter.

Prerequisites:

- [.NET 10 SDK](https://dotnet.microsoft.com/download/dotnet/10.0) to run the examples below.
- Release packages built from the current source tree support both .NET 10 and [.NET 11](https://dotnet.microsoft.com/download/dotnet/11.0).
- Building repository sources uses the SDK selected by [`global.json`](https://github.com/squirix/squirix/blob/02ceba07182faaa815dfba652e30f57bd0528cb3/global.json).
- Docker Desktop with Linux containers for the Docker examples; the client example requires Compose 2.17 or newer.
- For the optional local TLS example, trust the development certificate with `dotnet dev-certs https --trust`.

<!-- markdownlint-disable-next-line MD033 -->
<a id="1-run-a-development-server"></a>

## 1. Start Squirix Server

Choose the global tool for this walkthrough. Use the Docker example to run several nodes, or build the server from
source to try checkout changes. Leave one server running while you work in the client terminal.

### NuGet Global Tool

Install the tool and start it from a directory that has no existing Squirix settings.

```bash
dotnet tool install --global squirix.server.tool
squirix-server run
```

The binary endpoint is `tcp://localhost:5001`. The management listener is separate. The default configuration
accepts local connections and stores entries in memory. Keep this profile on loopback if it has no JWT
configuration.

To try recovery, stop the process with Ctrl+C and start it with a data directory. Write entries after restarting in persistence mode.

```bash
squirix-server run --persist --data-dir data
```

Use the management listener to check health. A successful liveness response confirms that the process can answer HTTP. Check readiness before sending cache traffic.

```bash
curl http://127.0.0.1:5003/health
```

For metrics, enable collection and expose the [Prometheus endpoint](configuration.md#prometheus-metrics-prometheusmetrics) before scraping it.

```bash
curl http://127.0.0.1:5003/metrics
```

### Docker

Use the [Compose tutorial](examples/docker-client/README.md) to run three persistent nodes and a containerized SDK
client. It shows which ports are reachable from the host and how the client container trusts the development
certificate.

### From This Repository

Run the host project from the product repository root with the SDK selected by its
[global.json](https://github.com/squirix/squirix/blob/develop/global.json). Use the client project from the same
checkout for the next step.

```bash
dotnet run --project src/squirix.server.host/Squirix.Server.Host.csproj -- run
```

<!-- markdownlint-disable-next-line MD033 -->
<a id="2-add-the-client-sdk"></a>

## 2. Install Squirix SDK

In a second terminal, create the console app:

```bash
dotnet new console --framework net10.0 -o SquirixDemo
```

If the running server is a NuGet tool, install the matching SDK package:

```bash
dotnet add SquirixDemo/SquirixDemo.csproj package squirix
```

If you built the server from source, run from the repository root and reference the SDK project instead:

```bash
dotnet add SquirixDemo/SquirixDemo.csproj reference src/squirix/Squirix.csproj
```

<!-- markdownlint-disable-next-line MD033 -->
<a id="3-connect-and-use-a-typed-cache"></a>

## 3. Use Typed Cache

Use the endpoint printed at server startup. The example opens the `demo` cache, writes a string, and checks whether the key was found. Replace `SquirixDemo/Program.cs`:

```csharp
using System;
using System.Threading;
using Squirix.Client;

using var timeout = new CancellationTokenSource(TimeSpan.FromSeconds(15));
var cancellationToken = timeout.Token;

await using var client = await SquirixClient.ConnectAsync(new Uri("tcp://localhost:5001"), cancellationToken);

var cache = await client.GetCacheAsync<string>("demo", cancellationToken);
await cache.SetAsync("greeting", "hello", null, cancellationToken);

var lookup = await cache.GetValueAsync("greeting", cancellationToken);
Console.WriteLine(lookup.Found ? lookup.Value : "<missing>");
```

Run the client:

```bash
dotnet run --project SquirixDemo
```

The program prints `hello`. A missing key is reported through `Found`. A transport or authentication failure surfaces separately.

For a TLS endpoint, use the server's `https://` URI. Trust its certificate through your environment. If the host
validates JWTs, supply a token provider that can return a fresh token after reconnect:

```csharp
using System;
using System.Threading;
using Squirix.Client;

using var timeout = new CancellationTokenSource(TimeSpan.FromSeconds(15));
var cancellationToken = timeout.Token;

await using var client = await SquirixClient.ConnectAsync(
    static options =>
    {
        options.Endpoints.Add(new Uri("https://cache-a.example.internal:5001"));
        options.Endpoints.Add(new Uri("https://cache-b.example.internal:5002"));
    },
    cancellationToken);
```

For expiry and renewal, see [Cache connection authentication](security/connection-authentication.md).

## CLI Reference

Use these commands while preparing a node or investigating startup:

```bash
squirix-server init [--settings appsettings.json]
squirix-server validate-config --settings appsettings.json [--strict]
squirix-server doctor [--settings appsettings.json] [--cache-eviction memory] [--memory-accounting]
squirix-server version
```

- `init` writes starter settings. Review the node identity and addresses before using them.
- `validate-config` checks the selected file and options before startup.
- `doctor` checks the environment as well as options. See [the data-directory probe](storage-maintenance.md#inspect-a-startup-failure) before pointing it at an existing directory.
- `version` reports the installed tool version.

## Next Steps

- Run two clients against the same cache in the [shared-cache example](examples/shared-cache/README.md).
- Integrate [Microsoft HybridCache](distributed-cache.md) or use the [RESP endpoint](resp.md).
- Choose a [server hosting mode](server-mode.md), then configure [persistence](persistence.md) and [replication](clustering.md) for the failures you need to tolerate.
