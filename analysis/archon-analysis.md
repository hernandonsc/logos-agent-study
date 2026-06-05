# Archon - Deep Analysis

> **Language:** TypeScript  
> **Focus:** Harness builder, YAML workflows, deterministic execution  
> **Repository:** archon

---

## Overview

Remote AI coding agent platform: controls Claude Code SDK, Codex SDK, Pi, and OpenCode AI assistants from Slack, Telegram, GitHub, Discord, web, and CLI. Orchestrator agent routes messages to AI or deterministic handlers. Workflow engine executes DAG-based YAML workflows in isolated git worktrees. Multi-provider via IAgentProvider interface. TypeScript monorepo with Bun workspaces, Zod schemas, and strict package boundaries. Binary builds embed bundled workflows, commands, skills, and DB schema at compile time.

---

## Architecture

Layered provider abstraction (IAgentProvider), monorepo with strict package boundaries, DAG-based workflow engine, dependency injection via WorkflowDeps, singleton lazy loggers for testability, Zod-first schema development, platform adapter pattern for multi-channel delivery.

---

## Agent Loop

1. Message received via IPlatformAdapter (web SSE, Slack, Telegram, GitHub, Discord, CLI). 2. Orchestrator (`orchestrator-agent.ts:handleMessage`) gets/creates conversation from DB, inherits thread context. 3. Deterministic slash commands (`/help`, `/status`, `/workflow`, etc.) handled immediately — no AI involved. 4. Natural-language approval routing: if a workflow is paused in this conversation, any non-slash message is treated as an approval response. 5. For AI routing: loads all codebases + discovers all workflows (bundled + global + repo-level), builds full prompt with workflow context and recent results. 6. Session resumed or created (immutable transition with parent linkage). 7. Sends to IAgentProvider via `sendQuery()` async generator. 8. In streaming mode: chunks streamed to platform immediately; prefix detection (`/invoke-workflow`, `/register-project`) stops streaming and accumulates full command before dispatch. 9. In batch mode: all chunks accumulated, tool indicators filtered, response summarized before sending. 10. After AI response: command parsed from text (`parseOrchestratorCommands`), dispatch to `dispatchOrchestratorWorkflow` which resolves isolation (worktree), checks resume candidacy, and calls `executeWorkflow`. 11. Workflow executor (`executor.ts`) runs DAG nodes; concurrent independent nodes via `Promise.allSettled`; each node calls `provider.sendQuery()` with nodeConfig, node outputs stored as `$nodeId.output` variables.

---

## Tool System

IAgentProvider.sendQuery() async generator yields typed MessageChunk discriminated union: assistant, system, thinking, result (with sessionId, tokens, cost, structuredOutput, isError), tool, tool_result, workflow_dispatch, rate_limit. NativeTool interface: `{ name, description, inputSchema (canonical JSON Schema object), handler: (input) => Promise<string> }`. NativeTool crosses the boundary as data; providers wrap in their native tool format (Claude: createSdkMcpServer from SDK; Pi: customTools; Codex/OpenCode: not supported). In-process tools are gated on `nativeTools` capability. Provider registry tracks capabilities (sessionResume, mcp, hooks, skills, agents, toolRestrictions, structuredOutput, envInjection, costControl, effortControl, thinkingControl, fallbackModel, sandbox, nativeTools). Per-node tool restrictions via `allowed_tools` / `denied_tools` arrays (Claude only). MCP server config files loaded at node execution time via loadMcpConfig with env-var expansion ($VAR/${VAR}) — names parsed from config to distinguish workflow-configured failures from user-plugin failures.

---

## Memory System

