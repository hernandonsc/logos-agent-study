# Pi Agent - Deep Analysis

> **Language:** TypeScript  
> **Focus:** Agent loop, terminal, TUI, skills system  
> **Repository:** pi

---

## Overview

Pi is a minimal, extensible terminal coding harness. The user talks to it and it calls LLM tools (read, write, edit, bash, grep, find, ls) to fulfill requests. The core runs in interactive, print, JSON, and RPC modes. It is extensible via TypeScript extensions, markdown-based skills, prompt templates, and themes — all bundled and shared via npm or git as "Pi Packages". The philosophy is aggressively extensible core with no built-in sub-agents, plan mode, permission popups, or background bash.

---

## Architecture

4-package TypeScript monorepo. pi-agent-core (low-level agent loop + types), pi-ai (LLM providers, streaming, models), pi-coding-agent (full application: tools, session, extensions, TUI, modes), pi-tui (terminal UI component primitives). Layered architecture where harness wraps the low-level loop to add session persistence, retry, and compaction. The coding-agent further wraps the harness with AgentSession, which is mode-agnostic and shared across interactive/print/RPC modes.

---

## Agent Loop

The loop is split into two layers: (1) Low-level `runAgentLoop` in pi-agent-core — pure function that takes `prompts[]`, `AgentContext`, and `AgentLoopConfig`. It handles the nested while loop: stream assistant response, collect tool calls, execute them (sequential or parallel), emit events, check `shouldStopAfterTurn`, drain steering/follow-up queues. `convertToLlm` transforms AgentMessage[] to LLM-native Message[] only at the streaming boundary. (2) High-level `Agent` class wraps this with state management, event listeners, and message queuing APIs (steer/followUp). (3) `AgentHarness` in pi-agent-core further wraps `Agent` with session persistence, branching, compaction hooks, resource injection. (4) `AgentSession` in coding-agent adds model management, auto-compaction, retry logic, extension binding, and per-turn system prompt building. Input flows: user prompt → expansion (skills, templates) → `AgentSession.prompt()` → `Agent.prompt()` → `runAgentLoop()` → LLM stream → tool execution → `toolResult` messages → next turn or stop. Events are emitted at every lifecycle point (agent_start, turn_start, message_start, tool_execution_start/end, turn_end, agent_end).

---

## Tool System

