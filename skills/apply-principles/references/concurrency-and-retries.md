# Concurrency and Retries

## What can race?

Separate independent writes where practical. If a write depends on a read, what keeps the decision valid through commit? Two writers can both see that a resource is absent. A unique constraint or exclusive file creation lets one win.

For shared state, consider a single writer, a conditional update or a lock held through commit. If ownership can expire, guard the commit with the current attempt or version. Check that conditional writes applied before committing dependent changes.

## What survives a crash?

Even with one writer, imagine stopping after each commit or external effect. What can others see or act on at that point? Who finds unfinished work?

Commit changes that must agree in one transaction, including any completion record. Check that helpers use that transaction.

Saving a report before queuing delivery can strand it. Queuing first can trigger delivery before the report is ready. Record pending delivery alongside the report in the same transaction, or let a worker discover undelivered reports.

## What can repeat?

Aim for retries of the same request to converge on the intended result. Repeating a status update may be harmless while repeating an increment counts twice.

An external action can outlive a timeout or rollback. Prefer a stable idempotency key enforced by the recipient. Otherwise reconcile before retrying. An empty lookup can miss a request still in flight. Surface unresolved outcomes before repeating an irreversible action.

Where loss or duplication matters, resume from the interrupted state and check the final effect and any pending work.
