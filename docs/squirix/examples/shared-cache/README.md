# Shared Cache Example

<!-- description: Write a typed value from one .NET process and read it from another through the same cache server. -->

Run the same sample twice as separate processes. The writer stores a typed banner, and the reader proves it can retrieve
that value from the server without sharing application memory.

## Start a Server

Use the [server guide](../../server-mode.md). The sample defaults to `tcp://localhost:5001`. Set `Squirix__Endpoint` if the
server listens elsewhere or requires an `https://` connection. Set `SQUIRIX_SAMPLE_BEARER_TOKEN` when it requires a JWT.

## Write and Read

Run these commands from the product repository root:

```bash
dotnet run --project samples/shared-cache -- put welcome "Hello from the first process"
dotnet run --project samples/shared-cache -- get welcome
```

The second process prints `Hello from the first process`. To check miss handling, read an unused key. The sample reports
a miss and returns exit code 1. That is a normal cache result; a connection failure requires checking the address and
[authentication](../../security/connection-authentication.md).
