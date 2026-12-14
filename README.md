# MStack

Engineering skills for Codex and Claude Code: apply engineering standards, clarify plans, explain visually, delegate work, record decisions, and communicate clearly.

## Setup

### Codex

```text
codex plugin marketplace add muneebshahid/mstack
codex plugin add mstack@mstack
```

Start a new task, then run `$setup-mstack`.

### Claude Code

```text
/plugin marketplace add muneebshahid/mstack
/plugin install mstack@mstack
```

Start a new session, then run `/mstack:setup-mstack`.

Setup offers `codex-preset` and `claude-preset` with optional role overrides, saved per harness under `~/.config/mstack/profiles/`; run it in each harness you use. Defaults live in [`config/presets/`](config/presets/).

The scripts require Python 3.12+. External delegation requires the model's CLI installed and logged in. GitHub workflows require `gh`.

## Skills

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
