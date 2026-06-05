# OpenClaw - Deep Analysis

> **Language:** TypeScript  
> **Focus:** Multi-channel (20+ platforms), voice, local-first  
> **Repository:** openclaw

---

## Overview

OpenClaw is a personal AI assistant gateway that runs locally on your own devices, connecting 20+ messaging channels (WhatsApp, Telegram, Slack, Discord, Signal, iMessage, Matrix, etc.) to AI backends (OpenAI Codex, Anthropic, local models). It is a Node.js/TypeScript ESM application with a strict plugin architecture, local-first storage (SQLite), and a structured Agent Client Protocol (ACP) as the core orchestration layer. Users interact via CLI (`openclaw agent --message`) or any connected messaging channel; the gateway routes inbound messages to isolated agent sessions with configurable sandboxes, skills, and tool policies.

---

## Architecture

Plugin-based architecture with five clean separation boundaries: (1) Core `src/` owns generic loop, config, routing, infra — no bundled ids or policies. (2) Plugin SDK `openclaw/plugin-sdk/*` is the ONLY public extension API surface for plugins. (3) Channels in `src/channels/` and `extensions/*/` are transport-only (render, enforce limits, map callbacks) — no product policy. (4) Providers in `extensions/*/` own auth/catalog/runtime hooks. (5) Skills published via ClawHub, not bundled in core. The ACP (`src/acp/`) is the core protocol: it owns session lifecycle, turn execution, event streaming, and failover. TypeScript strict, ESM, discriminated unions for state, SQLite via Kysely for persistence, no JSON/flat-file runtime state.

---

## Agent Loop

The agent loop spans two layers: the ACP control plane (`AcpSessionManager`) and the agent command layer (`agentCommand`). Entry: user message via CLI or channel ingress. `agentCommand()` resolves session key, loads config, agent ID, workspace dir, skill snapshot. It calls `acpManager.runTurn({ sessionKey, text, mode: 'prompt' })`. ACP manager selects backend (primary + fallbacks), initializes/resumes session via `runtime.ensureSession()`, calls `runtime.runTurn()`. Backend streams events: `text_delta`, `tool_call`, `done`. For each tool call, executor ref (`kind: core|plugin|channel|mcp`) routes to the right handler. Results feed back into the model. On completion, final text is accumulated and delivered to the originating channel. Concurrent turns are queued per session via `SessionActorQueue`. Backend failover loops over candidate backends with retry logic. Hot paths pre-compute provider ID, model ref, channel ID.

---

## Tool System

Descriptor-driven, availability-expression planning. `ToolDescriptor` declares: name, description, inputSchema, owner (core/plugin/channel/mcp), executor ref, availability expression (auth/config/env/plugin-enabled/context), and annotations. `buildToolPlan()` sorts descriptors, evaluates `ToolAvailabilityContext` (auth providers, config, env, plugin IDs), splits into visible/hidden with diagnostics. Discriminated unions for executor refs enable routing without instanceof checks. Tool policy pipeline: sandbox profile, provider, sender, group, sub-agent, allow/deny filters. `beforeToolCall` hooks fire for logging/approval. MCP tools are materialized via `agent-bundle-mcp-runtime.ts` (session-scoped MCP runtime manager, catalog loader, transport lifecycle). `formatToolExecutorRef()` renders compact diagnostic labels. Hidden tools carry diagnostics explaining unavailability.

---

## Memory System

Memory is a special plugin slot (one active at a time). `memory-host-sdk` package provides canonical embedding/query interface; LanceDB is one backend option. For local-first, workspace `MEMORY.md` seeds agent context. `root-memory-files.ts` handles canonical vs legacy (`memory.md`) paths and migration. `memory-core-engine-runtime.ts` orchestrates embedding, storage, and querying. Separate from SQLite state stores: `state/openclaw.sqlite` for global runtime/plugin KV, `agents/<agentId>/agent/openclaw-agent.sqlite` for agent-scoped state. Skills have their own snapshot cache keyed by workspace + config fingerprint SHA256.

---

## Skill System

Skills are Markdown files with YAML frontmatter defining metadata, invocation policy, and install specs. Loading discovers from: (1) bundled `skills/` in the package, (2) workspace `~/.openclaw/workspace/skills/<name>/`, (3) plugin skill dirs. `resolveBundledSkillsDir()` supports npm/dev and bun --compile layouts. `parseFrontmatter()` extracts metadata. Skill eligibility driven by `skillFilter` (agent-level config) and `SkillEligibilityContext` (platform/bin/env checks). `buildWorkspaceSkillSnapshot()` caches by workspaceDir + config fingerprint SHA256. Skills formatted for model prompt using XML-style `<available_skills>` tags. Workspace skill file changes trigger refresh via `ensureSkillsWatcher()`. Injected workspace files: `AGENTS.md`, `SOUL.md`, `TOOLS.md`.

