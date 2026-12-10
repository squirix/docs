# HybridCache with Squirix as L2

This example verifies a shared L2 hit. The writer creates a value that includes its process ID. The reader starts with
an empty HybridCache L1 and can recover that value from the same Squirix backend.

## Start the backend

Start a node with the [server guide](../../server-mode.md). The sample uses `tcp://localhost:5001` by default.
Set `Squirix__Endpoint` to connect elsewhere and `SQUIRIX_SAMPLE_BEARER_TOKEN` if the node requires a JWT.

## Verify the shared value

From the product repository root, run:

```bash
dotnet run --project samples/hybrid-cache -- set demo
dotnet run --project samples/hybrid-cache -- get demo
```

Compare the printed process ID in the value from each command. Seeing the writer's ID in the reader confirms that the
value came from the shared tier. It does not show invalidation of an already-populated L1 in another process.
See the [provider guide](../../distributed-cache.md#hybridcache-across-processes) for that behavior.
