---
name: delegate
description: "Launch or resume a scoped agent with assigned models and permissions, natively or through an external harness."
---

# Delegate

## Choose the model

Use the caller's assignment. Otherwise resolve the requested role in the current harness, using `delegate_default` if none is named. Profiles can add roles.

```bash
python3 <setup-mstack-directory>/scripts/models.py resolve --harness <claude-code|codex> --role <role>
```

If [resolution](../setup-mstack/references/runtime-resolution.md) fails, pause that launch and offer [Setup](../setup-mstack/SKILL.md). Continue independent work without guessing a preset or substituting another model.

## Scope the assignment

Give the child the outcome, relevant evidence, working directory, scope of decisions and edits, and a way to verify the result. For an independent assessment, start fresh and give the source material without your conclusions. Pass active assignments and overrides. Use absolute paths to this installation's skills because a child's installed copy may differ.

The caller grants writes and further delegation separately. Both start disabled for each child. The external launcher adds the boundaries to the prompt. Include them yourself for native agents.

- Without writes, “Investigate read-only. Do not edit project files or mutate external systems.” Otherwise name the authorized paths and changes.
- Without delegation, “Work directly. Do not launch other agents, even when a skill offers delegation.” Otherwise allow Delegate within the assigned scope.
- Ask for tool failures and unverified results.

Prompts alone cannot enforce scope. Snapshot repository state before launch. Report changes outside scope without silently keeping or reverting them.

## Launch

Prefer native execution when it supports the assignment, including effort, unless the caller requests an external process. Claude Code's native Agent tool cannot set effort. Report unsupported settings.

From either harness, use [`--provider claude`](references/claude.md) for Claude models and [`--provider codex`](references/codex.md) for GPT models. Pass the task on stdin or with `--prompt-file`.

```bash
python3 <delegate-directory>/scripts/run_delegate.py \
  --provider <claude|codex> --cwd <checkout> \
  --model <model> --effort <effort>
```

Pass `--fast`, `--allow-writes`, `--allow-subagents` and `--browser` only as assigned. On Codex, `--allow-subagents` also enables network access.

For either provider, reserve `--browser` for trusted project pages. It preapproves Playwright tools with access to local files and sites. Leave it off for untrusted content. It requires `npx` and Chrome.

## Follow up

Wait for completion and check the result, model evidence and actual edits. External runs write `summary.json`. Even a successful exit can hide blocked work. Check findings against the evidence, especially when reviewers disagree. Run missing checks when possible and report remaining gaps.

For related work, reuse the conversation ID and reapply the assignment on each native follow-up or `--resume <id>` unless the caller changes it. External flags default to off on each invocation. Stop an active process before redirecting it and inspect partial edits before replacing a writer.

After verification, remove temporary inputs you created and the launcher's temporary directory. Provider conversations remain resumable. To retain evidence, use `--output-dir` with a new path outside the checkout.
