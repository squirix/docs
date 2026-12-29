# Cluster management permissions

<!-- description: Configure authenticated binary cluster management for a remote .NET client. -->

## Configure access

Remote management is disabled by default. On each participating server,
enable TLS and JWT authentication on the binary listener and set
`SQUIRIX_CLUSTER_MANAGEMENT=true`. Configure the [trusted issuer and audience](configuration.md).
Configure the client with the server endpoints, TLS and a bearer token
provider. Use the same cluster for all endpoints.

The identity provider assigns roles to a user or service account. A token
needs a subject for auditing and the appropriate role. A cache connection
alone grants no administrative permissions.

| Role | Access |
| --- | --- |
| `squirix.cluster.read` | Read topology, snapshots, operations and events |
| `squirix.cluster.manage` | Read and change cluster state |

The server checks access on each request. A monitoring key does not grant
access to these commands. Keep tokens out of logs and configuration examples.

Code inside the server process uses the host's authority through
`server.Cluster`. Restrict access to that object within the host.

See [dynamic cluster management](cluster-management.md) for examples.
