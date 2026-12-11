# Squirix Benchmark Tool

`squirix-bench` sends GET or SET requests to a running Squirix server through the native .NET SDK or RESP2.
It reports completed operations, operations per second, and client-observed p50 and p99 latency in milliseconds.

## Install

Install the .NET global tool from a Squirix release that includes `squirix.benchmark`.
The package includes .NET 10 and .NET 11 targets. Use the `dotnet` CLI and a runtime that matches the installed target.

```bash
dotnet tool install --global squirix.benchmark
squirix-bench --help
```

Start a [local Squirix server](../getting-started.md#1-run-a-development-server) before running a benchmark. The examples below use the default loopback ports.

## Run a benchmark

Run 10,000 reads through the native SDK with 16 concurrent workers. The five-second warmup is excluded from the report.

```bash
squirix-bench tcp://localhost:5001 benchmark get 10000 16 --warmup 5
```

Run a 30-second write measurement through the [RESP listener](../resp.md), with the same warmup and concurrency.

```bash
squirix-bench redis://127.0.0.1:6379 benchmark set --duration 30 --concurrency 16 --warmup 5
```

Each worker sends one request at a time against its own key. The tool seeds those keys before both workloads and uses 256-byte values.
Use a dedicated test cache because the benchmark writes keys even during a GET run. Keys expire after one hour plus the configured warmup and duration.
At the end of a timed phase, workers wait for requests already in flight. The report uses the actual elapsed time.

For TLS, use `https://` for the SDK or `rediss://` for RESP and a host name covered by a certificate the client trusts.
If the server requires JWT authentication, set `SQUIRIX_BENCH_BEARER_TOKEN` in the benchmark process environment.
The SDK sends it as a bearer token and RESP sends it as the `AUTH` password.
See [External JWT signing keys](../security/jwt-signing-keys.md) for server configuration.

## Parameters

| Argument | Meaning |
| --- | --- |
| `<endpoint>` | `tcp://` or `https://` for the native SDK, `redis://` or `rediss://` for RESP. Include a port for RESP. |
| `<cache>` | Cache name for the SDK. RESP uses database `0` and includes this name in the key prefix. |
| `<get\|set>` | Selects a read or write workload. |
| `[operations]` | Fixed number of measured operations, from 1 to 1,000,000. Defaults to 10,000. Omit when using `--duration`. |
| `[concurrency]` or `--concurrency <count>` | Number of workers, from 1 to 256. Defaults to 16. In fixed-count mode the worker count is capped at the number of operations. |
| `--warmup <seconds>` | Warmup in whole seconds, from 0 to 3,600. Defaults to 0. Works in both measurement modes. |
| `--duration <seconds>` | Timed measurement in whole seconds, from 1 to 3,600. Use `--concurrency` to set workers for a timed run. |
| `--format text\|json` | Output format. Defaults to `text`. |
| `--output <path>` | Writes the report to a new file. The containing directory must exist. Existing files are kept intact. |
| `--help` | Shows usage when passed on its own. |

## Export results

Use `--format json` to print one JSON object to standard output.

```bash
squirix-bench redis://127.0.0.1:6379 benchmark get 37 4 --warmup 1 --format json
```

Example from a short loopback run, formatted for readability.

```json
{
  "schemaVersion": 1,
  "protocol": "resp",
  "tls": false,
  "workload": "get",
  "concurrency": 4,
  "warmupSeconds": 1,
  "durationSeconds": null,
  "requestedOperations": 37,
  "elapsedSeconds": 0.0009175,
  "operations": 37,
  "opsPerSecond": 40326.97547683924,
  "p50Ms": 0.0487,
  "p99Ms": 0.0863
}
```

`durationSeconds` is `null` in fixed-count mode, and `requestedOperations` is `null` in timed mode.
Use `--output` with either format to write the report to a file. This leaves standard output empty. Diagnostics go to standard error.

```bash
squirix-bench tcp://localhost:5001 benchmark set --duration 30 --warmup 5 --concurrency 16 --format json --output sdk-write.json
squirix-bench redis://127.0.0.1:6379 benchmark get 10000 16 --output resp-read.txt
```

For published comparisons and their methodology, see [Benchmark Results](../performance.md).
