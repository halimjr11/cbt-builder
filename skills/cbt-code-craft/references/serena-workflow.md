# Serena Semantic Code Workflow & Multi-Agent Setup

Serena is an LSP-backed MCP server that gives AI coding agents symbol-level navigation, cross-file reference tracking, atomic refactoring, and persistent project memory across 40+ languages (TypeScript, JavaScript, Python, PHP, Go, Rust, Java, C#, Ruby, C++).

## 1. Symbol-First Playbook for CBT Codebases

| Task | Preferred Serena Tool | Why It Beats Raw Text Edits |
| --- | --- | --- |
| Map an unfamiliar module (`attempts`, `auth`, `admin`) | `get_symbols_overview` | Lists classes, functions, and handlers in ~5% of the tokens of a full file read. |
| Inspect a handler or scoring function | `find_symbol` (`include_body=true`) | Reads only the target symbol without pulling unrelated boilerplate into context. |
| Change an API field (e.g. `Attempt.section` or `audio: 'gated'`) | `find_referencing_symbols` | Finds every backend route, frontend view, and test referencing that symbol across the repo so nothing breaks silently. |
| Refactor a function or controller method | `replace_symbol_body` | Atomic replacement bounded by syntax tree instead of fragile whitespace matching. |
| Rename an entity or helper across files | `rename_symbol` | Updates all symbol references safely via the language server. |
| Persist CBT invariants across sessions | `write_memory` / `read_memory` | Keeps `ExamBlueprint`, security invariants, and test commands handy without bloating prompts. |

### Recommended CBT Refactor Sequence
1. `find_referencing_symbols` on the contract being changed (e.g., `Attempt`, `packet`, `streamMedia`).
2. Update backend handler + DB query first (`replace_symbol_body`).
3. Update every frontend consumer identified in step 1.
4. Update API, security, and browser regression tests.
5. Run build + full QA suite; clean any AI-slop comments (`antislop-code`).

## 2. Optional 3-Line Setup (Works Across Antigravity, Claude Code, Codex, Cursor)

Serena is optional: `cbt-builder` works cleanly without it, and automatically leverages it whenever configured.

Install Serena locally via `uv`:

```bash
uv tool install -p 3.13 serena-agent@latest --prerelease=allow
```

Add to your host's MCP configuration (`~/.gemini/config/mcp_config.json` in Antigravity, `.mcp.json` in Claude Code, `~/.codex/config.toml` in Codex, or `.cursor/mcp.json` in Cursor):

```json
{
  "mcpServers": {
    "serena": {
      "command": "serena",
      "args": ["start-mcp-server", "--context", "ide", "--project-from-cwd"]
    }
  }
}
```

> Never hard-register `serena` inside a shared plugin's `mcp_config.json` unless you know every target machine already has `serena` on `PATH`; keeping it user-configured avoids startup errors on machines without Python/`uv`.
