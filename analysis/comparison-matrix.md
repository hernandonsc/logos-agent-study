# Logos Agent - Comparative Analysis Matrix

> Cross-reference of 7 Agent Runtime repositories for architecture study

---

## Overview Matrix

| Repository | Language | Stars | Focus Area | Architect | Entry Point |
|------------|----------|-------|------------|-----------|-------------|
| **Pi Agent** | TypeScript | - | Agent loop, TUI, Skills | earendil-works | CLI + TUI |
| **Hermes Agent** | Python/TS | 17k+ | Memory layers, Self-improvement | Nous Research | CLI + Web + Desktop |
| **Archon** | TypeScript | - | Harness builder, Workflows | coleam00 | CLI + Multi-channel |
| **Claude Code** | TypeScript/Bun | - | Coding patterns, MCP | tanbiralam | CLI |
| **OpenClaw** | TypeScript | - | Multi-channel (20+), ACP | openclaw | CLI + Multi-channel |
| **OpenClaude** | TypeScript | - | Multi-provider, gRPC | Gitlawb | CLI + gRPC |
| **Paperclip** | TypeScript | 69k | Governance, Tickets, Heartbeats | paperclipai | Web + API |

---

## Agent Loop Patterns

| Repository | Loop Type | Streaming | Tool Execution | Hooks |
|------------|----------|----------|----------------|-------|
| **Pi Agent** | Pure function + stateful wrapper | ✅ | Sequential / Parallel (configurable) | beforeToolCall, afterToolCall |
| **Hermes Agent** | Imperative loop | ❌ | Sequential only | post-turn hooks |
| **Archon** | AsyncGenerator + DAG executor | ✅ | Per-node sequential | Error classification |
| **Claude Code** | AsyncGenerator | ✅ | Sequential with permission check | canUseTool per call |
| **OpenClaw** | ACP control plane + backend | ✅ | Descriptor-driven routing | beforeToolCall |
| **OpenClaude** | AsyncGenerator | ✅ | Sequential with permission | canUseTool per call |
| **Paperclip** | Heartbeat-driven batch | ✅ | Adapter-based | Recovery service |

---

## Tool System Patterns

| Repository | Schema | Registration | MCP Support | Permission |
|------------|--------|-------------|-------------|------------|
| **Pi Agent** | TypeBox | Dynamic registry | ❌ | before/after hooks |
| **Hermes Agent** | JSON Schema | Self-register via AST | ✅ (mcp_tool.py) | check_fn per tool |
| **Archon** | JSON Schema | NativeTool interface | ✅ (per-provider) | Capability registry |
| **Claude Code** | Zod | Static array + filter | ✅ (dynamic) | ToolPermissionContext |
| **OpenClaw** | TypeScript | Descriptor-driven | ✅ (session-scoped) | Policy pipeline |
| **OpenClaude** | Zod | Static array + filter | ✅ (dynamic) | canUseTool function |
| **Paperclip** | Zod | Adapter-based + plugin | ✅ (mcp-server) | Scope-based authorization |

---

## Memory System Patterns

| Repository | Hot Layer | Cold Layer | Persistence | Cross-session |
|------------|----------|------------|-------------|---------------|
| **Pi Agent** | In-memory | JSONL files (tree) | JSONL with id/parentId | ✅ (buildSessionContext) |
| **Hermes Agent** | SQLite FTS5 | Files (MEMORY.md) | SQLite WAL + Files | ✅ (LLM summarization) |
| **Archon** | In-memory | SQLite/Postgres | Immutable sessions | ✅ (session transitions) |
| **Claude Code** | MEMORY.md files | Project files | File-based | ✅ (nested CLAUDE.md) |
| **OpenClaw** | Runtime state | LanceDB or MEMORY.md | SQLite + Files | ✅ (plugin slot) |
| **OpenClaude** | MEMORY.md files | Topic files | File-based (frontmatter) | ✅ (memoryScan) |
| **Paperclip** | DB rows + RunLog | IssueDocuments | Multi-layer | ✅ (continuation summaries) |

---

## Skill System Patterns

| Repository | Format | Discovery | Loading | Auto-improvement |
|------------|--------|-----------|---------|------------------|
| **Pi Agent** | Markdown + frontmatter | Directory scan + ignore files | Lazy (on invocation) | ❌ |
| **Hermes Agent** | SKILL.md directories | ~/.hermes/skills/ | Slash commands + tools | ✅ (Curator) |
| **Archon** | Markdown files | Bundled + filesystem | Per-node (Claude only) | ❌ |
| **Claude Code** | Markdown + frontmatter | Multiple sources | Lazy (getPromptForCommand) | ❌ |
| **OpenClaw** | Markdown + frontmatter | Workspace + plugins | Snapshot (SHA256 cache) | ❌ |
| **OpenClaude** | Markdown + frontmatter | Priority order loading | getPromptForCommand | ❌ |
| **Paperclip** | SKILL.md with frontmatter | Bundled + company-install | Env var injection | ❌ |

