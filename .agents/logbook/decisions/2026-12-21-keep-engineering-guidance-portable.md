# Logbook: Keep engineering guidance portable across projects

## Context

[PR #16](https://github.com/muneebshahid/mstack/pull/16) extended crash recovery guidance to scripts and single writers. Older instructions prescribed an order for database techniques and a comment for each protected write. Simplicity gave its comment rules in two overlapping lists with examples from one project, and told agents to change coverage policy.

## Decision

[Concurrency and Retries](../../../skills/apply-principles/references/concurrency-and-retries.md) asks what can race, what survives a crash and what can repeat. Keep the example of both possible orders for saving a report and scheduling delivery. In a worker review exercise, swapping the calls still allowed a consumer to act before the worker recorded completion.

Leave coverage policy and commit history to the project. Keep the comment rules in [Simplicity](../../../skills/apply-principles/references/simplicity.md) as one list without project examples. Keep model names, preset identifiers and permission boundaries precise. Put the browser restriction where the caller grants access. If a profile is missing, pause the launch and offer setup while independent work continues.

Preserve [Unslop's examples](2026-11-01-trim-instructions-capable-models-follow.md) and the [upstream tutor](2026-12-14-add-socratic-tutor.md).

## Rejected

A mandatory report for every write adds work even on an atomic replacement with no follow-up. A general disclaimer would leave the specific commands to change coverage rules or rewrite history in place.

Leaving comment style to each project was tried in the first draft. The comment rules were added after comments drifted into reviewer notes, and the [trimming decision](2026-11-01-trim-instructions-capable-models-follow.md) keeps rules that came from a real failure. A project whose instructions only point to this skill would have no written comment style left.

## Verification and gaps

Repository checks, skill validation and temporary installations in both harnesses passed. Four sample tasks exposed ambiguous wording, including a diagram that suggested API choices before the user had offered a design. That sample cannot establish an overall performance change. No trial has compared comments written with and without the restored rules.
