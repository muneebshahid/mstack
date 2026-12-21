# Claude

Use `--provider claude`. The executable is `CLAUDE_CODE_BIN` or `claude`. The launcher verifies the served model and records the requested effort. Fast is unsupported.

Claude uses its configured tools and `auto` permissions. Read-only scope relies on the prompt. Resolve permission requests within the user's authorization, without blanket bypasses.

`--allow-writes` preapproves edits and file creation in the checkout on fresh and resumed turns. Narrower limits stay in the prompt. The rule excludes added skill directories outside the checkout and shell commands. Existing deny and ask rules still apply. Report denied edits as blocked.

`--plugin-dir` loads the parent's MStack copy. The launcher grants read access to personal Codex skills and disables auto-memory. With `--browser` it adds Playwright for this run through `--mcp-config`.
