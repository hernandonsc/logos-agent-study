# Hermes Agent - Deep Analysis

> **Language:** Python/TS  
> **Focus:** Memory layers, skills auto-improvement, web UI, scheduler  
> **Repository:** hermes-agent

---

## Overview

Hermes Agent is a self-improving AI agent by Nous Research that runs the full agent loop (model + tools) with multi-platform messaging gateway, persistent memory, auto-improving skills, and cron scheduling. Users interact via CLI, TUI (Ink/React terminal), web dashboard (PTY bridge), Electron desktop app, or messaging platforms (Telegram, Discord, Slack, etc.). Built-in learning loop: agent creates skills from experience, curator auto-archives stale ones, memory nudges agent to persist knowledge, session search enables cross-session recall.

---

## Architecture

Layered modular architecture: Python core (agent/, tools/, cron/, gateway/) + TypeScript UIs (ui-tui/Ink React, web dashboard, Electron desktop). Core patterns: singleton registry for tools, ABC-based provider abstraction for memory, plugin system with lifecycle hooks, toolsets-based capability grouping, SQLite WAL/FTS5 for session persistence, profile-isolated HERMES_HOME via env var override.

---

## Agent Loop

User message enters run_conversation() in agent/conversation_loop.py. System prompt is restored from SQLite cache or built fresh (prompt_builder.py assembles identity + skills index + context files + memory). The loop: (1) append user message, (2) call model API with messages + tool schemas, (3) if no tool_calls: return content, (4) if tool_calls: validate names, repair corrupted args, execute via registry.dispatch() (sync handlers directly, async bridged via per-thread event loop in model_tools.py), append tool results as role=tool messages, repeat until no tool_calls or max_iterations/budget exhausted. Budget grace call, interrupt checking, iteration refunds for execute_code, stream truncation recovery, fallback rotation on API errors — all layered in. After loop: post-turn hooks (memory sync, curator trigger, session persist).

---

## Tool System