Tool definitions use TypeBox TSchema for parameters and are split into two concepts: `ToolDefinition` (for LLM description, prompt snippets, guidelines, render functions — used by AgentSession's system prompt builder) and `AgentTool` (executable interface with `execute(toolCallId, params, signal, onUpdate)`). `createAllToolDefinitions()` synthesizes both from TypeBox schemas. Tools are registered into a `_toolRegistry` Map<string, AgentTool> and a `_toolDefinitions` Map<string, ToolDefinitionEntry>. Extension tools are wrapped via `wrapRegisteredTools()`. The agent loop has two hook points: `beforeToolCall` (can block execution, mutate args) and `afterToolCall` (can override result content/details/isError/terminate). Execution modes: "sequential" (one at a time) and "parallel" (preflight all, then run concurrently). `prepareToolCallArguments()` runs `tool.prepareArguments()` before schema validation. Tools emit partial results via `onUpdate` callback.

---

## Memory System

Sessions stored as JSONL files at `~/.pi/agent/sessions/` organized by working directory. Each entry is a JSON line with `{type, id, parentId, timestamp, ...}`. Entry types: message, model_change, thinking_level_change, compaction, branch_summary, custom_entry, custom_message, label, session_info. The tree structure (id/parentId) supports in-place branching — `/tree` navigates without copying files. Compaction summarizes old messages with a compaction entry, keeping full history in file. Auto-compaction triggers on context overflow (error → compact → retry) or threshold (context near full → compact → user continues). `buildSessionContext()` reconstructs the active-path messages for LLM context from the JSONL tree. `SessionManager` handles appending, branching, navigating, and building context from the tree. `AgentHarness` delegates session I/O to a `Session` abstraction with pluggable storage (JSONL or in-memory).

---

## Skill System

Skills are markdown files discovered from directories. Discovery rules: directories containing `SKILL.md` become a skill (name from frontmatter or parent dir); root `.md` files also become skills. Each skill has YAML frontmatter (`name`, `description`, `disable-model-invocation`). Name must be lowercase alphanumeric/hyphens only, description is required. `.gitignore`, `.ignore`, `.fdignore` files are honored during directory traversal. Skills are loaded via `loadSkills()` which recursively walks directories, respects ignore files, parses frontmatter with YAML, and returns `{skills, diagnostics}`. Skills are invoked via `/skill:name` command or auto-loading. At invocation, they are formatted as XML skill blocks (`<skill name="..." location="...">...</skill>`) injected into the conversation as context. The `formatSkillInvocation()` function in pi-agent-core harness creates this block with relative path references. Skills can be placed in `~/.pi/agent/skills/`, `~/.agents/skills/`, `.pi/skills/`, `.agents/skills/` (from cwd up), or bundled in Pi packages.

---

## Key Files

- `repos\pi\packages\agent\src\agent-loop.ts`
- `repos\pi\packages\agent\src\agent.ts`
- `repos\pi\packages\agent\src\types.ts`
- `repos\pi\packages\agent\src\harness\agent-harness.ts`
- `repos\pi\packages\agent\src\harness\skills.ts`
- `repos\pi\packages\agent\src\harness\session\session.ts`
- `repos\pi\packages\coding-agent\src\core\agent-session.ts`
- `repos\pi\packages\coding-agent\src\core\extensions\types.ts`
- `repos\pi\packages\coding-agent\src\core\extensions\loader.ts`
- `repos\pi\packages\coding-agent\src\core\extensions\runner.ts`
- `repos\pi\packages\coding-agent\src\core\tools\index.ts`
- `repos\pi\packages\coding-agent\src\core\session-manager.ts`
- `repos\pi\packages\coding-agent\src\core\compaction\compaction.ts`
- `repos\pi\packages\coding-agent\src\modes\interactive\interactive-mode.ts`
- `repos\pi\packages\tui\src\tui.ts`
- `repos\pi\packages\coding-agent\src\main.ts`

---

## Patterns to Reuse

- Two-layer agent loop: pure low-level `runAgentLoop()` for orchestration + stateful `Agent` class for API = testable and embeddable
- Event-driven tool lifecycle with typed beforeToolCall/afterToolCall hooks that can block, mutate args, or override results
- Tool execution modes (sequential/parallel) as a configurable strategy, not hardcoded behavior
- Typed event system with discriminated union event types (AgentEvent) and per-phase emitters (agent_start, turn_start, tool_execution_start/end, etc.)
- Extension API via typed `ExtensionAPI` object with registration methods (registerTool, registerCommand, registerShortcut, on) rather than subclassing
- Skills as markdown files with YAML frontmatter (name, description, disable-model-invocation) discovered from disk — enables community sharing
- Session persistence as JSONL with tree structure (id/parentId) — enables branching, compaction, and full history without separate files
- Harness pattern: thin wrapper around core loop that adds session I/O, resource injection, and hook emission without modifying the core
- convertToLlm boundary: AgentMessage[] only converted to LLM-native Message[] right before the streaming call — keeps the loop representation-agnostic
- Extension runtime invalidation: stale extensions throw if used after reload/session-switch — prevents subtle bugs with captured context
- Steering and follow-up queues as distinct delivery semantics injected at different loop points (before next turn vs. after agent would stop)
- Multi-phase context building: system prompt constructed from base + skills + context files + prompt templates + tool snippets + guidelines, all composable

---

## Patterns to Avoid

- Passing mutable agent state directly into the loop — use context snapshots to avoid state bleeding between turns
- Blocking tool execution in beforeToolCall without a clear reason — pi's approach (block with reason) is better than silent skipping
- Heavy extension loading synchronously at startup — pi uses jiti for async TS loading with bundled virtual modules for the binary
- Single monolithic Agent class trying to do everything — pi's separation (core loop / Agent / AgentHarness / AgentSession) is cleaner though it adds complexity
- Sessions stored as full JSON rather than JSONL — JSONL enables incremental append and tree structure without rewriting history

---

## Key Insights

Pi's most important architectural lesson: keep the agent loop itself pure and stateless (a function from config+context to events), then layer stateful concerns (session persistence, retry, compaction, extension binding) as independent wrappers. This makes the core testable and reusable while the application layer remains complete. The extension system is the primary extensibility mechanism — not plugins, not MCP — with a typed event bus that covers the entire agent lifecycle. Skills are an elegant lightweight pattern: markdown files with frontmatter become injectable context blocks without requiring any code. The session format (JSONL with tree structure) is a underrated insight: it enables in-place branching, compaction with history preservation, and natural versioning without schema migrations. For Logos Agent: consider separating the core loop as a pure function, building the harness as a resource/session layer on top, and keeping the application as a UI/shell layer that wraps the harness. The steering/follow-up queue distinction is worth adopting — it cleanly solves the "interrupt vs. queue" problem. Extension system design: typed registration + typed events + stale context detection is more robust than hook arrays.

---

*Generated for Logos Agent Architecture Study*