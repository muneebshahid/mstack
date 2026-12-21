---
name: setup-mstack
description: Inspect or change MStack's model assignments, effort and Fast settings for the current harness.
---

# Setup MStack

## Inspect

Use `claude-code` or `codex` for the current harness. See [Runtime resolution](references/runtime-resolution.md) for profile locations and overrides.

```bash
python3 <setup-mstack-directory>/scripts/models.py presets
python3 <setup-mstack-directory>/scripts/models.py resolve --harness <harness>
```

Show the active preset, assignments and overrides. If the profile is missing, offer setup. Inspection leaves files unchanged.

Check relevant CLI access with `codex login status` or `claude auth status`. Login alone cannot confirm model access. For a launch check, use an inexpensive model and report what remains unverified. Run Haiku checks outside plan mode, which can select a larger model.

## Configure

When the user requests setup, offer both presets. Suggest `codex-preset` for Codex or `claude-preset` for Claude Code. If a legacy shared `models.toml` exists, offer to carry over its settings. Remove it only after the harnesses using it have migrated and the user confirms.

Preview the full replacement. Include each override the user wants to keep with `--set ROLE.FIELD=VALUE`.

```bash
python3 <setup-mstack-directory>/scripts/models.py configure \
  --harness <harness> --preset <preset> --dry-run
```

Omit `--dry-run` to save the requested profile. Resolve again and report the path, effective assignments and any gaps.
