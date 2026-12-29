# Dynamic cluster setup

Squirix 0.3 uses a dynamic catalog for every cluster deployment. Use compatible 0.3 builds of the SDK and server.
Set `GenesisManifestPath` for a bootstrap node or `Join` for a new member. Returning nodes can restore their durable identity from disk.
Remove legacy `Peers`, `VirtualNodes` and `ConfigurationGeneration` settings before starting a 0.3 server.

Use the same Squirix server build on all nodes. Give each node a fresh persistent volume and a unique node ID.
Squirix refuses to initialize or join from a volume that holds a static cluster or standalone cache. Keep those volumes with their original deployment.
The new cache starts empty. See the [0.3.0 breaking changes](../release-notes/v0.3.0.md) before moving clients from a 0.2 deployment.

For the embedded API and remote .NET client, see [Dynamic cluster management](../cluster-management.md).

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
      "GenesisManifestPath": "genesis.json",
      "DataDirectory": "data/a"
    }
  }
}
```

Start all three hosts with `squirix-server run --tls --settings appsettings.json`. Poll `/health/ready` on the management listener printed at startup.
The catalog publishes the slot map after the data groups prove that they can serve it.

## Connect before joining the fourth node

Run the Native example from a client that can reach the advertised servers and trusts their certificates. Set
`SQUIRIX_CLIENT_TOKEN` to a current JWT. In an application, return a current token from the provider on each connection.

```csharp
using System;
using System.Threading.Tasks;
using Squirix.Client;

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
await cache.SetAsync("native:{example}", "ready");
var result = await cache.GetValueAsync("native:{example}");
Console.WriteLine(result.Value);
```

The Native client prints `ready`. For RESP, configure `REDISCLI_AUTH` with a current JWT as shown in
[Connect a client](../resp.md#connect-a-client). Run the following commands from the same network.

```sh
RESP_SEED=a.example.test
RESP_PORT=7300
resp() {
  redis-cli -c --tls --cacert ./server-ca.pem -h "$RESP_SEED" -p "$RESP_PORT" "$@"
}
resp SET 'resp:{example}' ready
resp GET 'resp:{example}'
```

The `SET` returns `OK` and the `GET` returns `ready`.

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

After a node joins, the cluster can move slots to spread ownership. `Squirix.Cluster.RebalanceConcurrency` caps simultaneous transfers.
The default is `1`. The cluster slows background transfer work when it detects pressure from client traffic or replication.

To pause new transfers, set the limit to `0` on the metadata voters and apply it through a rolling restart that preserves quorum.
Transfers already in progress can still finish. Election and quorum checks remain active while new transfers are paused.
Restore a positive limit to resume balancing.

A transfer can briefly refuse requests for the affected keys. Clients can continue accessing unaffected keys through their current owners.
See [Redis cluster client behavior](../resp.md#redis-cluster-clients) for redirects and retryable responses.

## Verify catch-up, promotion and failover

After adding a node, wait for its `/health/ready` endpoint. To check catch-up for a specific data group, read that group's
[readiness details](../diagnostics.md#readiness-details) on its leader. Find the joining copy and check for `state: ready` and `lagEntries: 0`.
Remote requests to `/health/ready/details` require a JWT in the `Authorization: Bearer` header.

You can check failover in a development cluster using the RESP connection above:

1. Run `resp CLUSTER KEYSLOT 'resp:{example}'`. Use `resp CLUSTER SLOTS` to find the range containing that slot and record its primary address.
2. Confirm that the group can retain quorum when the current primary stops. Run `resp SET 'resp:{example}' before-failover` and wait for `OK`.
3. Stop that primary and point `RESP_SEED` at a surviving node. Wait for `resp CLUSTER SLOTS` to show a different primary for the slot.
4. Run `resp GET 'resp:{example}'`. The first successful read should return `before-failover`. Write another value, read it back, then restart
   the stopped node with its original volume.

Retry transient read failures within a deadline. If a write response is lost, its outcome may be unknown. Follow the
[retry rules](../resp.md#redis-cluster-clients) before repeating the write.

A data group needs its own voting majority to elect a leader, acknowledge writes, or serve quorum reads.
A metadata outage pauses admissions and ownership changes. A transfer already fenced stays fenced until it can resume.
For an unavailable group, see the [operational runbook](../operational-runbook.md).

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

Run these commands from a [Squirix 0.3 source checkout](https://github.com/squirix/squirix) with fresh volumes. The Compose files use
public development credentials. The base file starts the three initial nodes and mounts their shared genesis manifest.
The overlay enables RESP and provides the optional expansion node.

```sh
docker compose -p squirix-dynamic -f docker/docker-compose.yml -f docker/docker-compose.dynamic.yml up --build -d
```

The advertised addresses resolve inside the Compose network. Run cluster-aware clients there and configure them to trust the development HTTPS certificate.

Wait for `/health/ready` on management ports 5201, 5202 and 5203. Run the client checks before starting the fourth node.
Replace the sample hostnames with `squirix-node-a`, `squirix-node-b` and `squirix-node-c`. Use port 5000 for native HTTPS and 6379 for TLS RESP.
The [Docker client example](../examples/docker-client/README.md) shows how to trust the server certificate and generate the development JWT.
Use the dynamic routing option from the client snippet above. Start the fourth node with the expansion profile.

```sh
docker compose -p squirix-dynamic -f docker/docker-compose.yml -f docker/docker-compose.dynamic.yml --profile expansion up --build -d node-d
```

The Compose example uses uppercase node IDs. Query `https://localhost:5204/health/ready` for `D` and use ports 5201, 5202 and 5203 for the initial nodes.
For the failover check, match the advertised primary of the probe key's slot to its Compose service.
For example, if the primary address is `squirix-node-a:6379`, use `node-a`.

```sh
service=node-a
docker compose -p squirix-dynamic -f docker/docker-compose.yml -f docker/docker-compose.dynamic.yml --profile expansion stop "$service"
```

After confirming the new writes, reuse the existing container and volume.

```sh
docker compose -p squirix-dynamic -f docker/docker-compose.yml -f docker/docker-compose.dynamic.yml --profile expansion start "$service"
```
