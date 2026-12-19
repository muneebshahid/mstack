# Claude

Use `--provider claude`. The executable is `CLAUDE_CODE_BIN` or `claude`; pass the assigned model and effort.

Claude uses its configured tools and `auto` permissions. Read-only and edit scope are prompt instructions, not a sandbox. Resolve permission prompts within the user's authorization; do not enable blanket permission bypass.

`--allow-writes` adds an `Edit` allow rule scoped to the checkout, covering file creation and edits on fresh and resumed turns. Narrower file assignments remain in the prompt. It does not preapprove edits to added skill directories or arbitrary shell commands; existing deny and ask rules still apply. Report denied writes as blocked work even if the process exits successfully.

The launcher loads the packaged MStack plugin with `--plugin-dir`, overriding any installed copy, and grants read access to personal Codex skills. Auto-memory is disabled. It verifies the served model; effort is recorded as requested. Fast is unsupported.

`--browser` adds the Playwright MCP server to that run with `--mcp-config` and allows its tools, since nobody is there to approve them. The child is told to use those tools and not a browser started from the shell, which crashes when the parent is a sandboxed Codex. The server, its files and what it widens are the same as for a Codex child, described in the [Codex reference](codex.md).
