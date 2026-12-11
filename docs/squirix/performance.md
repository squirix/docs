# Benchmark Results

Choose the benchmark that matches the deployment you are evaluating. A single-node cache and a cluster that confirms
writes through a durable quorum do different work before replying. Compare results within the same workload and at
the same offered load.

To measure a running Squirix server through the native SDK or RESP, use the [Squirix Benchmark Tool](testing/squirix-bench.md).

<!-- benchmark-results -->

<!-- markdownlint-disable-next-line MD033 -->
<a id="what-the-workloads-measure"></a>

## Benchmark Workloads

| Scenario | What to compare |
| --- | --- |
| Single-node cache | Read latency under a mixed GET and SET workload with an in-memory cache. |
| Durable quorum | Read and write latency in a three-node deployment with the scenario's documented confirmation rules. |

<!-- markdownlint-disable-next-line MD033 -->
<a id="how-to-read-a-chart"></a>

## Reading the Charts

p99 is the latency at or below which 99% of the measured requests completed. Check the offered load and the run
details before comparing points. A missing point means there is no published result at that load. It gives no
measurement of how the server would behave there.

Use the run report to check the release, host, payload size, transport, and durability mode. These details matter
when you compare versions or reproduce a result on another machine. The release numbers describe the tested workload
and environment. Measure your own workload before choosing latency limits or capacity.

See [benchmark reports and methodology](https://github.com/squirix/benchmarks) for the harness, run configuration,
and raw data.
