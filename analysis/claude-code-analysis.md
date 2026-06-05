# Claude Code - Deep Analysis

> **Language:** TypeScript/Bun  
> **Focus:** Coding patterns, tool system, MCP integration  
> **Repository:** claude-code

---

## Overview

Claude Code is a production CLI coding assistant built with TypeScript/Bun that provides an interactive REPL-driven workflow. It uses a React/Ink TUI for the terminal UI, streams responses from the Anthropic API, and exposes a rich tool system including file operations, bash execution, MCP integration, multi-agent spawning, task management, and a skill system. It supports coordinator mode for orchestrating multiple workers, background agent tasks, session persistence, and plugin/skill extensibility.

---

## Architecture

Modular ESM architecture with lazy dynamic imports for fast-path optimization. Feature flags via `feature()` (from `bun:bundle`) gate code paths enabling dead-code elimination in builds. React/Ink TUI, Zod schema validation, @anthropic-ai/sdk for API calls, @modelcontextprotocol/sdk for MCP integration. Global AppState store. Circular dependencies broken via lazy require(), lazySchema(), lazy getters, and leaf modules for registration (mcpSkillBuilders.ts pattern). Agent tooling uses async generators for streaming. Tool permission system as a composable filter layer.

---

## Agent Loop

Input (user prompt or CLI invocation) flows: cli.tsx (fast-path dispatch for flags/versions) -> main.tsx (startup: configs, telemetry, growthbook, MCP) -> replLauncher.tsx (REPL TUI) -> QueryEngine.submitMessage() (async generator) -> fetchSystemPromptParts() (builds system prompt with tools, memory, user context, custom prompt) -> query() from query.ts (streaming SDK call via @anthropic-ai/sdk messages.create) -> SDK streams back events (content blocks, tool uses, metadata) -> for each tool_use block: findToolByName() resolves tool, canUseTool() checks permission context, tool.call() executes with toolUseContext (cwd, abort, appState, mcpClients) -> results normalized and injected back as user message -> loop continues until complete -> session transcript recorded to disk. Coordinator mode adds TEAM_CREATE/DELETE/SEND_MESSAGE tools for multi-agent; worker agents run as independent QueryEngine sessions with task notifications delivered back to coordinator.

---

## Tool System

Every tool implements the ToolDef interface: `name`, `description()`, `prompt()`, `inputSchema`, `outputSchema`, `call()`, `checkPermissions()`, `renderToolUseMessage`, `renderToolResultMessage`, `mapToolResultToToolResultBlockParam`, `isEnabled()`, `isOpenWorld?()`, `maxResultSizeChars?`. `buildTool()` from Tool.ts is the factory. Tools are assembled in tools.ts: `getAllBaseTools()` returns all conditionally-instantiated tool classes (feature-gated), `getTools(permissionContext)` filters by deny rules and env, `assembleToolPool(permissionContext, mcpTools)` merges built-in + MCP tools with deduplication (built-ins win on conflict). MCP tools are generated dynamically from `Client.listTools()` via the MCP SDK; each MCP tool uses a passthrough schema (`.passthrough()`) because schemas come from the server. Permission checking uses a `canUseTool` function that is wrapped per-call to track denials. Tool execution context (ToolUseContext) carries cwd, abort controller, appState updater, MCP clients, hooks, notification handlers, and nested memory paths.

---

## Memory System

Two-layer memory: (1) Local MEMORY.md per project loaded via loadMemoryPrompt() in memdir.ts — parsed for frontmatter directives (whenToAccess, whatNotToSave, trusting level) and truncated to 200 lines / 25KB. Injected as attachment messages into the system prompt context. (2) Auto-memory via CLAUDE.md files in project subdirectories, managed in bootstrap/state.ts and loaded via getClaudeMds(). Coordinator mode adds teamMemPaths.ts for cross-worker shared memories. Memory files are fetched asynchronously (startRelevantMemoryPrefetch) and deduplicated via loadedNestedMemoryPaths Set in ToolUseContext to avoid re-injecting the same CLAUDE.md across turns. Skills can declare their own `files` for disk extraction on first invocation.

---

## Skill System

A `Command` is the universal skill primitive: `{ type: 'prompt'|'command', name, description, aliases, whenToUse, getPromptForCommand(args, context) -> ContentBlockParam[] }`. Loaded from multiple sources: (1) src/skills/bundled/ — compiled-in skills registered via `registerBundledSkill()` at startup, (2) skills directory on disk — parsed from markdown with frontmatter via loadSkillsDir.ts (aliases, effort, allowed tools, model, hooks, context mode), (3) MCP skills — discovered via `fetchMcpSkillsForClient` from connected MCP servers using mcpSkillBuilders.ts registry pattern, (4) plugins. SkillTool (invoked as `/skillname`) resolves a Command and calls `getPromptForCommand()` to produce a prompt block injected into the message stream. Skills can set `userInvocable: false` to hide from slash-command listing. Skill discovery is tracked in a Set for telemetry.

