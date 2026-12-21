# Concurrency and Retries

## What can race?

Separate independent writes where practical. If a write depends on a read, what keeps the decision valid through commit? Two writers can both see that a resource is absent. A unique constraint or exclusive file creation lets one win.

For shared state, consider a single writer, a conditional update or a lock held through commit. If ownership can expire, guard the commit with the current attempt or version. Check that conditional writes applied before committing dependent changes.

## What survives a crash?

Even with one writer, trace what remains after each commit or external effect. Which writes must agree? Commit them together, including any completion record. Check that helpers use the same transaction.

Who finds unfinished work? Saving a report and queuing delivery separately can lose the delivery. Reversing the calls can publish a report that never commits. Record pending delivery in the same transaction as the report, or let a worker discover undelivered reports.

## What can repeat?

Aim for retries of the same request to converge on the intended result. Repeating a status update may be harmless while repeating an increment counts twice.

An external action can outlive a timeout or rollback. Prefer a stable idempotency key enforced by the recipient. Otherwise reconcile before retrying. An empty lookup can miss a request still in flight. Surface unresolved outcomes before repeating an irreversible action.

Where loss or duplication matters, resume from the interrupted state and check the final effect and any pending work.
