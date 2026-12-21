# Concurrency and Retries

## What can race?

Separate independent writes where practical. If a write depends on a read, what keeps that decision valid through commit? For example, two writers can both see that a resource is absent. A unique constraint or exclusive file creation can decide which succeeds.

For shared state, consider a conditional update, a single writer or a lock held through the write. Check whether a conditional write applied. If a previous attempt can resume after losing ownership, include the current owner or version in the write condition.

## What survives a crash?

Even with one writer, trace what happens if execution stops after a commit or external effect. Which changes must become visible together? Check that those writes, including any completion record, use the same transaction where available.

Who finds unfinished work? Saving a report and then queuing delivery leaves a gap. Queuing in the same transaction or scanning for undelivered reports can close it.

## What can repeat?

Aim for retries of the same request to converge on the intended result. Setting a status twice may be harmless while incrementing a counter twice changes the result.

An external action can succeed even if the caller loses the reply or rolls back. A stable idempotency key honored by the recipient or reconciliation with its state can prevent duplicates. Surface uncertainty before repeating an irreversible action.

Where loss or duplication matters, try resuming from the state left by an interruption. Check both the final effect and any pending work.
