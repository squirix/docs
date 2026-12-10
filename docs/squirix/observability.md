# Observability

Check HTTP health before routing requests to a node. Use metrics to see whether a problem affects one node or
the deployment. Use traces to separate client wait time from the work the server did to handle a request.

## Health routes

Probe the management listener, whose origin may differ from the binary endpoint. Use liveness to determine whether
the process answers. Use readiness to decide whether to send it cache traffic.

| Route | Purpose |
| --- | --- |
| `GET /health` | Basic HTTP response (`200` with JSON `"OK"`) |
| `GET /health/live` | Liveness probe |
| `GET /health/ready` | Readiness probe |
| `GET /health/ready/details` | JSON diagnostics payload. Loopback is anonymous. Remote requests require a valid JWT. |

Start with `/health/ready/details` when readiness fails. Consult [Diagnostics and Health](diagnostics.md#readiness-details) for fields, interpretation, and when a check is exposed.

## Metrics

Enable collection with `squirix-server run --metrics`. Prometheus export is a separate
[setting](configuration.md#prometheus-metrics-prometheusmetrics). If the endpoint is enabled, scrape `/metrics` on
the management listener. Match the configured transport and credentials for remote scrapes.

Check [metric ownership](diagnostics.md#metrics-ownership) before interpreting the numbers. Server and client instruments describe different stages of a request.

## Tracing

Use the server's `squirix.cache.*` activities to inspect logical cache calls. Journal operations emit separate
spans. A routed call can have server work on both the receiving node and the owner. Keep trace context when
correlating those spans with client timing and logs. See [Logical operation
tracing](diagnostics.md#logical-operation-tracing) for the span boundaries.

## Operational response

1. Read `/health/ready/details` and identify the failing check.
2. Compare the affected node's metrics and logs with its peers over the same time window. A queue rejection calls for a different response than a journal failure.
3. Record settings and logs before restart. Follow the [runbook](operational-runbook.md) for a backup, restore, or upgrade.
