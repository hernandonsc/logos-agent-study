# Logos Agent Architecture Study

> Comprehensive analysis of 7 agent runtime repositories for building a personal AI agent assistant

## 📚 Repositories Analyzed

| # | Repository | Focus |
|---|------------|-------|
| 1 | [Pi Agent](analysis/pi-analysis.md) | Agent loop, terminal, TUI, skills |
| 2 | [Hermes Agent](analysis/hermes-analysis.md) | Memory layers, self-improvement, web UI |
| 3 | [Archon](analysis/archon-analysis.md) | Harness builder, YAML workflows |
| 4 | [Claude Code](analysis/claude-code-analysis.md) | Coding patterns, tool system, MCP |
| 5 | [OpenClaw](analysis/openclaw-analysis.md) | Multi-channel (20+), ACP protocol |
| 6 | [OpenClaude](analysis/openclaude-analysis.md) | Multi-provider, gRPC, streaming |
| 7 | [Paperclip](analysis/paperclip-analysis.md) | Governance, tickets, heartbeats |

## 📊 Comparative Matrix

See [comparison-matrix.md](analysis/comparison-matrix.md) for detailed cross-referencing.

## 🎯 Key Findings

### Patterns to Reuse

- **Two-layer agent loop**: Pure function core + stateful wrapper (Pi)
- **AsyncGenerator streaming**: Clean backpressure and cancellation (Claude Code, OpenClaude)
- **Tool registry with auto-discovery**: Self-registering modules + AST scanning (Hermes)
- **Descriptor-driven tools**: Tools as data with availability expressions (OpenClaw)
- **Skills as markdown files**: YAML frontmatter + markdown body (all repos)
- **Frozen snapshot memory**: Built once per session, never mid-session (Hermes)
- **Permission as filter layer**: Assembly-time + call-time filtering (Claude Code)
- **Session as JSONL tree**: id/parentId enables branching (Pi)

### Patterns to Avoid

- Process-global mutable state → use contextvars
- Monolithic single-file classes → split into modules
- Lazy require() for circular deps → restructure import graph
- JSON/flat-file state → use SQLite
- Blocking synchronous I/O → use async + watchers

## 📁 Structure

```
.
├── analysis/
│   ├── pi-analysis.md
│   ├── hermes-analysis.md
│   ├── archon-analysis.md
│   ├── claude-code-analysis.md
│   ├── openclaw-analysis.md
│   ├── openclaude-analysis.md
│   ├── paperclip-analysis.md
│   └── comparison-matrix.md
├── docs/
│   ├── logos-agent-v2-architecture.md
│   ├── execution-plan.md
│   └── handover.md
├── repos/                    # Cloned repositories (NOT included)
│   ├── pi/
│   ├── hermes-agent/
│   ├── archon/
│   ├── claude-code/
│   ├── openclaw/
│   ├── openclaude/
│   └── paperclip/
└── README.md
```

## 🚀 Next Steps

1. Implement MVP agent loop based on Pi's two-layer architecture
2. Build tool registry with auto-discovery (Hermes pattern)
3. Create skill system with markdown + YAML frontmatter
4. Add memory system with JSONL tree sessions
5. Implement permission filtering layer
6. Build CLI interface with Ink/React TUI
7. Add web interface with React/Vite

## 📖 References

- [Logos Agent v2 Architecture](docs/logos-agent-v2-architecture.md)
- [Original Handover Document](docs/handover.md)
- [Execution Plan](docs/execution-plan.md)

---

*Study conducted: 2026-06-05*
*Analysis: 7 repositories, 697K tokens, 351 tool uses*