---

## Key Files

- `src/acp/control-plane/manager.core.ts`
- `src/acp/control-plane/manager.turn-runner.ts`
- `src/acp/control-plane/manager.turn-stream.ts`
- `src/agents/agent-command.ts`
- `src/agents/agent-tools.ts`
- `src/tools/types.ts`
- `src/tools/planner.ts`
- `src/tools/availability.ts`
- `src/skills/types.ts`
- `src/skills/loading/skill-contract.ts`
- `src/skills/runtime/session-snapshot.ts`
- `src/skills/loading/workspace.ts`
- `src/memory/root-memory-files.ts`
- `src/memory-host-sdk/engine-storage.ts`
- `src/agents/sessions/agent-session-runtime.ts`
- `src/agents/agent-bundle-mcp-runtime.ts`

---

## Patterns to Reuse

- Discriminated unions for executor refs (kind: core|plugin|channel|mcp) — enables exhaustive routing without instanceof
- Descriptor-driven tool system: declare tools as data, evaluate availability at runtime, split visible/hidden in planner
- Availability expressions (allOf/anyOf/atomic signals) — clean composition of auth/config/env/plugin conditions
- Plugin SDK boundary: `openclaw/plugin-sdk/*` as the ONLY public extension API, core stays plugin-agnostic
- Feature directory structure: one directory per domain (agents/, acp/, tools/, skills/, memory/)
- Process-wide singleton facade (`getAcpSessionManager()`) with test reset hooks (`__testing`)
- Config fingerprinting for cache invalidation (SHA256 of stable-stringified config)
- Backend failover loop: try primary, then fallbacks, each with attempt retry, close previous handle before next
- Session-scoped MCP runtime: per-session Client + transport + catalog, idle TTL sweep, failure cooldown
- Skill snapshot with in-process LRU cache (Map with eviction at max size)
- Channel transport-only constraint: channels render/encode/decode but do not own product policy
- Workspace canonical path resolution: tilde expansion, home dir normalization, path compaction for token savings
- Memory plugin slot pattern: one active at a time, SDK facade for storage/embedding/query abstraction
- Structured AGENTS.md with scoped subtree rules, telegraph-style inheritance

---

## Patterns to Avoid

- Plugin code in `src/**` core — must use only public SDK barrels; plugins must live in `extensions/`
- Runtime state in JSON/JSONL/flat files — SQLite only (state/openclaw.sqlite or per-agent sqlite)
- Silent compat/compatibility shims for old config shapes — doctor migration only, runtime reads canonical shape
- Fallback chains for missing state — prefer delete/drop over read-through fallback
- Hot-path freshness polling (stat/realpath/JSON reread) — reuse current snapshots, install records, lookup tables
- Process-wide mutable global state without test reset hooks
- Importing plugin internals in core/tests — must use public barrels or SDK facade
- Hard-coding provider names/ids in core — generic seams only, owner plugins own specifics
- Wide result objects with optional fields that callers must keep in sync — discriminated unions make impossible states unrepresentable

---

## Key Insights

OpenClaw demonstrates that a scalable agent architecture does not need a monolithic orchestrator — the ACP control plane is ~300 lines of orchestration code that delegates to pluggable runtimes (the backends), keeping the core thin. The tool system is the most reusable pattern: descriptors-as-data with availability expressions are more maintainable than hardcoded if/else chains. Skills-as-markdown-files with frontmatter is a pragmatic skill system — no database, just file discovery and caching. The memory system separates the SDK interface from the storage backend, allowing LanceDB or other backends to be swapped. The SQLite-first state policy (`state/openclaw.sqlite`, per-agent sqlite) prevents the JSON sprawl that plagues agent frameworks. The ACP protocol version is explicit — protocol changes are additive first, breaking changes need versioning. The session actor queue pattern (one concurrent turn per session, subsequent turns queued) is a clean concurrency primitive. Workspace skill path compaction (replacing home dir with ~) saves ~5-6 tokens per skill path, meaningful at scale. For Logos Agent: build a thin ACP-equivalent control plane, a descriptor-driven tool registry, a skills-as-files system, and a clear SDK boundary from day one.

---

*Generated for Logos Agent Architecture Study*