Two-step tool registration: (1) Each tools/*.py file calls registry.register() at module level with name, toolset, JSON schema, handler lambda, check_fn, requires_env. (2) toolsets.py bundles named tools into capability groups. model_tools.py triggers auto-discovery via importlib, then exposes get_tool_definitions() (returns OpenAI-format schemas filtered by check_fn availability) and handle_function_call() (dispatches to handler). All handlers must return JSON string. Dynamic schema overrides callable lets delegate_task description reflect runtime delegation config. Async handlers bridged via per-thread persistent event loops. Tool shadowing rejected unless override=True (plugin opt-in). MCP tools plug in via mcp_tool.py with notifications/tools/list_changed refresh.

---

## Memory System

Two-layer memory system: (1) Hot layer: SQLite-backed FTS5 session store (hermes_state.py) persists full message history per session with compression-triggered session splitting. (2) Cold/persistent layer: MemoryManager orchestrates pluggable providers via MemoryProvider ABC. Built-in provider uses MEMORY.md + USER.md files under get_hermes_home()/memories/, frozen-snapshot injected into system prompt at session start (refreshes on new session, never mid-session to preserve prefix cache). Mid-session writes go straight to disk but do NOT update in-memory system prompt. LLM summarization for cross-session recall. Multiple external providers supported (honcho, mem0, etc.) via plugins/ directory with same ABC interface.

---

## Skill System

Skills are directories under ~/.hermes/skills/ with SKILL.md (YAML frontmatter + markdown body). Frontmatter fields: name (<=64 chars), description (<=60 chars), version, platforms gating, prerequisites, metadata/hermes tags/category. Loading: skill_commands.py scans skills dirs at startup, injects as slash commands; skills_tool.py provides skills_list (metadata only, token-efficient) and skill_view (full content on demand) as tool calls; prompt_builder.py builds skills index in system prompt with environment/platform filtering. Curator: background forked subagent reviews agent-created skills weekly, auto-transitions states (active -> stale -> archived) based on inactivity, never deletes. Optional-skills ship in repo but are NOT loaded by default; installed explicitly via hub adapter.

---

## Key Files

- `repos/hermes-agent/run_agent.py`
- `repos/hermes-agent/agent/conversation_loop.py`
- `repos/hermes-agent/model_tools.py`
- `repos/hermes-agent/tools/registry.py`
- `repos/hermes-agent/toolsets.py`
- `repos/hermes-agent/agent/memory_manager.py`
- `repos/hermes-agent/agent/memory_provider.py`
- `repos/hermes-agent/agent/curator.py`
- `repos/hermes-agent/tools/skills_tool.py`
- `repos/hermes-agent/agent/skill_utils.py`
- `repos/hermes-agent/cron/scheduler.py`
- `repos/hermes-agent/cron/jobs.py`
- `repos/hermes-agent/hermes_state.py`
- `repos/hermes-agent/gateway/run.py`
- `repos/hermes-agent/agent/prompt_builder.py`
- `repos/hermes-agent/tools/memory_tool.py`
- `repos/hermes-agent/tools/delegate_tool.py`
- `repos/hermes-agent/tui_gateway/server.py`
- `repos/hermes-agent/agent/context_compressor.py`

---

## Patterns to Reuse

- Tool self-registration at module import time via registry.register() — eliminates manual import maintenance
- Auto-discovery via AST inspection: tools/registry.py scans tools/*.py for registry.register() calls and imports only those
- ToolRegistry singleton with RLock + generation counter for thread-safe mutation and cache invalidation
- 30-second TTL cache on check_fn (tool availability probes) with explicit invalidation API
- Async bridging: per-thread persistent event loops for worker threads, shared persistent loop for main thread, disposable loops for nested async contexts — avoids 'Event loop is closed' errors
- MemoryProvider ABC with sync_turn/prefetch/shutdown lifecycle — clean plugin boundary for memory backends
- Frozen snapshot pattern for memory: system prompt built once per session, mid-session writes persist to disk but do NOT update in-memory prompt (preserves prefix cache)
- Toolset-based capability grouping in toolsets.py — single source of truth for platform capability bundles
- Curator background review: forked subagent runs skill maintenance on idle, auto-archives stale skills without deleting, pinned skills exempt
- Session DB with WAL mode + FTS5 + graceful DELETE fallback for NFS/SMB incompatibility
- Profile isolation via HERMES_HOME env var set before any module import, all paths via get_hermes_home()
- Threat-pattern scanning as shared library (tools/threat_patterns.py) used by context files, memory, and tool results — single source of truth for injection patterns
- Cron job hardening: file lock prevents duplicate ticks, 3-minute hard interrupt on cron sessions, catchup/grace windows, script stdout injection into prompt

---

## Patterns to Avoid

- Monolithic ~12k LOC run_agent.py and ~11k LOC cli.py — hard to navigate, test, and modify safely
- Process-global mutable state (e.g. _tool_loop, _skill_commands dicts) instead of instance-scoped or context-var-scoped state
- Plugin discovery as side effect of importing model_tools.py — discovery timing is implicit and fragile
- hermes_cli/plugins.py global singleton — hard to test isolation, easy to get stale state
- Large enum/status-code constants with no formal schema — magic numbers scattered in conditional chains
- Deep attribute access on agent object (agent._xxx) — no clear public API boundary between internal and external
- HERMES_HOME path hardcoding via Path.home() in some files despite get_hermes_home() being the canonical API
- Schema descriptions with hardcoded cross-tool references that can hallucinate when the referenced tool is disabled

---

## Key Insights

Hermes Agent is a production-grade, 17k-test, multi-platform AI agent framework that runs on $5 VPS to GPU clusters. The most important architectural lesson for Logos Agent: the tool registry pattern (self-registering modules + AST-based auto-discovery) is the right foundation — it scales to 70+ tools without manual wiring. The second most important lesson: frozen snapshot + disk-persistence for memory preserves prompt caching while keeping state durable. The third: the Curator pattern (forked background subagent for self-improvement) proves that self-modifying agents are viable if you isolate the review loop from the main conversation. For Logos Agent, adopt: (1) Registry + auto-discovery for all extensibility (tools, skills, memory providers, model providers). (2) ABC-based plugin system with explicit lifecycle methods. (3) Profile-isolated storage via env var + get_config_dir() pattern. (4) Per-thread async loops for tool handlers. (5) Curator-inspired background loop for skill auto-improvement. (6) FTS5 session store for cross-session recall. Avoid: monolithic single-file classes, process globals instead of contextvars, implicit discovery timing.

---

*Generated for Logos Agent Architecture Study*