---

## Key Files

- `src/entrypoints/cli.tsx`
- `src/main.tsx`
- `src/Tool.ts`
- `src/tools.ts`
- `src/QueryEngine.ts`
- `src/query.ts`
- `src/tools/AgentTool/AgentTool.tsx`
- `src/tools/AgentTool/runAgent.ts`
- `src/tools/AgentTool/agentToolUtils.ts`
- `src/tools/MCPTool/MCPTool.ts`
- `src/tools/SkillTool/SkillTool.ts`
- `src/services/mcp/client.ts`
- `src/memdir/memdir.ts`
- `src/skills/loadSkillsDir.ts`
- `src/skills/mcpSkillBuilders.ts`
- `src/coordinator/coordinatorMode.ts`
- `src/state/AppState.tsx`
- `src/context.ts`
- `src/tools/AgentTool/forkSubagent.ts`

---

## Patterns to Reuse

- ToolDef interface + buildTool() factory — consistent shape for every tool with description(), prompt(), call(), checkPermissions(), renderToolUseMessage, renderToolResultMessage
- Async generator pattern for streaming (QueryEngine.submitMessage yields SDKMessage events) — enables progress, partial results, and cancellation
- Feature flag DCE: feature('FEATURE_NAME') from bun:bundle gates imports; conditional requires inside IIFEs or top-level consts eliminate unused code at build time
- Permission context as composable filter layer (ToolPermissionContext with deny/allow rules) — tools filtered at assembly time AND at call time
- Lazy registration leaf module pattern (mcpSkillBuilders.ts): write-once registry of factory functions, imported by both the registering module and dependent modules, breaking import cycles without circular deps
- ToolUseContext as dependency injection bundle — passes cwd, abort, appState, mcpClients, hooks, notification handlers to every tool call
- MCP SDK integration: Client.listTools() -> generate Tool instances dynamically; passthrough input schema because server owns the schema
- Coordinator mode: supervisor Agent with TEAM_CREATE/DELETE/SEND_MESSAGE tools; workers are full QueryEngine sessions; task-notification XML delivered as user-role messages between coordinator turns
- Bundled skills as file extraction on first invocation (extractBundledSkillFiles) — base dir injected into prompt for model to Read/Grep on demand
- AssembleToolPool for deduplication: built-in tools win on name conflict, MCP tools appended, sorted for prompt-cache stability

---

## Patterns to Avoid

- Lazy require() everywhere to break circular deps — causes type-safety issues and makes refactoring risky. Better: use interfaces at boundaries, lazy imports only where truly needed.
- Very large main.tsx (150+ imports, hundreds of lines) — hard to test and understand. Consider splitting into a module registry / initialization orchestrator with clear phases.
- process.env gates for conditional tool inclusion (process.env.USER_TYPE === 'ant') — mixes production logic with build config. Feature flags via feature() are cleaner.
- TEAMMEM and other feature-flag-gated entire subsystems with null guards — adds branching noise throughout the codebase. Consider feature-gating at the assembly level instead.
- Circular dependency dance: lazy require(), lazySchema(), leaf modules, getXyzUtils() lazy getters — signals that import graph needs architectural restructuring.

---

## Key Insights

Claude Code is a sophisticated, production-grade multi-agent orchestration CLI. Key lessons for Logos Agent: (1) The agent loop is fundamentally an async generator over SDKMessage events — clean separation between stateful session (QueryEngine) and stateless streaming (query.ts). (2) MCP is the primary extensibility mechanism for tools; MCP SDK's Client.listTools() + dynamic ToolDef generation means every MCP server is a plugin. (3) Coordinator mode demonstrates that multi-agent can be layered on top of the same QueryEngine without a fundamentally different runtime — supervisor + worker pattern via task notifications as user-role messages. (4) Memory is not RAG but structured file parsing with frontmatter directives (whenToAccess, trusting level) — simpler than vector search, good enough for project-level context. (5) Skills are commands whose getPromptForCommand() is called at invocation time, making them lazy prompt generators rather than pre-loaded knowledge — avoids sending unused skill content. (6) Tool permission system is a filter layer applied both at tool pool assembly time (deny rules per server) and at call time (canUseTool with forceDecision), enabling both blanket denials and per-call overrides. (7) The codebase is heavily optimized for startup performance via fast-path dispatch in cli.tsx and lazy dynamic imports — relevant if Logos Agent targets CLI usage where cold-start latency matters.

---

*Generated for Logos Agent Architecture Study*