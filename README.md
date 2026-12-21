# MStack

Engineering skills for Codex and Claude Code: apply engineering standards, clarify plans, explain visually, delegate work, record decisions, and communicate clearly.

## Setup

### Codex

```text
codex plugin marketplace add muneebshahid/mstack
codex plugin add mstack@mstack
```

To configure delegation, run `$setup-mstack` in a new task.

### Claude Code

```text
/plugin marketplace add muneebshahid/mstack
/plugin install mstack@mstack
```

To configure delegation, run `/mstack:setup-mstack` in a new session.

Each harness saves its own choice of [preset](config/presets/) and optional overrides under `~/.config/mstack/profiles/`. Either harness can use either preset.

The scripts require Python 3.12+. External delegation requires the model's CLI installed and logged in.

## Skills

To use the engineering guidance across a project, add a line like this to `AGENTS.md` or `CLAUDE.md`.

> Use MStack’s `apply-principles` skill for design, implementation and review.

| Skill | What it does |
| --- | --- |
| [show-me](skills/show-me/SKILL.md) | Explain the current topic visually with concise diagrams, code-shape sketches, and focused HTML files. |
| [grill-me](skills/grill-me/SKILL.md) | Clarify what to build and deepen understanding through questions, explanations, and useful diagrams. |
| [apply-principles](skills/apply-principles/SKILL.md) | Select relevant engineering standards, including simplicity, strong types, and ownership. |
| [logbook](skills/logbook/SKILL.md) | Record decisions, incidents, and investigations that future agents would need. |
| [delegate](skills/delegate/SKILL.md) | Run scoped tasks natively or through an external harness, with explicit permissions and resumable follow-ups. |
| [setup-mstack](skills/setup-mstack/SKILL.md) | Select a preset, customize role models, and check availability. |
| [unslop](skills/unslop/SKILL.md) | Remove generic AI wording while preserving meaning. |
| [bro](skills/bro/SKILL.md) | Restate the preceding answer in shorter, plain language. |
| [socratic-tutor](skills/socratic-tutor/SKILL.md) | Teach a topic to mastery by asking questions, tracking a 0-5 skill map, with spaced review and a final assessment. |
| [sharpen](skills/sharpen/SKILL.md) | Deepen a task without enlarging it, then rewrite its prompt. |

MIT licensed. Upstream credits and licenses are listed in [THIRD_PARTY.md](THIRD_PARTY.md).
