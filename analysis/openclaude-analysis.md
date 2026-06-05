# OpenClaude - Deep Analysis

> **Language:** TypeScript  
> **Focus:** Multi-provider (OpenAI, Gemini, Codex, Ollama), gRPC  
> **Repository:** openclaude

---

## Overview

OpenClaude is an open-source coding-agent CLI that opens Claude Code-style workflows to any LLM provider (OpenAI-compatible, Gemini, GitHub Models, Codex, Ollama, Atomic Chat, and 200+ models). It provides tool-driven coding (Bash, file read/write/edit, grep, glob, agents, tasks, MCP, slash commands), streaming responses, multi-step tool loops, and provider profiles. It also ships as a headless gRPC service for embedding into CI/CD pipelines or custom UIs. Architecture is TypeScript-based with a React/Ink TUI for the interactive REPL, a headless query engine, MCP integration via @modelcontextprotocol/sdk, and multi-agent support.

---

## Architecture

Multi-provider CLI with unified tool interface. Feature-flagged modules via `feature()` (bun:bundle) for dead code elimination. Async generator-based streaming query loop. React/Ink TUI for interactive REPL, headless gRPC server for embedding. MCP integration via @modelcontextprotocol/sdk. Task system (LocalAgentTask, RemoteAgentTask, InProcessTeammateTask) for background work. Coordinator mode for multi-agent orchestration. AppState + Zustand-like store pattern for global session state.

---

## Agent Loop

1. User input arrives via REPL (interactive) or SDK/gRPC (headless). 2. `processUserInput()` handles slash commands and skill invocations — mutates the message list before the API call. 3. `QueryEngine.submitMessage()` builds the system prompt (tools, context, memory instructions) and calls `query()`. 4. `query()` runs the core loop: API call → parse streaming response → if tool calls, `runTools()` executes them (permission check via `canUseTool` → validate input → execute → format result) → feed tool results back into next API call. Loop continues until a text response (no more tool calls). 5. `QueryEngine` is a stateful class holding mutable messages, read-file cache, usage tracking. 6. Response streams back token-by-token via `AsyncGenerator<SDKMessage>`. Multi-turn context persists in `mutableMessages`. Subagents run their own `QueryEngine` with their own message history.

---

## Tool System

Tools are registered as a static array in `getAllBaseTools()` in `tools.ts` and filtered by mode (simple/bare/coordinator) and permission context. Each tool implements the `ToolDef` interface: `name`, `description`, `inputSchema` (Zod), `outputSchema` (Zod), `prompt()` (human-readable instructions), `call(input, context)` (execution), `checkPermissions()`, `validateInput()`, `isEnabled()` (runtime gate). Tools are combined with MCP tools in `assembleToolPool()`: deduplicated by name (built-ins win), sorted for prompt-cache stability. Execution flows through `toolExecution.ts`: permission check → input validation (AJV + Zod) → execute → format result → emit stream event. Streaming tool executor (`StreamingToolExecutor.ts`) handles long-running tools that stream output. MCP tools use the same interface with a passthrough schema (MCP defines its own). Permission hooks (`useCanUseTool.tsx`) integrate with the REPL UI for user prompts. Zod schemas are lazily compiled to avoid startup cost.

---

## Memory System

File-based memory via `~/.claude/projects/<slug>/memory/` directory. A `MEMORY.md` index file points to topic files. Topic files use typed frontmatter (type: user | feedback | project | reference). The agent is given behavioral instructions about when to save memories and what taxonomy to use. Memory prompt is built in `memdir.ts` and injected into the system prompt. Team memory adds a shared team directory alongside individual memory. In KAIROS (assistant) mode, an append-only daily log replaces the index-writes pattern. Memory loading is cache-friendly (system prompt sections are memoized). Memory scan (`memoryScan.ts`) can be used for semantic retrieval.

---

## Skill System

Skills are slash commands defined as markdown files with YAML frontmatter. Loaded from multiple sources in priority order: managed (enterprise policy) → user (~/.claude/skills/) → project (.claude/skills/) → MCP servers (via `resources/list`) → bundled. The loader (`loadSkillsDir.ts`) walks directories for `SKILL.md` files, parses frontmatter for name, description, allowed-tools, effort, model, paths (conditional activation), hooks, and execution context. Deduplication uses `realpath()` to resolve symlinks. Dynamic discovery walks up from touched file paths to find nested `.claude/skills/` directories. Conditional skills activate when their `paths` patterns (gitignore-style) match files being operated on. MCP skills are read via `resources/read` and parsed identically to file-based skills, but shell execution and allowed-tools are stripped for security. Skills implement a `getPromptForCommand(args, toolUseContext)` method that returns a prompt string or content block — allowing argument substitution, env-var injection (`${CLAUDE_SKILL_DIR}`, `${CLAUDE_SESSION_ID}`), and shell-command pre-execution.

