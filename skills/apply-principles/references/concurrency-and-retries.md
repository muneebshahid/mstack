# Concurrency and Retries

## Separate independent writes

First determine whether concurrent actors publish independent results or must change the same state. Independent agents can write separate result files that the parent collects. Separate their write targets instead of locking an unnecessary shared file.

When state must be shared, enforce coordination through exclusive ownership, a single writer, locks, or atomic updates suited to its invariant. Instructions to take turns do not prevent races. Check what happens when another actor writes at the same time.

## Don't act on an unguarded read

A value read in one statement must not decide a later write unless something stops it changing in between. Assume a second actor every time: a retried job next to the attempt it replaced, a second process, or a command started twice. Use, in this order:
1. One statement that carries its own condition, such as an update whose `where` names the state you expect, an insert with `on conflict`, or a compare-and-set on a version. Read what it returned to learn whether it applied.
2. A constraint that makes the bad state impossible. Every "insert if it isn't there" has a unique key behind it.
3. A lock taken in the same transaction and held until the write commits. A plain read or `exists` is not a lock.

Compute counters and sequence numbers in the write itself, with a unique key behind them. Keep a transaction that holds a lock short and never wait on the network inside it. Say in a comment which of the three makes the code safe.

## Check what survives a crash

Trace the operation even with a single writer. Stop after each commit or external effect, including when it succeeded but the caller never heard back. What is durable, who finds unfinished work, and what happens if the same request runs again?

Use one transaction for writes that must agree, including any record of completion. In SQL, check that every step uses the same transaction and connection. When ownership can expire, guard the write with the current attempt or version through commit. Check that conditional writes applied before reporting success.

If work must continue across transactions, say how the next step is durably recorded and who picks it up. A worker that saves a report and then queues delivery can strand the report between those calls even if sending twice is safe. Enqueue in the same transaction when possible, or commit a pending delivery that another worker scans.

## Make retries safe

Check idempotency for the whole operation. Setting a status twice can be harmless while incrementing a counter twice changes the result. Identify the logical request across attempts and say which effects may repeat.

An external effect can survive a local rollback. Use a stable idempotency key the provider enforces or reconcile with the provider before retrying an uncertain outcome. If neither is possible, surface the uncertainty for resolution before repeating an irreversible effect.

Test the interruption that could lose or duplicate work. Retry and verify both the final effect and any pending work. Where attempts can overlap, also let the old attempt resume after its replacement takes over.
