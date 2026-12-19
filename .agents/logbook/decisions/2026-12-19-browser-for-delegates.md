# Logbook: A delegate gets its browser as tools

## Context

A Codex delegate with `--allow-writes` runs in the `workspace-write` sandbox. On macOS a delegate asked to verify an HTML page in a headless browser tried Chromium, WebKit and Firefox, and each crashed with a system crash dialog. The same binaries ran outside the sandbox. Codex's sandbox profile has a fixed list of the system services a command may reach; a permission profile can widen files, network and Unix sockets, and nothing that a browser needs. Without a browser the delegate could not see what it had built, so every visual fault went through the parent and back.

## Decision

The launcher takes `--browser` for both providers. For that run it adds the Playwright MCP server, approves its tool calls, and adds one line to the prompt naming the tools. A Codex child gets the server through per-run `--config` overrides, a Claude child through `--mcp-config` and an allow rule for the server's tools. The Claude child gets it too because it may itself run inside a Codex parent's sandbox, where a browser started from its shell crashes the same way, and so a caller needs one flag whichever model does the work. Codex starts MCP servers outside the command sandbox, so the browser runs while the delegate's shell stays sandboxed. The flag is off unless the caller assigns it, like `--fast`. Without it, [Delegate](../../../skills/delegate/SKILL.md) has the parent run the browser check and resume the delegate with what failed; the [Codex reference](../../../skills/delegate/references/codex.md) describes both.

Three settings were each needed in the trial: tool approval, because a non-interactive run refuses a tool that needs approval; file access, because the server blocks `file:` URLs by default; and a longer startup timeout for the first `npx` fetch. The package version is pinned in the launcher.

## Rejected

- **Launch the delegate with `danger-full-access`.** Rejected because it gives up the checkout boundary for every command to make one check possible.
- **Always add the browser.** Rejected because it lets the delegate open any local file and any site, which the sandboxed shell cannot. That is fine for a project's own pages and wrong for a delegate reading untrusted content.
- **Serve the page on localhost from the parent in place of file access.** Not built. It is the narrower choice if a delegate ever needs a browser on content that is not trusted.

## Verification and gaps

Repository validation and the launcher's tests passed. The trial ran on one Mac with Codex 0.167 and `@playwright/mcp` 0.0.87, by hand with the same overrides the launcher now passes: the delegate opened a local page, clicked and read the console in headless Chrome with no crash. Through the launcher, a Codex child then found and fixed a planted fault in a page on a fresh turn and on a resumed one, checking each in the browser. The Claude side is covered by the launcher's tests only; a real Claude child, Linux and a machine without Chrome were not tried.
