# Containerization

Choose a source build to test checkout changes or a package build to run a published tool version. Configure
advertised addresses that your clients can reach. Mount a data volume if persistent files must survive container
replacement. Run commands from the product repository root. Multiline commands use Bash syntax.

Contents:

- `docker/Dockerfile`: multi-stage build from repository sources (matches the current checkout)
- `docker/Dockerfile.release`: installs `squirix-server` from the `squirix.server.tool` NuGet package
- `Squirix.Server.Host`: standalone server executable that starts a node and waits
- `docker/docker-compose.yml`: three-node RF=3 HA example (sources image)
- `docker/docker-compose.release.yml`: three-node RF=3 example (release image, local package drop; secrets via `.env`)
- `docker/.env.example`: template for release compose (copy to `.env` for local testing only)
- `docker/node-a/appsettings.json`
- `docker/node-b/appsettings.json`
- `docker/node-c/appsettings.json`

<!-- markdownlint-disable-next-line MD033 -->
<a id="build-from-sources"></a>

## Build from Source

Choose a source image when you need to run the exact checkout, including unreleased changes. Run the Compose build
from the product repository root:

```bash
docker compose -f docker/docker-compose.yml build
```

For a single image outside Compose:

```bash
docker build -f docker/Dockerfile -t squirix-server .
```

<!-- markdownlint-disable-next-line MD033 -->
<a id="build-release--from-nuget-tool"></a>

## Build from NuGet

For a reproducible deployment, build the image with an explicit `SQUIRIX_VERSION`. The image uses the tool package
and runtime rather than your local source build.

```bash
docker build -f docker/Dockerfile.release -t squirix-server:release .
```

To verify a locally packed tool, use the SDK selected by the product's `global.json` and run the matching local-feed
procedure. Keep the installed tool version and the SDK used by the client compatible.

```bash
dotnet clean src/squirix.server.host/Squirix.Server.Host.csproj -c Release
dotnet pack src/squirix.server.host/Squirix.Server.Host.csproj -c Release -p:SquirixPackAllFrameworks=true -o docker/nuget-packages
docker build -f docker/Dockerfile.release -t squirix-server:local \
  --build-arg LOCAL_PACKAGES=true \
  --build-arg SQUIRIX_VERSION="$(dotnet msbuild src/squirix.server.host/Squirix.Server.Host.csproj -getProperty:SquirixPackageVersion)" .
```

The alternate release build below uses the same source package information:

```bash
dotnet clean src/squirix.server.host/Squirix.Server.Host.csproj -c Release
dotnet pack src/squirix.server.host/Squirix.Server.Host.csproj -c Release -o docker/nuget-packages
cp docker/.env.example docker/.env
docker compose -f docker/docker-compose.release.yml build
```

## Run

The following examples are local exercises. They use public development signing material. Use your own trusted TLS,
JWT, and peer certificates before exposing an installation beyond local development.

For Squirix 0.3, both three-node profiles load the same genesis manifest and start a dynamic RF3 cluster. Use fresh volumes.
Keep data volumes from 0.2 with their original deployment. See [dynamic cluster setup](architecture/dynamic-cluster.md) for node admission and failover.

Start the three-node source profile:

```bash
docker compose -f docker/docker-compose.yml up -d
```

For the release Compose profile, prepare its environment and run the command together with that profile:

```bash
cp docker/.env.example docker/.env
docker compose -f docker/docker-compose.release.yml up -d
```

Use one of the standalone commands below to run an individual container. Check which ports are published for the SDK,
HTTP management, and any RESP client. Add a persistent volume only with `--persist` and its matching data directory.

```bash
docker run --rm \
  -p 5000:5000 \
  -e SQUIRIX_JWT_SIGNING_KEY=ZGV2LXNxdWlyaXgtZG9ja2VyLWp3dC1rZXkhISEhISE= \
  -e SQUIRIX_JWT_ISSUER=https://squirix.docker.dev \
  -e SQUIRIX_JWT_AUDIENCE=squirix \
  squirix-server run --urls https://0.0.0.0:5000
```