SQLite (default) or PostgreSQL (via DATABASE_URL). 16 tables: conversations, messages (JSONB), sessions (immutable with parent linkage for audit trail), workflow_runs, workflow_events (step-level log), workflow_node_sessions (per-node provider session IDs persisted across re-runs, keyed by workflow+node+scope+provider), codebases (with JSONB commands field), codebase_env_vars, isolation_environments, users, user_identities, user_github_tokens (AES-256-GCM encrypted), better_auth tables (Postgres-only). IWorkflowStore is the DB abstraction interface; core implements `createWorkflowStore()` to bridge DB to this interface. Session transitions are immutable (create new, don't update) with explicit TransitionTrigger reasons (first-message, plan-to-execute, reset-requested, etc.) and parent_session_id linkage.

---

## Skill System

Skills are markdown files (SKILL.md + subdirectories for guides, references, examples) loaded by the AI provider's native skill discovery. Archon ships two bundled skills: `archon` (broad authoring/setup/run guidance, 23 files) and `manage-run` (focused run-management, 2 files). Bundled skills are embedded in the binary at compile time via static string imports with `{ type: 'text' }` — no filesystem access needed at runtime. Installation writes to both `.claude/skills/<name>/` (Claude Code path) and `.agents/skills/<name>/` (Codex path). Workflow nodes can declare `skills: [list]` for per-node skill preloading (Claude only), and nodes can also use inline sub-agent definitions (`agents:` key with kebab-case agent IDs, each with prompt/description/model/tools/disallowedTools/skills/maxTurns). `settingSources` in config controls whether project-level and/or user-level skill directories are loaded. Skills are purely instructional (markdown) — no executable skill logic; the AI agent reads them as system-prompt context. Pi and Codex support skills via their own discovery mechanisms (Pi extensions, Codex filesystem discovery).

---

## Key Files

- `packages/providers/src/types.ts`
- `packages/providers/src/registry.ts`
- `packages/providers/src/claude/native-tools.ts`
- `packages/providers/src/claude/provider.ts`
- `packages/core/src/orchestrator/orchestrator-agent.ts`
- `packages/core/src/orchestrator/manage-run-tool.ts`
- `packages/core/src/orchestrator/prompt-builder.ts`
- `packages/workflows/src/executor.ts`
- `packages/workflows/src/dag-executor.ts`
- `packages/workflows/src/loader.ts`
- `packages/workflows/src/router.ts`
- `packages/workflows/src/deps.ts`
- `packages/workflows/src/store.ts`
- `packages/workflows/src/schemas/dag-node.ts`
- `packages/workflows/src/schemas/workflow.ts`
- `packages/workflows/src/executor-shared.ts`
- `packages/core/src/db/sessions.ts`
- `packages/core/src/workflows/store-adapter.ts`
- `packages/core/src/state/session-transitions.ts`
- `packages/cli/src/bundled-skill.ts`
- `packages/cli/src/commands/skill.ts`
- `packages/workflows/src/defaults/bundled-defaults.ts`
- `packages/workflows/src/event-emitter.ts`
- `packages/workflows/src/utils/variable-substitution.ts`
- `packages/providers/src/mcp/config.ts`

---

## Patterns to Reuse

- IAgentProvider interface with AsyncGenerator<MessageChunk> for provider abstraction — cleanest streaming AI contract
- Provider registry (ProviderRegistration with factory, capabilities, builtIn flag) for pluggable AI backends
- NativeTool as pure data crossing the process boundary + per-provider MCP server wrapping (manage_run injection pattern)
- DAG workflow engine: YAML loader → schema validation → topological sort → concurrent layer execution via Promise.allSettled
- Immutable session state machine with parent linkage and explicit TransitionTrigger reasons for audit trail
- Lazy logger singletons (cachedLog pattern) for testability without module pollution
- Bundled defaults embedded at compile time via static string imports with { type: 'text' }
- Variable substitution language: $nodeId.output, $WORKFLOW_ID, $BASE_BRANCH, $LOOP_USER_INPUT, $ARGUMENTS, $DOCS_DIR — minimal but expressive
- WorkflowDeps structural typing for dependency injection (no adapter classes needed — callers satisfy by existing)
- Error classification (FATAL vs TRANSIENT) pattern-based and shared, not duplicated
- Streaming command detection: prefix-scan then full-command object with conservative stop conditions for quoted/unquoted params
- Natural-language approval routing: any non-slash message during a paused workflow is treated as approval input
- settingSources config for per-workflow control of which Claude Code resources load (CLAUDE.md, skills, commands, agents, hooks)
- Warn-and-drop for optional field validation (parseOptionalField safeParse pattern) so one bad field doesn't abort the whole pass
- CRITICAL: No autonomous lifecycle mutation across process boundaries — surface ambiguous states to users, never silently kill another's work

---

## Patterns to Avoid

- Tight coupling between orchestrator and platform infrastructure (Archon has worktree-initialization in the orchestrator that is being slowly extracted to operations/)
- Storing non-terminal workflow state in-memory (orphaned process problem — Archon surfaces ambiguity to users rather than guessing)
- Using `any` types without explicit justification (project-wide zero-tolerance)
- Monolithic packages that mix transport, policy, and storage (Archon avoids this by design but it requires discipline)
- Running all tests in one process (Bun mock.module is process-global and irreversible — CI enforces per-package isolation)

---

## Key Insights

Key architectural insights: (1) The `IAgentProvider` interface with `AsyncGenerator<MessageChunk>` is the cleanest possible abstraction for streaming AI — every provider (Claude, Codex, Pi, OpenCode) is interchangeable. (2) Native tools cross the process boundary as pure data (`NativeTool` = `{name, description, inputSchema, handler}`) and get wrapped in an MCP server per provider; this is how Archon injects `manage_run` into Claude/Pi sessions without coupling providers to core. (3) The provider registry pattern (`ProviderRegistration`) means adding a new provider is a single file plus one registration call — zero changes to the orchestrator or executor. (4) Workflows are data (YAML) not code — the engine is purely interpretive, making workflows testable and versionable. (5) Variable substitution (`$nodeId.output`, `$WORKFLOW_ID`, `$BASE_BRANCH`, `$LOOP_USER_INPUT`) is a minimal but powerful orchestration language — no custom DSL needed. (6) The orchestrator deliberately uses streaming text parsing (prefix/full-command detection) to intercept AI slash commands, avoiding a separate model round-trip for workflow dispatch. (7) Lazy logger singletons (`cachedLog`) allow test mocks to intercept without module reload issues. (8) Immutable session transitions with parent linkage create a full audit trail for session history. (9) Bundled defaults embedded at compile time (`bundled-defaults.generated.ts`) mean binary distributions are self-contained. (10) The `WorkflowDeps` injection type is pure structural typing — callers satisfy it by existing, no adapter classes needed. (11) Approval gates with natural-language routing mean users can approve paused workflows by just typing — no explicit `/workflow approve` command needed. (12) Per-node `persist_session` for cross-run provider session continuity is opt-in and scope-keyed, preventing cross-conversation contamination. (13) MCP server names are loaded from config at node execution time (not workflow load time), and Archon distinguishes workflow-configured failures from user-plugin failures by checking which servers the node declares. (14) Error classification (FATAL vs TRANSIENT) is pattern-based and shared between executor and CLI, ensuring consistent retry behavior everywhere. (15) The `settingSources` config (`['project']` vs `['project', 'user']`) controls exactly which Claude Code resources (CLAUDE.md, skills, commands, agents, hooks) load per workflow.

---

*Generated for Logos Agent Architecture Study*