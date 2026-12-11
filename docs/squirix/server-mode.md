# Server Mode

<!-- description: Choose between running the server tool as a separate process and hosting a node inside a .NET application. -->

Use the server tool for a separate cache process. Use the server library if another .NET process must own the
node lifecycle. Clients connect over binary TCP in both modes. The RESP listener defaults to loopback port 6379.

For the .NET 10 build on Linux and macOS, use .NET 10.0.15 or a later .NET 10 patch.
Earlier .NET 10 builds can silently lose disk flush errors and are rejected at startup.

## Standalone Host

Install `squirix.server.tool` and run `squirix-server run` for a separate node. By default the SDK endpoint is
`tcp://localhost:5001`. Use `--tls` to protect the binary and RESP listeners and `--persist --data-dir data` to
enable local recovery.

Check the separate management address printed at startup before configuring health probes. See
[Observability](observability.md) for the routes. Configure the certificate through `SQUIRIX_TLS_CERTIFICATE_PATH`
and, if needed, `SQUIRIX_TLS_CERTIFICATE_PASSWORD`. For a local loopback exercise, the host can use a .NET
development certificate.

Client authentication and peer trust are separate. For a multi-node deployment configure [internode
mTLS](security/internode-mtls.md) along with the [listener and environment
settings](configuration.md#environment-variables).

## Embedded Server

Use the hosting library when the application controls node startup and shutdown. Install the server and client packages at the same version:

```bash
dotnet new console --framework net10.0 -o SquirixHost
dotnet add SquirixHost/SquirixHost.csproj package squirix.server --prerelease
dotnet add SquirixHost/SquirixHost.csproj package squirix --prerelease
```

Replace `SquirixHost/Program.cs` with the following example. The client is disposed before the server because their lifetimes are nested:

```csharp
using System;
using System.Threading;
using Squirix.Client;
using Squirix.Server;

using var timeout = new CancellationTokenSource(TimeSpan.FromSeconds(15));
var options = new SquirixServerOptions
{
    NodeId = "node-a",
    Uri = new Uri("tcp://localhost:5001"),
};
await using var server = await SquirixServer.StartAsync(options, timeout.Token);
await using var client = await SquirixClient.ConnectAsync(options.Uri, timeout.Token);
var cache = await client.GetCacheAsync<string>("embedded-demo", timeout.Token);
await cache.SetAsync("greeting", "hello", null, timeout.Token);
var result = await cache.GetValueAsync("greeting", timeout.Token);
Console.WriteLine(result.Found ? result.Value : "<missing>");
```

Run `dotnet run --project SquirixHost`. Stop any process already using the configured ports. A successful run prints
`hello`. Read `server.ManagementUri` to obtain the management endpoint. Call `options.UsePersistence("data")` before
startup to recover data after a restart.

To select a settings file, load it with `Configurator.LoadAsync(path, cancellationToken)` and pass the resulting
options to startup. The parameterless overload discovers `appsettings.json`. If the file or its cluster section is
absent, it chooses a free client port; invalid settings fail startup. Set an explicit URI when another process needs
a stable address.