```bash
docker run --rm \
  -p 5000:5000 \
  -v squirix-data:/data \
  -e SQUIRIX_JWT_SIGNING_KEY=ZGV2LXNxdWlyaXgtZG9ja2VyLWp3dC1rZXkhISEhISE= \
  -e SQUIRIX_JWT_ISSUER=https://squirix.docker.dev \
  -e SQUIRIX_JWT_AUDIENCE=squirix \
  squirix-server run --urls https://0.0.0.0:5000 --persist --data-dir /data
```

Use [the container client walkthrough](examples/docker-client/README.md) to verify a round trip.

## Replica Factors

A standalone container owns its keys without another copy. A Squirix 0.3 cluster requires RF3, RF4 or RF5.
The three-node exercise enables [automatic failover](architecture/dynamic-cluster.md) and requires a reachable majority.
Check management readiness after starting the containers.

## HTTPS in Containers

The sample images contain a self-signed development PFX. For another host or service name, use a certificate whose SAN
covers the name the client uses. Mount the appropriate certificate and configure `SQUIRIX_TLS_CERTIFICATE_PATH` and, when
needed, `SQUIRIX_TLS_CERTIFICATE_PASSWORD`.

Check local management health:

```bash
curl -k https://localhost:5201/health
```

To collect and expose metrics, enable collection separately from [Prometheus export](configuration.md#prometheus-metrics-squirixsettingsjson):

```yaml
command: ["run", "--persist", "--data-dir", "/data", "--metrics"]
```

A remote scrape needs the appropriate JWT. The development curl examples skip certificate verification for diagnostics;
normal clients should trust the intended certificate instead.

```bash
curl -k -H "Authorization: Bearer <jwt>" https://localhost:5201/metrics
```

## Multi-Node Internode mTLS

For each remote peer, configure a dedicated mutual TLS endpoint with the shared cluster CA and a certificate for that
node. The certificate CN must match the peer ID. The Compose examples mount development files; replace them with
environment-specific material before adapting the example.

```yaml
environment:
  SQUIRIX_CLUSTER_MTLS_CA_PATH: /mtls/cluster-ca.crt
  SQUIRIX_CLUSTER_MTLS_CERT_PFX_PATH: /mtls/node.pfx
  SQUIRIX_CLUSTER_MTLS_CERT_PFX_PASSWORD: dev-mtls
  SQUIRIX_CLUSTER_MTLS_INTERNAL_PORT: "5100"
volumes:
  - ./mtls/node-a:/mtls:ro
```

See [Internode mTLS](security/internode-mtls.md) for the trust model and accepted certificate files.

## Security

Keep development fixtures inside the local exercise. A non-loopback cache bind requires external authentication.
Protect binary and RESP traffic with TLS when it leaves the host, and use separately scoped mTLS credentials for
peer traffic. Mount keys as secrets rather than copying them into a production image.

## Generate per-Environment Secrets

Use independent credentials for development, staging, and production. The choices below cover application token signing and node-to-node identity separately.

<!-- markdownlint-disable-next-line MD033 -->
<a id="symmetric-jwt-signing-key"></a>

### JWT Signing Key

Generate a new secret for the environment and configure its issuer and audience consistently. See the [signing-key
procedure](security/jwt-signing-keys.md#generate-a-per-environment-symmetric-key).

### Cluster mTLS Certificates

Issue one certificate per node from the cluster CA. Match the CN to the node ID. Mount the CA and each node's own
certificate and key, and point the peer listener at those paths. Use the [local
walkthrough](security/internode-mtls.md#generate-a-local-test-ca-and-node-certificates-openssl) only to validate the
setup.

## Persistence

Compose mounts separate node volumes at `/data` and starts nodes with `--persist --data-dir /data`. Recreating a
container can keep its data if the volume is reused. Removing the volume removes that copy of the directory.

For a real deployment, preserve one directory per node and back it up while the node is stopped. See
[Persistence](persistence.md) and the [backup procedure](operational-runbook.md#backup) before changing volume or node identity.