---

## Key Patterns Summary

### Patterns to Copy for Logos Agent

1. **Two-layer agent loop** (Pi): Pure function core + stateful wrapper for testability
2. **AsyncGenerator streaming** (Claude Code, OpenClaude): Clean backpressure and cancellation
3. **Tool registry with auto-discovery** (Hermes): Self-registering modules + AST scanning
4. **Descriptor-driven tools** (OpenClaw): Tools as data with availability expressions
5. **Skills as markdown files** (all): YAML frontmatter + markdown body
6. **Frozen snapshot memory** (Hermes): Built once per session, never mid-session
7. **Permission as filter layer** (Claude Code): Assembly-time + call-time filtering
8. **Session as JSONL tree** (Pi): id/parentId enables branching without copies
9. **Provider abstraction** (Archon): IAgentProvider interface for multi-backend
10. **Heartbeat scheduling** (Paperclip): Discrete execution windows with recovery

### Patterns to Avoid

1. **Process-global mutable state** (Hermes): Use contextvars or instances
2. **Monolithic single-file classes** (Hermes): Split into composable modules
3. **Lazy require() for circular deps** (Claude Code): Restructure import graph
4. **JSON/flat-file state** (OpenClaw): Use SQLite instead
5. **Blocking synchronous filesystem reads** (OpenClaude): Use watchers + async

---

## Architecture Recommendations for Logos Agent

```
┌─────────────────────────────────────────────────────────────┐
│                      LOGOS AGENT ARCHITECTURE               │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ┌─────────────────────────────────────────────────────┐   │
│  │                    CORE LAYER                        │   │
│  │  ┌─────────────┐  ┌─────────────┐  ┌────────────┐  │   │
│  │  │ Agent Loop  │  │  Registry   │  │   Hooks    │  │   │
│  │  │ (Pure Fn)   │  │ (Auto-discover) │ (Before/After) │  │   │
│  │  └─────────────┘  └─────────────┘  └────────────┘  │   │
│  └─────────────────────────────────────────────────────┘   │
│                           │                                 │
│  ┌─────────────────────────────────────────────────────┐   │
│  │                   HARNESS LAYER                      │   │
│  │  ┌─────────────┐  ┌─────────────┐  ┌────────────┐  │   │
│  │  │  Session    │  │   Memory    │  │  Scheduler │  │   │
│  │  │ (JSONL tree)│  │ (Frozen)    │  │ (Cron/Event) │  │   │
│  │  └─────────────┘  └─────────────┘  └────────────┘  │   │
│  └─────────────────────────────────────────────────────┘   │
│                           │                                 │
│  ┌─────────────────────────────────────────────────────┐   │
│  │                   APPLICATION LAYER                   │   │
│  │  ┌─────────────┐  ┌─────────────┐  ┌────────────┐  │   │
│  │  │ Personas    │  │   Skills    │  │  Tools     │  │   │
│  │  │ (Multi)     │  │ (Markdown)  │  │ (Registry) │  │   │
│  │  └─────────────┘  └─────────────┘  └────────────┘  │   │
│  └─────────────────────────────────────────────────────┘   │
│                           │                                 │
│  ┌─────────────────────────────────────────────────────┐   │
│  │                   INTERFACE LAYER                    │   │
│  │  ┌─────────────┐  ┌─────────────┐  ┌────────────┐  │   │
│  │  │    CLI      │  │   Web UI    │  │  Channels  │  │   │
│  │  │ (Ink/React) │  │ (React/Vite)│  │ (Telegram) │  │   │
│  │  └─────────────┘  └─────────────┘  └────────────┘  │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### Key Architectural Decisions

| Decision | Recommendation | Source |
|----------|-----------------|--------|
| **Agent Loop** | Pure function + stateful wrapper | Pi |
| **Tool System** | Descriptor-driven with Zod schemas | OpenClaw + Claude Code |
| **Memory** | JSONL tree sessions + frozen snapshots | Pi + Hermes |
| **Skills** | Markdown files with YAML frontmatter | All |
| **Permission** | Filter layer at assembly + call time | Claude Code |
| **Extensibility** | Plugin SDK boundary + MCP support | OpenClaw |
| **Multi-agent** | Coordinator + workers via notifications | Claude Code |
| **Scheduling** | Heartbeat windows with recovery | Paperclip |
| **Provider** | IAgentProvider interface + registry | Archon |

---

*Generated for Logos Agent Architecture Study - 2026-06-05*