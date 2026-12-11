# RESP Cache Endpoint

Use the RESP listener to connect a Redis client for supported single-key cache operations. Check the command
list and listener settings before pointing an application at it.

Squirix exposes a RESP2 and RESP3 endpoint over TCP at `127.0.0.1:6379` by default.
It serves single-key cache operations using the same routing, replication, and storage
as the Squirix client endpoint. The receiving node routes each command to the owner or leader of its key.
In a replicated cluster, write replies follow the Squirix replication commit policy.
If the server cannot establish whether a write took effect, it returns `ERR commit outcome unknown`.
Check the current cache state before deciding whether to repeat the write.

## Configure the Listener

In a static deployment, Squirix presents a standalone RESP endpoint to Redis clients and routes supported commands
internally. For the 0.3 preview, see [Redis Cluster clients](#redis-cluster-clients). In the server file configure
`Squirix:Resp`:

```json
{
  "Squirix": {
    "Resp": {
      "Enabled": true,
      "BindAddress": "127.0.0.1",
      "Port": 6379
    }
  }
}
```

File settings and environment overrides are validated at startup. A discovered settings file may contain only RESP
configuration; an explicit `--settings` file must include the server topology section expected by that path.

| Setting | Environment override | Default |
| --- | --- | --- |
| `Enabled` | `SQUIRIX_RESP_ENABLED` | `true` |
| `BindAddress` | `SQUIRIX_RESP_BIND_ADDRESS` | `127.0.0.1` |
| `Port` | `SQUIRIX_RESP_PORT` | `6379` |

To configure an embedded node, set the options before startup:

```csharp
using System;
using Squirix.Server;

var options = new SquirixServerOptions
{
    NodeId = "node-a",
    Uri = new Uri("tcp://localhost:5001"),
};
await using var server = await SquirixServer.StartAsync(options);
Console.WriteLine(server.RespUri);
```

## Connect a Client

On the default loopback listener, run `redis-cli -h 127.0.0.1 -p 6379 PING` and expect `PONG`.
If you start the host with `--tls`, use the server certificate trust chain and a host name its certificate covers:

```bash
redis-cli --tls --cacert ./server-ca.pem -h localhost -p 6379 -2 PING
redis-cli --tls --cacert ./server-ca.pem -h localhost -p 6379 -3 SET example value EX 60
redis-cli --tls --cacert ./server-ca.pem -h localhost -p 6379 -3 GET example
```

If JWT authentication is enabled, present the JWT as the RESP password. Supply fresh credentials when opening a new
connection. Here is the .NET client example:

```csharp
using StackExchange.Redis;

var options = new ConfigurationOptions
{
    EndPoints = { "localhost:6379" },
    Ssl = true,
    Protocol = RedisProtocol.Resp3,
    User = "default",
    Password = jwt,
};
await using var connection = await ConnectionMultiplexer.ConnectAsync(options);
var cache = connection.GetDatabase(0);
```

See [External JWT signing keys](security/jwt-signing-keys.md) for the host settings.

## Redis Cluster clients

For a [dynamic cluster](architecture/dynamic-cluster.md) in Squirix 0.3 preview, configure a cluster-aware Redis
client with the advertised TLS RESP addresses as seeds. `CLUSTER SLOTS` and `CLUSTER SHARDS` report serving primaries.
`CLUSTER KEYSLOT key` returns a slot from 0 to 16,383 and accepts arbitrary key bytes. A nonempty tag between the
first opening brace and its next closing brace selects the bytes to hash. An empty or unmatched tag selects the whole key.

Update the cached slot owner on `MOVED`. During a split, use `ASK` for one redirected command without changing the
cached slot owner. Send `ASKING` immediately before that command on the same connection. The next command consumes
it, including in a pipeline. A frozen interval or an atomic deletion spanning two owners returns `TRYAGAIN`.
Bound retries of explicit refusals by the request deadline. If the connection closes after sending a write, reconcile
its outcome before retrying.

## Commands and Data

A connection starts with RESP2. Use `HELLO 3` to negotiate RESP3. Pipelined replies preserve request order on one
connection; separate connections can run concurrently.

| Purpose | Commands |
| --- | --- |
| Session | `PING`, `ECHO`, `HELLO 2`, `HELLO 3`, `AUTH`, `SELECT 0` |
| Metadata | `INFO`, `CLIENT ID`, `CLIENT GETNAME`, `CLIENT SETNAME`, `CLIENT SETINFO` |
| Read and remove | `GET key`, `EXISTS key`, `DEL key`, `UNLINK key` |
| Write | `SET key value [EX seconds \| PX milliseconds] [NX \| XX]`, `SETEX`, `PSETEX`, `SETNX` |
| Expiration | `EXPIRE`, `PEXPIRE`, `TTL`, `PTTL`, `PERSIST` |

Database 0 maps to the Squirix cache named `resp`. Values written with RESP are opaque bytes. The typed SDK's default
`byte[]` writer stores JSON and a RESP `GET` on that value returns `WRONGTYPE`. If sharing payloads, agree on the
[value encoding](api.md#value-encoding) and use valid UTF-8 keys under the [key rules](api.md#cache-keys).

A request can have up to eight arguments, 1 MiB per bulk string, and 1 MiB plus 16 KiB overall. The listener admits up to
64 connections and closes one when the next request takes more than two minutes to arrive. Normal cache admission
and mutation limits still apply.

The 0.2 listener supports single-key cache operations. `UNLINK` uses the same single-key removal as `DEL`.
For discovery and redirects in 0.3 preview, see [Redis Cluster clients](#redis-cluster-clients).
Hash commands, additional expiry conditions, scripting, and Pub/Sub are outside the supported command set.

## Docker

Publish a loopback host port and bind the listener inside the container. Add these arguments to the
[standalone container command](containerization.md#run) with JWT and a trusted certificate configured:

```bash
-p 127.0.0.1:6379:6379 \
-e SQUIRIX_RESP_BIND_ADDRESS=0.0.0.0 \
```

If another Redis server already uses port 6379, publish on 6380 and connect the client to that port. The container
listener can still use port 6379.
