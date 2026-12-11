# Journal Group Commit

<!-- description: See how a single disk flush can cover several writes and when those writes are acknowledged. -->

Several writes can share one disk flush. On a node that uses its local journal for durability, each mutation
waits until that flush covers its record. The node then applies the change and acknowledges it.

## Defaults

Configure these options through `SquirixServerOptions.Journal` or `Squirix:Cluster:Journal` on a persistent node.

| Setting | Default | Valid values and effect |
| --- | --- | --- |
| `Journal.GroupCommitMaxWait` | `00:00:00.002` | Accepts 0 to 100 whole milliseconds. Zero makes waiting writes eligible to flush immediately. |
| `Journal.GroupCommitMaxBatch` | `32` | 1 to 4096. This many waiting writes trigger an early flush. |

The first threshold reached submits the flush. It covers all records waiting at that point, including batches larger
than the threshold. An explicit zero keeps the batching delay at zero and allows simultaneous writes already pending
to share a flush. Omitting the setting uses 2 ms. See [Journal configuration](configuration.md#journal).

## Durability Guarantee

For a mutation that depends on the local journal, the server appends the record, waits for the flush that covers it,
then applies the mutation in memory. A reader sees the new state only after that flush. A flush failure prevents the
normal memory apply.

The client may stop waiting after the append while the server continues. Losing the response does not establish that
the mutation failed. See [Consistency](consistency.md#when-a-write-response-is-lost) for how to handle that outcome.

<!-- markdownlint-disable-next-line MD033 -->
<a id="scope-and-failure-behaviour"></a>

## Scope and Failures

**Replicated writes.** A group log provides the durability point. A committed write does not wait for the local
cache journal again on each apply. Group log maintenance waits for the local journal before recording the applied
boundary and compacting the group log.

**Cancellation after append.** The caller can stop waiting while the flush and memory apply continue. The caller's cancellation does not reverse a mutation already appended.

**Stop or flush failure.** Graceful shutdown drains pending records. If the final flush fails or is interrupted, an
operation awaiting completion can have an unknown outcome. Use the [lost-response
guidance](consistency.md#when-a-write-response-is-lost) before sending another mutation.

<!-- markdownlint-disable-next-line MD033 -->
<a id="tuning-guide-operator--integrator"></a>

## Tuning Guide

Start with the default 2 ms and 32 records. Measure p99 commit latency at the same offered load and key distribution
for each setting. A single isolated write can wait the whole window; different keys can share a flush more readily
than writes queued behind one hot key.

1. Keep the batch threshold at 32 and sweep the wait from zero upward. Compare p99 and throughput.
2. Pick a wait that fits your latency budget. Vary the batch threshold at that wait while holding the workload fixed.
3. Check the low-load case separately. You may be waiting for a timer rather than filling a batch.

Windows with a high-resolution timer can flush partial batches at millisecond granularity; older Windows can round
waits up to its system timer tick. Linux and macOS use monotonic millisecond waits. Squirix does not change the
process-wide timer resolution. A full batch can flush before the timer fires.

<!-- markdownlint-disable-next-line MD033 -->
<a id="development-benchmarks-vs-production-tuning"></a>

### Benchmarks and Tuning

A small nonzero wait in a benchmark can exercise the code path without representing a production target. Set
production limits from the latency and throughput you observe on your storage and workload. See the [journal event
loop](journal-single-owner-wal.md#architecture) for how it schedules a flush.
