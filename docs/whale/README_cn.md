# `Whale`

> 🐋 面向 DeepSeek 深度优化的终端 AI 编程 Agent。Go CLI/TUI — 90% live prefix-cache 命中率，单任务成本约为 Claude Code 的 1/30。

**Whale 源码**: [https://github.com/usewhale/whale](https://github.com/usewhale/whale)

**安装**: `curl -fsSL https://raw.githubusercontent.com/usewhale/whale/main/scripts/install.sh | sh`

Whale 是一个非官方的 DeepSeek CLI / DeepSeek 编程 Agent，运行在终端里。支持读代码、改代码、运行 shell 命令，并通过 MCP 和 Skills 扩展能力——所有设计都针对 DeepSeek 的价格和缓存特性做了优化。

## 🚀 快速开始

```bash
curl -fsSL https://raw.githubusercontent.com/usewhale/whale/main/scripts/install.sh | sh
whale setup
whale
```

## ✨ 核心特性

### Cache-First 循环

Whale 的上下文布局专门为 DeepSeek 的 prefix-cache 机制设计，将上下文分为三个区域：

```
┌──────────────────────────────────────────┐
│ 不可变前缀（IMMUTABLE PREFIX）            │ ← 会话期间固定
│ system prompt + tool specs + skills      │   缓存命中目标
├──────────────────────────────────────────┤
│ 追加式对话日志（APPEND-ONLY TURN LOG）    │ ← 每轮追加
│ [user₁][assistant₁][tool₁][user₂]...     │   保持前缀稳定
├──────────────────────────────────────────┤
│ 可变暂存区（VOLATILE SCRATCH）            │ ← 每轮重置
│ 中间推理 / 规划                          │   不会重复发送
└──────────────────────────────────────────┘
```

**实测**: 真实开发会话中达到 90% 的 prefix-cache 命中率。

### DeepSeek 特有的工具调用修复

针对 DeepSeek 工具调用的已知特性做了专门处理：

1. **修复** — 修正 tool-call JSON 中的格式错误
2. **打捞** — 从 `reasoning_content` 中恢复遗漏的工具调用
3. **扁平化** — 自动展平深层 tool schema 避免参数丢失
4. **恢复** — 精细化处理截断、取消和失败场景

### 内置工具生态

| 工具 | 用途 |
|------|------|
| `read_file` | 按范围和偏移量读取文件 |
| `edit` / `write` | 精确编辑或完全覆写文件 |
| `grep` | 基于 ripgrep 的递归搜索 |
| `exec_shell` | 执行 shell 命令和脚本 |
| `web_search` / `fetch` | 网页搜索和页面抓取 |

### MCP 支持

Whale 支持从 MCP server 加载工具（stdio 和 Streamable HTTP），MCP 工具会走与内置工具相同的审批流程。

### Skills 系统

通过 `$skill-name` 调用可复用的工作流指令。Skills 可用于沉淀团队规范、自定义工具指南或项目特定的工作流。

### 会话持久化

会话自动保存，可通过 `whale resume` 恢复。长时间的开发会话在终端重启后依然可恢复。

## 🔧 命令

| 命令 | 作用 |
|------|------|
| `whale` | 启动交互式 TUI |
| `whale setup` | 保存 DeepSeek API key |
| `whale exec "prompt"` | 非交互运行单条 prompt |
| `whale resume [id]` | 恢复已保存会话 |
| `/ask [prompt]` | 只读提问模式 |
| `/plan [prompt]` | 先规划，再决定是否执行 |
| `/skills` | 查看本地 skills |
| `/mcp` | 查看 MCP server 状态 |

## 📊 成本对比

| 场景 | Whale (DeepSeek) | Claude Code 等价 | 节省 |
|------|-----------------|-----------------|------|
| 多轮编程会话（5轮） | ~$0.001 | ~$0.015 | ~93% |
| 工具调用任务 | ~$0.00014 | ~$0.0034 | ~96% |
| R1 推理任务 | ~$0.0065 | ~$0.044 | ~85% |

## 🎯 Non-goals

- **不做通用多模型外壳。** Whale 是 DeepSeek-only，优先把 DeepSeek 的缓存、工具调用和成本优势做好。
- **不做 IDE。** Whale 是 terminal-first，和你的 shell、git、测试命令一起工作。

## 🔗 链接

- GitHub: [https://github.com/usewhale/whale](https://github.com/usewhale/whale)
- 许可证: MIT
- 免责声明: 本项目与 DeepSeek Inc. 无关
