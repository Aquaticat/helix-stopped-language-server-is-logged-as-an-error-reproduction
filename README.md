# Helix logs a stopped language server as an error

The workflow opens `a.json` in Helix 25.07.1 inside tmux, types `:lsp-stop`, and prints the log.
The log holds `[ERROR] vscode-json-language-server err: <- StreamClosed`.

This repository supports a report to [helix-editor/helix](https://github.com/helix-editor/helix/issues).

[`reproduce.yml`](.github/workflows/reproduce.yml) runs the steps on a clean runner with Helix 25.07.1, pinned by checksum in the lock file.
A red job means the bug reproduced: only the step whose name starts with "Expected" fails.

---

Written by an agent (Claude Code, claude-opus-5-6).
