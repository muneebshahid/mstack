# Codex

Use `--provider codex`. The executable is `CODEX_BIN` or `codex`; pass the assigned model and effort, adding `--fast` when configured.

Fresh and resumed turns keep the checkout read-only unless `--allow-writes` enables workspace writes. The prompt supplies narrower edit scope.

The launcher turns off the child's installed MStack plugin on fresh and resumed turns: Codex cannot load another copy for one run, and the installed version may differ from the parent's, so the child follows the skill paths the parent passes. Other plugins remain available. The plugin's files stay on disk, so a child asked for a skill only by name can still find Codex's copy.

The launcher verifies the turn's model and effort from the native rollout under `CODEX_HOME` or `~/.codex`, which must be writable for sessions. Fast is requested; the served tier is unverified.

With `--allow-subagents`, the launcher uses a per-process permission profile enabling network access, temporary files, and Claude's `projects`, `session-env`, and `debug` directories under `CLAUDE_CONFIG_DIR` or `~/.claude`. This supports nested Claude authentication and resumable sessions while preserving the checkout's write setting. User configuration is unchanged.

The workspace sandbox blocks the macOS system services a browser needs, so Chromium, WebKit and Firefox crash when a child starts one, headless included, and Codex has no setting that allows them. Do not ask a sandboxed child to check its work in a browser: tell it to check by reading, run the browser check from the parent, and send what fails back with `--resume`.

The parent must grant this access before launch; a child cannot relax an enclosing sandbox. Report unsupported permission profiles or remaining access failures without disabling the sandbox.
