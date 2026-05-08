# `Whale`

> 🐋 A DeepSeek-native coding agent for the terminal. Go CLI/TUI — 90% prefix-cache hit rate, ~30× cheaper per task vs Claude Code.

**Whale Source Code**: [https://github.com/usewhale/whale](https://github.com/usewhale/whale)

**Install**: `curl -fsSL https://raw.githubusercontent.com/usewhale/whale/main/scripts/install.sh | sh`

Whale is an unofficial DeepSeek CLI / DeepSeek coding agent that runs entirely in the terminal. It can read code, edit files, run shell commands, and extend the agent with MCP and Skills — all optimized for DeepSeek's unique economic and behavioral profile.

## 🚀 Quick Start

```bash
curl -fsSL https://raw.githubusercontent.com/usewhale/whale/main/scripts/install.sh | sh
whale setup
whale
```

## ✨ Key Features

### Cache-First Loop

Whale's context layout is designed around DeepSeek's prefix-cache mechanism. Context is partitioned into three regions:

```
┌──────────────────────────────────────────┐
│ IMMUTABLE PREFIX                         │ ← fixed for session
│ system prompt + tool specs + skills      │   cache hit target
├──────────────────────────────────────────┤
│ APPEND-ONLY TURN LOG                     │ ← append-only per turn
│ [user₁][assistant₁][tool₁][user₂]...     │   preserves prefix
├──────────────────────────────────────────┤
│ VOLATILE SCRATCH                         │ ← reset each turn
│ intermediate reasoning / plans           │   never re-sent
└──────────────────────────────────────────┘
```

**Measured**: 90% live prefix-cache hit rate on real development sessions.

### DeepSeek-Specific Tool-Call Repair

DeepSeek's tool-call behavior has known quirks. Whale includes dedicated handling:

1. **Repair** — fix malformed or escaped JSON in tool-call payloads
2. **Scavenge** — recover tool calls leaked into `reasoning_content`
3. **Flatten** — auto-flatten deep tool schemas to avoid parameter loss
4. **Recovery** — handle truncation, cancellation, and failure granularly

### Built-In Tool Ecosystem

| Tool | Purpose |
|------|---------|
| `read_file` | Read files with scoped offsets |
| `edit` / `write` | Surgical file edits or full rewrites |
| `grep` | Recursive search with ripgrep |
| `exec_shell` | Run shell commands and scripts |
| `web_search` / `fetch` | Web search and page fetching |

### MCP Support

Whale can load tools from MCP servers — stdio and Streamable HTTP. MCP tools go through the same approval flow as built-in tools.

### Skills System

Reusable workflow instructions via `$skill-name` invocation. Skills can codify team conventions, custom tool guidance, or project-specific workflows.

### Session Persistence

Sessions auto-persist and can be resumed with `whale resume`. Long-running development sessions stay recoverable across terminal restarts.

## 🔧 Commands

| Command | Purpose |
|---------|---------|
| `whale` | Start interactive TUI |
| `whale setup` | Save DeepSeek API key |
| `whale exec "prompt"` | Run one-shot non-interactively |
| `whale resume [id]` | Resume a saved session |
| `/ask [prompt]` | Read-only question mode |
| `/plan [prompt]` | Plan first, then execute |
| `/skills` | List available skills |
| `/mcp` | Show MCP server status |

## 📊 Cost Comparison

| Scenario | Whale (DeepSeek) | Claude Code Equivalent | Savings |
|----------|-----------------|----------------------|---------|
| Multi-turn coding session (5 turns) | ~$0.001 | ~$0.015 | ~93% |
| Tool-use task | ~$0.00014 | ~$0.0034 | ~96% |
| R1 reasoning task | ~$0.0065 | ~$0.044 | ~85% |

## 🎯 Non-Goals

- **Not a generic multi-model wrapper.** Whale is DeepSeek-only and prioritizes DeepSeek-specific optimizations.
- **Not an IDE.** Terminal-first — works with your shell, git, and test commands.

## 🔗 Links

- GitHub: [https://github.com/usewhale/whale](https://github.com/usewhale/whale)
- License: MIT
- Disclaimer: This project is not affiliated with DeepSeek Inc.
