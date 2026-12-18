# Logbook: Trim Show Me's diff examples, give Sharpen a prompt shape, refresh presets

## Context

Vendor guidance for current models ([Rethinking Claude Code best practices](https://claude.dev/blog/rethinking-claude-code-best-practices/), [Unhobbling agent harnesses](https://claude.dev/blog/unhobbling-agent-harnesses/)) says to cut instructions a model follows unprompted and to state goals as an outcome plus a check. A review of the skills against it found three small gaps. This continues [Trim instructions capable models follow anyway](2026-11-01-trim-instructions-capable-models-follow.md).

## Decision

- **Show Me:** four diff examples showed the same idea in four shapes. One example and a sentence naming the shapes remain.
- **Sharpen:** the rewritten prompt now states the outcome, what is out of scope, and the check that shows the work is done. Its fourth question already asked for the check; nothing told the rewrite to carry it.
- **Presets:** `codex-preset` names `claude-fable-5-2`, the current Fable. `claude-preset` runs `gpt-6-astra` at `medium` instead of `xhigh`. Owner's call, as a trial: a third-party prompting guide reports medium as the best score per cost for that model. A profile override restores `xhigh`.

## Rejected

- **Cutting the generic Apply Principles references** (modeling and types, boundary discipline): they overlap what current models do unprompted, but no before-and-after comparison exists to show the cut is safe.
- **Trimming Unslop:** still the owner's call to leave it unchanged.

## Verification and gaps

- `python3 scripts/validate.py` passed.
- The medium-effort claim is unverified here; no run has compared `medium` with `xhigh` on delegated tasks.
