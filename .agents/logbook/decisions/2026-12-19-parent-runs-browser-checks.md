# Logbook: The parent runs a sandboxed delegate's browser checks

## Context

A Codex delegate with `--allow-writes` runs in the `workspace-write` sandbox. On macOS a delegate asked to verify an HTML page in a headless browser tried Chromium, WebKit and Firefox, and each crashed with a system crash dialog. The same binaries ran outside the sandbox. Codex's sandbox profile has a fixed list of the system services a command may reach; a permission profile can widen files, network and Unix sockets, and nothing that a browser needs.

## Decision

A sandboxed delegate is not asked for browser checks. The parent tells it to check by reading, runs the browser check itself, and resumes the delegate with what failed. [Delegate](../../../skills/delegate/SKILL.md) says so under Follow up and the [Codex reference](../../../skills/delegate/references/codex.md) says why.

## Rejected

- **Launch the delegate with `danger-full-access`.** Rejected because it gives up the checkout boundary for every command to make one check possible.
- **Give the delegate a browser through an MCP server.** Not tried. It would let a delegate check its own work, and it widens what the delegate can reach to any local file or site. Worth a test if round trips through the parent become the slow part.

## Verification and gaps

Repository validation passed. The crash and the pass outside the sandbox were seen on one Mac with Codex 0.167; Linux was not tested.
