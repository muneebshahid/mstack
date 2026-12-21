# Codex

Use `--provider codex`. The executable is `CODEX_BIN` or `codex`. The launcher checks model and effort against the turn's rollout under `CODEX_HOME` or `~/.codex`, which must be writable for sessions. It can request Fast without verifying the served tier.

On fresh and resumed turns, the launcher disables the child's installed MStack plugin for that run. The parent supplies skill paths. Other plugins stay available.

The checkout stays read-only unless `--allow-writes` enables workspace writes. Narrower limits stay in the prompt.

`--allow-subagents` enables a per-process profile for nested Claude sessions. It permits writes to temporary storage and the `projects`, `session-env` and `debug` directories under `CLAUDE_CONFIG_DIR` or `~/.claude`. It preserves the checkout's write setting and the user's saved configuration.

With `--browser`, Codex starts Playwright outside the shell sandbox. This lets a child check trusted pages even where the sandbox blocks local browser launches. Without that access the parent can run the check and send findings back with `--resume`.

Report unsupported profiles or access failures without disabling the sandbox.
