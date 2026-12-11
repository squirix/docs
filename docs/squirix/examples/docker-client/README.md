# Docker Client Example

<!-- description: Run a client and cache nodes in Docker Compose, then write and read back a value. -->

Run the SDK and servers in one Compose network. The client writes a unique value, reads it back, and exits. Use the
[failover exercise](FAILOVER.md) to test a leader failure separately.

## Start the Nodes

Use Docker with Linux containers and Compose 2.17 or newer. From the product repository root:

```bash
docker compose -f docker/docker-compose.yml up -d --build
```

Container startup does not establish replica readiness. Check the three host management endpoints:

```bash
curl --fail -k https://localhost:5201/health/ready
curl --fail -k https://localhost:5202/health/ready
curl --fail -k https://localhost:5203/health/ready
```

If a check fails, read the node's logs and readiness details. The diagnostic curl commands allow the sample's self-signed
certificate; the SDK uses normal certificate verification inside its container.

## Run the Client

```bash
docker compose -f docker/docker-compose.yml -f docker/docker-compose.client.yml run --rm --build --no-deps client
```

A successful run prints:

```text
Found=True; Value=hello from Docker
```

The client uses Compose service names and the container port, rather than the ports published to the host. Its image
trusts the development certificate from the server build, and the sample gets a short-lived test JWT. Rebuild the
client when rebuilding servers with new development certificates. Use separate trust material for real deployments.

## Stop the Exercise

This stops the Compose project and keeps the data volumes:

```bash
docker compose -f docker/docker-compose.yml down
```