---

## Key Files

- `C:\_code\reverse-engineering\repos\openclaude\src\QueryEngine.ts`
- `C:\_code\reverse-engineering\repos\openclaude\src\query.ts`
- `C:\_code\reverse-engineering\repos\openclaude\src\tools.ts`
- `C:\_code\reverse-engineering\repos\openclaude\src\Tool.ts`
- `C:\_code\reverse-engineering\repos\openclaude\src\services\tools\toolExecution.ts`
- `C:\_code\reverse-engineering\repos\openclaude\src\services\mcp\client.ts`
- `C:\_code\reverse-engineering\repos\openclaude\src\skills\loadSkillsDir.ts`
- `C:\_code\reverse-engineering\repos\openclaude\src\memdir\memdir.ts`
- `C:\_code\reverse-engineering\repos\openclaude\src\grpc\server.ts`
- `C:\_code\reverse-engineering\repos\openclaude\src\proto\openclaude.proto`
- `C:\_code\reverse-engineering\repos\openclaude\src\main.tsx`
- `C:\_code\reverse-engineering\repos\openclaude\src\tools\AgentTool\AgentTool.tsx`
- `C:\_code\reverse-engineering\repos\openclaude\src\tools\AgentTool\runAgent.ts`
- `C:\_code\reverse-engineering\repos\openclaude\src\state\AppState.tsx`
- `C:\_code\reverse-engineering\repos\openclaude\src\skills\mcpSkills.ts`

---

## Patterns to Reuse

- AsyncGenerator-based streaming agent loop: `async function* query(params)` yields stream events and messages, making streaming, interruption, and tool-result feedback natural.
- Separating QueryEngine (plain class, no UI dependencies) from the REPL/presentation layer — enables headless, SDK, and gRPC reuse of the same core loop.
- Feature-flagged build-time dead code elimination via `feature('FLAG_NAME')` guards with conditional requires — keeps binaries small and codebases parallel.
- Tool interface as a simple object (`buildTool({ name, description, inputSchema, outputSchema, call, checkPermissions, validateInput, isEnabled })`) — uniform, composable, testable in isolation.
- Permission system as a pure function `canUseTool(tool, input, context): Promise<PermissionResult>` — decoupled from tool execution and easy to reason about.
- Skill loading from markdown with YAML frontmatter (`parseFrontmatter`) — allows users to define slash commands as files, with support for allowed-tools, paths, effort, model routing, and conditional activation.
- MCP client wrapper around @modelcontextprotocol/sdk with multi-transport support (stdio, SSE, HTTP/Streamable) and tool normalization to the unified interface.
- AssembleToolPool pattern: `getTools(permissionContext)` + MCP tools, filtered by deny rules, deduplicated by name — single source of truth for the tool list.

---

## Patterns to Avoid

- Avoid deeply nested mutable state — AppState works because updates are always through `setAppState(fn => prev)`, but larger state objects become harder to trace. Start with narrower state slices.
- Avoid blocking synchronous filesystem reads during startup (they use chokidar watchers and async prefetch instead).
- Avoid importing heavy modules at top level when feature-flagged — always use lazy `require()` or dynamic `import()` inside `feature()` guards.
- Avoid monolithic tool implementations — every tool in OpenClaude is a single-instance class with a consistent `buildTool()` interface, making them independently testable.

---

## Key Insights

Key insights for building Logos Agent: (1) Separate the query engine from the UI — `QueryEngine` is a plain class that works headless and in REPL, enabling gRPC embedding. (2) Async generator pattern (`AsyncGenerator<yield, return>`) is the right abstraction for streaming tool loops — cleanly models backpressure and interruption. (3) Tool registry as a plain sorted array with `isEnabled()` guards is simpler and more debuggable than dynamic registration. (4) Feature flags at build time (`feature()`) keep dead code out of production binaries — Logos Agent should use the same pattern. (5) Permission system is a pure function `canUseTool(tool, input)` returning `{behavior: 'allow'|'deny'|'ask', ...}` — stateless and composable. (6) Skills are just markdown files with YAML frontmatter — the loader handles multiple sources, deduplication by inode, conditional activation by path patterns. (7) MCP integration follows the standard SDK with two transports (stdio, SSE/HTTP) and tool normalization. (8) AppState is a single mutable object passed through closures — not a full reactive state machine, just `getAppState() / setAppState(fn => ...)`.

---

*Generated for Logos Agent Architecture Study*