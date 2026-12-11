# Single-Owner WAL Pipeline

<!-- description: Trace a write from the producer queue to the single thread that owns journal rotation and flush order. -->

## Status

Accepted — implemented in `JournalCoordinator` (pipelined binary journal).

## Context

Several application threads can submit journal work concurrently. A single journal I/O thread owns the file handle,
current offset, and flush order. Producers prepare records and enqueue them. This boundary keeps concurrent writers
from changing the active segment beneath one another.

## Architecture

The data path crosses from producers to a bounded queue and then to the journal owner:

```text
Mutator threads
      ↓  serialize frame + enqueue
BoundedJournalRing (MPSC, bounded backpressure)
      ↓
Dedicated journal I/O thread (event loop)
      ↓  batched RandomAccess.Write
Segment file(s)
      ↓  group commit / fsync
Complete durability waiters
```

During rotation, the owner first creates the next segment with a durable header. The manifest publisher records the
switch separately. The new segment becomes active only after manifest publication succeeds. An interrupted roll may
leave a segment behind; recovery repairs an allowed torn tail and refuses nonempty frames beyond the manifest boundary.

<!-- markdownlint-disable-next-line MD033 -->
<a id="invariants-must-hold-for-all-journal-changes"></a>

## Journal Invariants

1. **Disk ownership** — Only the `squirix-journal-io` thread calls `IJournalSegmentWriter.Write`,
   `Fsync`, `Truncate`, and `OpenSegment` for the active journal segment.

2. **Offset ownership** — Only the journal thread reads or updates `_activeSegmentWrittenBytes` and
   decides when to roll segments.

3. **Rotation ownership** — Segment roll (fsync, open next segment, write header) runs entirely on the
   journal thread.

4. **Fsync ownership** — Durability flushes (`Fsync` / group commit) run only on the journal thread.

5. **Producer hot path** — Mutator threads must not acquire locks on the segment file or call
   `WriteAsync` on a shared `FileStream`. Producers may: allocate sequence (lock-free), serialize,
   enqueue to `BoundedJournalRing`, and await completion.

6. **Completion ownership and abandonment** — Every admitted append is tracked in
   `PendingAppendRegistry` before it enters the ring. Exactly one side owns release: whoever removes
   the entry first (journal-thread completion via `Untrack`, or a failure drain via `TakeAll`). On
   pipeline failure the drain faults all tracked waiters, decrements their slots, and quarantines
   their buffers until the journal thread joins; buffers never return to the pool while the thread
   may be alive. After any drain the journal thread must not stage or write reclaimed items
   (staging/write gates fail them idempotently instead).

   Accepted ambiguity: a drain landing mid-write can leave an already-faulted frame on the segment
   (the batch path truncates it on re-check; a single frame written by the direct path cannot be
   recalled). A failed durable append is therefore outcome-unknown — it may replay on recovery —
   and the node requires restart after a pipeline failure before serving reads.

## Allowed Cross-Thread Mechanisms

| Mechanism                      | Purpose                                                          |
|--------------------------------|------------------------------------------------------------------|
| `BoundedJournalRing`           | MPSC queue with bounded `SemaphoreSlim` backpressure             |
| `Interlocked` / `Volatile`     | Metrics, sequence allocation, queued-append counters             |
| `JournalDurabilityGroupCommit` | Batches durability waiters; deadline evaluated on journal thread |
| `JournalStartupGate`           | Blocks appends until recovery completes                          |
| `_mutationGate`                | Snapshot barrier (not per-append)                                |
| Manifest roll queue            | Async handoff of roll metadata to manifest publisher thread      |

<!-- markdownlint-disable-next-line MD033 -->
<a id="out-of-scope-for-the-journal-thread"></a>

## Journal Thread Boundaries

- Cache eviction, entry encoding policy, and snapshot payload construction
- Recovery replay (`JournalReadPath`, `BinaryJournalSegmentReader`)

## Consequences

The same journal owner schedules flushes, maintains offsets, and completes queued writes. A producer does not gain
durability simply by enqueueing a record. It needs completion from the flush that covers it.

A failure drain can overlap an in-flight file write. A faulted append may have left bytes that replay can see, so the
node treats its outcome as uncertain and requires restart before serving reads again. Preserve this rule if changing
queue ownership or buffer lifetimes.

## References

See the [journal byte format](journal-binary-format.md), [group commit timing](journal-group-commit.md), and [persistence overview](persistence.md).
