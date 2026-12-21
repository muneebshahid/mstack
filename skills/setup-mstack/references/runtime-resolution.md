# Runtime model resolution

Use the calling skill's installation. [Delegate](../../delegate/SKILL.md) resolves the requested role to `model`, `effort` and `fast`. Pass the current harness explicitly because children inherit their parent's environment.

The profile selects a `preset` and can override fields under `[roles.<role>]`. The legacy `models.toml` sits beside the `profiles/` directory. The resolver uses the first applicable path in this order.

1. `MSTACK_CONFIG` if set. Pass an absolute path to external children when sharing a specific file.
2. `$XDG_CONFIG_HOME/mstack/profiles/<harness>.toml` if `XDG_CONFIG_HOME` is set.
3. `~/.config/mstack/profiles/<harness>.toml` otherwise.

For `resolve`, use `--preset` only for inspection or an explicit preset request. Add `--no-user-config` to see the packaged assignments without local overrides. A missing profile calls for [Setup](../SKILL.md).
