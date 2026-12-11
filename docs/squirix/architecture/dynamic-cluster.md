# Dynamic cluster setup

Squirix 0.3 uses a dynamic catalog for every cluster deployment. Use compatible 0.3 builds of the SDK and server.
Set `GenesisManifestPath` for a bootstrap node or `Join` for a new member. Returning nodes can restore their durable identity from disk.
Remove legacy `Peers`, `VirtualNodes` and `ConfigurationGeneration` settings before starting a 0.3 server.

Use the same Squirix server build on all nodes. Give each node a fresh persistent volume and a unique node ID.
Squirix refuses to initialize or join from a volume that holds a static cluster or standalone cache. Keep those volumes with their original deployment.
The new cache starts empty. See the [0.3.0 breaking changes](../release-notes/v0.3.0.md) before moving clients from a 0.2 deployment.

## Prepare the listeners

Each node uses a native HTTPS listener, a dedicated peer listener with mutual TLS, and a TLS RESP listener at distinct addresses.
Advertise addresses that the intended clients and peers can reach. Native and Redis clients connect to their respective advertised addresses.

For the peer listener, provide a certificate issued by your cluster CA with a common name equal to the node ID.
Set `SQUIRIX_CLUSTER_MTLS_CA_PATH`, `SQUIRIX_CLUSTER_MTLS_CERT_PFX_PATH` and `SQUIRIX_CLUSTER_MTLS_INTERNAL_PORT` on each host.
If the PFX requires a password, set `SQUIRIX_CLUSTER_MTLS_CERT_PFX_PASSWORD`.
Follow the [external listener setup](../getting-started.md#1-run-a-development-server) and [client authentication guide](../security/connection-authentication.md).
Enable the RESP listener with `SQUIRIX_RESP_ENABLED=true` and set `SQUIRIX_RESP_PORT` to match the advertised RESP port.
The default RESP bind address is loopback. Set `SQUIRIX_RESP_BIND_ADDRESS` to an interface reachable by the clients.
Use `https://` for both native and peer origins and `rediss://` for RESP. Each origin needs a distinct host and port combination.

## Bootstrap three nodes

Create one `genesis.json` and copy it to each bootstrap host. Use a new cluster UUID and a distinct incarnation UUID for each member.

```json
{
  "Version": 1,
  "ClusterId": "7676fe24-1297-4fbf-a0fa-7802b65b6480",
  "Voters": [
    {
      "NodeId": "a",
      "Incarnation": "c6f4b0a1-9417-4ca6-b6ce-3ea30b5c3808",
      "NativeAddress": "https://a.example.test:7100/",
      "PeerAddress": "https://a.example.test:7200/",
      "RespAddress": "rediss://a.example.test:7300/"
    },
    {
      "NodeId": "b",
      "Incarnation": "3c27ca58-dd9f-4f8f-88cf-eae4a0857c2d",
      "NativeAddress": "https://b.example.test:7100/",
      "PeerAddress": "https://b.example.test:7200/",
      "RespAddress": "rediss://b.example.test:7300/"
    },
    {
      "NodeId": "c",
      "Incarnation": "93f40827-4396-410b-b2c5-b8299e662abb",
      "NativeAddress": "https://c.example.test:7100/",
      "PeerAddress": "https://c.example.test:7200/",
      "RespAddress": "rediss://c.example.test:7300/"
    }
  ]
}
```

The three entries in `Voters` elect the metadata leader. RF4 and RF5 use the same three metadata voters and add one or two entries to `DataMembers`
using the same fields. Set `ReplicaCount` to the combined member count. All hosts use the same manifest and replica count.

Use this `appsettings.json` on node `a`. Change `NodeId`, `Uri` and `DataDirectory` on the other hosts.
Keep `RebalanceDiagnosticSlot` set to `0` on all three bootstrap hosts for this rehearsal. Omit it for normal balancing.

```json
{
  "Squirix": {
    "Cluster": {
      "ClusterId": "7676fe24-1297-4fbf-a0fa-7802b65b6480",
      "NodeId": "a",
      "Uri": "https://a.example.test:7100/",
      "ReplicaCount": 3,
      "PersistenceEnabled": true,
      "ReplicationEnabled": true,
      "AutomaticFailoverEnabled": true,
      "QuorumReadsEnabled": true,
      "RebalanceDiagnosticSlot": 0,
      "GenesisManifestPath": "genesis.json",
      "DataDirectory": "data/a"
    }
  }
}
```

Start all three hosts with `squirix-server run --tls --settings appsettings.json`. Poll `/health/ready` on the management listener printed at startup.
The catalog publishes the slot map after the data groups prove that they can serve it.

## Connect before joining the fourth node

Run this example from a client that can resolve the advertised names and trusts the server certificates.
Set `SQUIRIX_CLIENT_TOKEN` to a short-lived JWT for the check. In a long-running application, return a current token on every connection.
Leave this program running at each prompt while you follow the [join and failover checks](#verify-catch-up-promotion-and-failover).

```csharp
using System;
using System.Threading;
using System.Threading.Tasks;
using Squirix.Client;
using Squirix.Transport;

var jwt = Environment.GetEnvironmentVariable("SQUIRIX_CLIENT_TOKEN")
    ?? throw new InvalidOperationException("Set SQUIRIX_CLIENT_TOKEN.");
await using var client = await SquirixClient.ConnectAsync(options =>
{
    options.ClusterRoutingEnabled = true;
    options.Endpoints.Add(new Uri("https://a.example.test:7100/"));
    options.Endpoints.Add(new Uri("https://b.example.test:7100/"));
    options.Endpoints.Add(new Uri("https://c.example.test:7100/"));
    options.BearerTokenProvider = _ => ValueTask.FromResult(jwt);
});
var cache = await client.GetCacheAsync<string>("docs");
const string key = "process4193";
if ((await cache.GetValueAsync(key)).Found)
    throw new InvalidOperationException("Expected an empty cache.");
await cache.SetAsync(key, "native-pre-join");
await ReadExpectedAsync("native-pre-join");

Console.WriteLine("Press Enter after slot 0 has moved.");
_ = Console.ReadLine();
await ReadExpectedAsync("native-pre-join");
await cache.SetAsync(key, "native-before-stop");
await ReadExpectedAsync("native-before-stop");

Console.WriteLine("Press Enter after a successor is listed for slot 0.");
_ = Console.ReadLine();
await ReadExpectedAsync("native-before-stop");
await cache.SetAsync(key, "native-after-failover");
await ReadExpectedAsync("native-after-failover");

async Task ReadExpectedAsync(string expected)
{
    using var deadline = new CancellationTokenSource(TimeSpan.FromSeconds(30));
    while (true)
    {
        try
        {
            var result = await cache.GetValueAsync(key, deadline.Token);
            if (!result.Found || result.Value != expected)
                throw new InvalidOperationException($"Expected {expected}.");
            Console.WriteLine(result.Value);
            return;
        }
        catch (SquirixTransportException e) when (e.StatusCode is CacheTransportStatusCode.Unavailable
            or CacheTransportStatusCode.DeadlineExceeded)
        {
            await Task.Delay(TimeSpan.FromMilliseconds(200), deadline.Token);
        }
    }
}
```

On fresh volumes, the first read is a miss and the program prints `native-pre-join` before waiting to continue.
For RESP, set `REDISCLI_AUTH` to the current JWT as described in [Connect a client](../resp.md#connect-a-client).
Run these commands from the same network. The RESP key is separate from the Native key, and its hash tag places both keys in slot 0.

```sh
RESP_SEED=a.example.test
RESP_PORT=7300
resp() {
  redis-cli -c --tls --cacert ./server-ca.pem -h "$RESP_SEED" -p "$RESP_PORT" "$@"
}
resp CLUSTER KEYSLOT process4193
resp CLUSTER KEYSLOT 'probe:{process4193}'
resp CLUSTER SLOTS
resp GET 'probe:{process4193}'
resp SET 'probe:{process4193}' resp-pre-join
resp GET 'probe:{process4193}'
```

Both `KEYSLOT` calls return `0`. The first `GET` returns nil, the `SET` returns `OK`, and the second `GET` returns `resp-pre-join`.
Record the range covering slot 0 and its primary address from `CLUSTER SLOTS`.

## Join a running cluster

Prepare node `d` with the cluster UUID, the same replica count and feature switches, and `DataDirectory` pointing at its own fresh volume.
Set `NodeId` to `d`, `Uri` to its native address, and replace `GenesisManifestPath` with this `Join` object inside `Squirix.Cluster`.

```json
{
  "Join": {
    "Seeds": [
      { "NodeId": "a", "Uri": "https://a.example.test:7200/" },
      { "NodeId": "b", "Uri": "https://b.example.test:7200/" }
    ],
    "PeerAddress": "https://d.example.test:7200/",
    "NativeAddress": "https://d.example.test:7100/",
    "RespAddress": "rediss://d.example.test:7300/"
  }
}
```

Use the same startup command. The peer certificate authenticates `d` and the metadata quorum commits its admission. The node holds its initial group
copies without voting until their promotion is committed. Keep the volume after admission. You can remove `Join` for later restarts so `d` uses its
durable identity and resumes its assignment.

## Control slot rebalancing

Set `Squirix.Cluster.RebalanceConcurrency` to bound the number of simultaneous slot transfers initiated by the metadata leader.
The default is `1`. The leader raises concurrency gradually up to the configured limit as transfers progress.
The scheduler adjusts the key count, target bytes, chunk read-ahead, and concurrency separately as load changes.
Queued client work, slow quorum reads, Raft lag, journal pressure, or process load reduce background work. Source and target nodes check local
load before planning or preliminary copying. Each node admits one such background operation at a time. Already committed attempts retain their
original bounds. Raft fences and publishes each interval separately.
Set the option to `0` on the metadata voters and apply the configuration through a rolling restart to pause new intervals.
The worker drains existing attempts serially, completing decided attempts first. Quorum checks and automatic failover continue while paused.
An empty interval still requires a committed source fence and a durable target seal. A key in an interval fenced for transfer can receive
a retryable refusal while keys in other intervals of that slot remain available through their current owner.

For an isolated one-slot diagnostic, set `Squirix.Cluster.RebalanceDiagnosticSlot` to a slot on its initial ownership epoch on every
metadata voter. The planner claims only that slot and stops claiming it after its first ownership change. Remove the setting to resume normal balancing.

When the target leader also has an applied source replica, it can copy a chunk from that replica after checking the exact source fence, seal, and digest.
The target group commits the complete bytes in its own journal and recovers them independently of the source after cleanup.
If the local copy is stale, incomplete, or unreadable, the transfer fetches the chunk from the source leader and verifies it before staging.

A recently written interval of at least 64 KiB can start copying while the source still serves it. The source pins the applied generation in Raft.
The preliminary image stays invisible and holds at most 1 MiB in 96 chunks. The pin expires after 128 subsequent log positions.
At the committed fence the source checks the complete retained suffix, coalesces its effects by key, and captures authoritative values and retry outcomes.
The target can reuse only provisional bytes whose digest matches the final source image. If the generation, suffix, or bytes are unavailable, the
transfer falls back to ordinary frozen capture or transfer. The final image still requires its own durable seal, catalog decision, and activation.

## Verify catch-up, promotion and failover

1. Wait for `/health/ready` on `d`. To observe learner catch-up, inspect [readiness details](../diagnostics.md#readiness-details) on a leader.
   Find the copy for `d` in `replicaGroups[].copies` and check for `state: ready` and `lagEntries: 0`. This measures catch-up.
   A learner starts voting after its promotion commits. Remote requests to `/health/ready/details` require a JWT in the
   `Authorization: Bearer` header, including through published Docker ports.
2. Poll `resp CLUSTER SLOTS` until slot 0 has its own range, with start and end both `0`. Record its current primary by the advertised host and port.
   The Redis node ID is a generated ID. The joiner may be a follower, so select the listed primary for slot 0.
3. Continue the Native program at its first prompt. It checks the original value, writes `native-before-stop` and waits at the next prompt.
   Run the RESP checks below and wait for both clients to confirm their writes before stopping the primary.

   ```sh
   resp GET 'probe:{process4193}'  # resp-pre-join
   resp SET 'probe:{process4193}' resp-before-stop
   resp GET 'probe:{process4193}'  # resp-before-stop
   ```

4. Recheck the slot 0 primary and stop only that host. Keep the other three running. Set `RESP_SEED` to a surviving host and wait for
   `resp CLUSTER SLOTS` to list a different primary for slot 0.
5. Continue the same Native client at its second prompt. It reads `native-before-stop`, then writes and reads `native-after-failover`.
   Run the corresponding RESP checks. After both protocols confirm their new writes, restart the stopped host with its original volume.

   ```sh
   resp GET 'probe:{process4193}'  # resp-before-stop
   resp SET 'probe:{process4193}' resp-after-failover
   resp GET 'probe:{process4193}'  # resp-after-failover
   ```

Retry transient read failures within a deadline. Check the value returned by the first successful read.
For writes, retry only explicit routing refusals. Follow the [RESP redirect rules](../resp.md#redis-cluster-clients).
Treat a lost write response as an unknown outcome.

A data group requires its own voting majority to elect a leader, acknowledge a write or serve a quorum read. Without that majority, the group
refuses operations rather than returning a cached value. When the majority recovers, a new leader applies the committed history before serving.
Admissions, placement changes and ownership publication require a metadata majority. A committed fence stays in effect during a metadata outage.
Once quorum returns, the elected leaders resume from the persisted transfer bounds and decision. The RESP listener can return `TRYAGAIN` during this interval.

If the journal runs out of capacity, check the [persistence readiness details](../diagnostics.md#readiness-details) and restore write capacity on the
existing volumes. Leave the committed transfer records in place. Check the active group's leader and voter readiness, then confirm previously
acknowledged values through a separate client. A request that lost its response can still have an unknown write outcome.

## Update only an observed entry version

Read the entry with `GetEntryAsync` and pass its `VersionToken` to `TryUpdateAsync` for the same cache and key. The owning quorum compares the version
and applies the update as one operation. A successful update keeps the existing expiration and issues a new version. A removed, expired or changed
entry causes the conditional update to return `false`. A handoff, election or restart preserves the version unless the entry changed.

Treat version tokens as opaque. During the transfer fence a conditional update can receive a retryable routing refusal. If the client reports
`CommitOutcomeUnknownException`, read the entry again before deciding how to proceed.

## Replace a metadata voter

After the catalog admits `d`, configure the same `MetadataReplacement` request inside `Squirix.Cluster` on the eligible metadata coordinators.
Keep the existing metadata majority available while restarting the configured nodes.

```json
{
  "MetadataReplacement": {
    "OperationId": "1ae64495-731c-46d1-8370-605cf7e8e33f",
    "CandidateNodeId": "d",
    "ReplacedNodeId": "c"
  }
}
```

Choose an operation ID once and retain it across retries. The metadata leader commits the assignment before copying to `d`.
The voting change follows the verified copy through joint and final consensus. Once the assignment is committed, following leaders resume it from
the catalog without a copy of the startup option. Keep the candidate's volume so the new metadata quorum can also recover without a seed.

## Run the RF3 example in Compose

Start the development example from the root of a [Squirix source checkout](https://github.com/squirix/squirix) that contains the dynamic Compose overlay.
The Compose files use public development credentials.
Use a clean environment with the names `squirix-node-a` through `squirix-node-d` available. Compose reuses existing volumes for the same project.
Keep any previous deployment and its volumes separate from this fresh-start check.
For the one-slot rehearsal, add `"RebalanceDiagnosticSlot": 0` under `Squirix.Cluster` in each `docker/node-{a,b,c}/dynamic-appsettings.json` before starting.

```sh
docker compose -p squirix-dynamic -f docker/docker-compose.yml -f docker/docker-compose.dynamic.yml up --build -d
```

The overlay uses separate persistent volumes, a shared genesis file and the development certificates from the base Compose configuration.
The advertised addresses resolve inside the Compose network. Run cluster-aware clients on that network and configure them to trust the development HTTPS certificate.

Wait for `/health/ready` on management ports 5201, 5202 and 5203. Run the client checks before starting the fourth node.
Replace the sample hostnames with `squirix-node-a`, `squirix-node-b` and `squirix-node-c`. Use port 5000 for native HTTPS and 6379 for TLS RESP.
The [Docker client example](../examples/docker-client/README.md) shows how to trust the server certificate and generate the development JWT.
Use the dynamic routing option from the client snippet above. Start the fourth node with the expansion profile.

```sh
docker compose -p squirix-dynamic -f docker/docker-compose.yml -f docker/docker-compose.dynamic.yml --profile expansion up --build -d node-d
```

The Compose example uses uppercase node IDs. Query `https://localhost:5204/health/ready` for `D` and use ports 5201, 5202 and 5203 for the initial nodes.
Match the advertised address for slot 0 to its Compose service. For example, use `node-d` for `squirix-node-d:6379`.
Set `service` to the service you observed and leave it stopped through the read and overwrite checks.

```sh
service=node-d
docker compose -p squirix-dynamic -f docker/docker-compose.yml -f docker/docker-compose.dynamic.yml --profile expansion stop "$service"
```

After confirming the new writes, reuse the existing container and volume.

```sh
docker compose -p squirix-dynamic -f docker/docker-compose.yml -f docker/docker-compose.dynamic.yml --profile expansion start "$service"
```
