# Internode mTLS

<!-- description: Set up mutual TLS between cluster nodes, then configure and rotate their certificates. -->

A cache client and a cluster peer cross different trust boundaries. Give peers a dedicated mutual TLS listener
so nodes can authenticate each other before forwarding requests or exchanging replica traffic.

Applications connect to the cache listener using the external TLS and JWT/OIDC settings. Peers authenticate on the
internal listener using certificates signed by the cluster trust root.

```text
External client  --HTTPS + JWT/OIDC-->  Squirix node (primary listener)
Squirix node     <--mTLS (cluster CA)-->  Squirix node (internal listener)
```

Squirix **consumes** node certificates and a cluster CA that you provision externally. It does **not** issue production
certificates and must not be treated as a cluster certificate authority.

Environment variable reference: [configuration.md](../configuration.md#environment-variables).

<!-- markdownlint-disable-next-line MD033 -->
<a id="why-external-auth-and-internode-auth-are-separate"></a>

## Authentication Boundaries

The cache connection establishes the application's identity. Peer connections establish the node's identity. A forwarded
operation crosses the peer boundary under certificate authentication; the application JWT is not used as a node credential.

| Surface | Listener | Client identity | Typical caller |
| --- | --- | --- | --- |
| External cache API | Primary `Cluster.Uri` port | JWT bearer (when auth is enabled) | Application SDK, operators |
| Internode forwarding | `SQUIRIX_CLUSTER_MTLS_INTERNAL_PORT` | mTLS client certificate (`CN` = peer `NodeId`, cluster CA) | Other Squirix nodes |

<!-- markdownlint-disable-next-line MD033 -->
<a id="when-internode-mtls-is-required"></a>

## mTLS Requirements

The host requires peer mTLS when the configured topology contains another node ID. A standalone node with no remote
peers does not need a peer certificate. Plan a dedicated peer address and port before adding remote peers to a new
topology.

## Production Model

1. Provide a trusted self-signed cluster CA certificate in PEM form. Keep its private key with your issuer.
2. Issue one certificate per node. Use the exact node ID as the subject CN and ensure it can authenticate for both client and server roles.
3. Mount only that node's certificate and private key on the host. Configure every peer with the same root CA and choose a separate peer listener port.
4. Validate settings before traffic starts. Check both directions of a peer connection.

Client trust of the external server certificate is independent of peer trust. See [JWT signing keys](jwt-signing-keys.md)
for the application's credentials.

<!-- markdownlint-disable-next-line MD033 -->
<a id="what-squirix-does-not-support"></a>

### Support Limits

The node derives peer trust from the configured cluster root and node identity. There is no product setting for
arbitrary self-signed peers, a global certificate bypass, or Squirix acting as a certificate authority. Use your own
issuer.

## Configuration

Set the peer listener and certificate variables on each node.

| Variable | Purpose |
| --- | --- |
| `SQUIRIX_CLUSTER_MTLS_CA_PATH` | PEM cluster CA / trust root (required with remote peers) |
| `SQUIRIX_CLUSTER_MTLS_CERT_PFX_PATH` | Node PKCS#12/PFX (mutually exclusive with PEM pair) |
| `SQUIRIX_CLUSTER_MTLS_CERT_PFX_PASSWORD` | Optional PFX password |
| `SQUIRIX_CLUSTER_MTLS_CERT_PATH` | PEM node certificate (requires key path) |
| `SQUIRIX_CLUSTER_MTLS_KEY_PATH` | PEM node private key |
| `SQUIRIX_CLUSTER_MTLS_INTERNAL_PORT` | Dedicated binary peer listener with mTLS |

Provide either a PFX or a PEM certificate and key pair. A missing file, conflicting inputs, or incompatible trust
material can prevent startup. An external HTTPS certificate does not replace the peer certificate.

<!-- markdownlint-disable-next-line MD033 -->
<a id="internode-jwt-not-used"></a>

## Internode JWT Support

The internal transport authenticates with mutual TLS. The peer presents its certificate and the receiving node
checks its identity. JWT issuance and renewal apply to external connections. See [Connection
authentication](connection-authentication.md).

<!-- markdownlint-disable-next-line MD033 -->
<a id="certificate-rotation-high-level"></a>

## Certificate Rotation

For renewal under the same CA, issue a matching certificate with the same node ID. Replace one node's certificate and
restart it at a time, staying within the remaining quorum and readiness constraints. Confirm peer connectivity and
replica health before changing the next node. Changing the trust root is a separate coordinated operation.

## Compromised Node Certificate

A leaked node certificate and key can remain accepted until expiry or a change to the cluster trust root. Squirix builds
peer certificate chains offline without CRL or OCSP checks. Treat containment of the node and replacement of affected
trust material as an incident. Verify all peer connections after the new trust configuration is active.

<!-- markdownlint-disable-next-line MD033 -->
<a id="local-and-development-clusters"></a>

## Development Clusters

Use a local test CA and certificates that are never shared with production. The commands illustrate the identity and port relationships for two peers.

<!-- markdownlint-disable-next-line MD033 -->
<a id="generate-a-local-test-ca-and-node-certificates-openssl"></a>

### Generate Test Certificates

These steps create one development root and certificates for `node-a` and `node-b`. Keep the certificate CN and the
configured node ID identical.

```bash
# Dev-only — do not use in production
dir=$(mktemp -d)
cd "$dir"

# Cluster CA
openssl genrsa -out cluster-ca.key 4096
openssl req -x509 -new -nodes -key cluster-ca.key -sha256 -days 30 \
  -out cluster-ca.crt -subj "/CN=Squirix Dev Cluster CA"

# Node A
openssl genrsa -out node-a.key 2048
openssl req -new -key node-a.key -out node-a.csr -subj "/CN=node-a"
openssl x509 -req -in node-a.csr -CA cluster-ca.crt -CAkey cluster-ca.key -CAcreateserial \
  -out node-a.crt -days 30 -sha256
openssl pkcs12 -export -out node-a.pfx -inkey node-a.key -in node-a.crt \
  -certfile cluster-ca.crt -passout pass:dev-mtls

# Node B (repeat with node-b names)
openssl genrsa -out node-b.key 2048
openssl req -new -key node-b.key -out node-b.csr -subj "/CN=node-b"
openssl x509 -req -in node-b.csr -CA cluster-ca.crt -CAkey cluster-ca.key -CAcreateserial \
  -out node-b.crt -days 30 -sha256
openssl pkcs12 -export -out node-b.pfx -inkey node-b.key -in node-b.crt \
  -certfile cluster-ca.crt -passout pass:dev-mtls
```

<!-- markdownlint-disable-next-line MD033 -->
<a id="configure-two-local-nodes"></a>

### Configure Local Nodes

The shell profiles below use the same peer port in separate network namespaces or on separate hosts. For two processes
sharing one host address, allocate different peer ports and update each advertised peer URI to match. Use distinct primary
ports and verify that the advertised addresses reach the intended listeners.

```bash
export SQUIRIX_CLUSTER_MTLS_CA_PATH="$dir/cluster-ca.crt"
export SQUIRIX_CLUSTER_MTLS_CERT_PFX_PATH="$dir/node-a.pfx"
export SQUIRIX_CLUSTER_MTLS_CERT_PFX_PASSWORD="dev-mtls"
export SQUIRIX_CLUSTER_MTLS_INTERNAL_PORT="5101"
```

```bash
export SQUIRIX_CLUSTER_MTLS_CA_PATH="$dir/cluster-ca.crt"
export SQUIRIX_CLUSTER_MTLS_CERT_PFX_PATH="$dir/node-b.pfx"
export SQUIRIX_CLUSTER_MTLS_CERT_PFX_PASSWORD="dev-mtls"
export SQUIRIX_CLUSTER_MTLS_INTERNAL_PORT="5101"
```

Check both nodes' readiness and verify that a request can reach an owner through a peer.

<!-- markdownlint-disable-next-line MD033 -->
<a id="in-process-and-automated-tests"></a>

### In-Process Testing

The server test kit generates ephemeral certificates for its tests. Use the manual or platform-issued configuration above for a real deployment.

## Related Documentation

See [cluster routing](../clustering.md), [environment variables](../configuration.md#environment-variables), and
[container deployment](../containerization.md#multi-node-internode-mtls).
