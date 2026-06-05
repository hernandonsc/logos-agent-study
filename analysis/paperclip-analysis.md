# Paperclip - Deep Analysis

> **Language:** TypeScript  
> **Focus:** Governance, tickets, heartbeats, multi-company orchestration  
> **Repository:** paperclip

---

## Overview

Paperclip is an open-source AI agent orchestration platform that models companies — with org charts, budgets, goals, governance, ticketing, and multi-agent coordination — as a control plane. A single Node.js deployment runs unlimited isolated companies. Agents (Claude Code, Codex, Cursor, OpenClaw, etc.) are plugged in via adapter modules; the platform drives them in discrete heartbeat execution windows, each producing an auditable run log, cost record, and issue comment. Governance features include approval gates, execution policies with review stages, and budget hard-stops. The plugin system allows extending the control plane with out-of-process workers that contribute tools, events, jobs, and UI slots.

---

## Architecture

Monorepo (pnpm workspaces): server (Express REST API), ui (React+Vite), packages/db (Drizzle ORM + PGlite dev / PostgreSQL prod), packages/shared (types/constants/validators), packages/adapters (per-agent-type implementations: claude-local, codex-local, etc.), packages/adapter-utils (session management, env resolution, skill sync, workspace restore merge), packages/plugins (plugin-sdk, plugin worker system, plugin registry), packages/mcp-server (stdio MCP server exposing Paperclip tools), packages/skills-catalog (generated catalog JSON from bundled skill definitions). Company-scoped isolation is the fundamental data boundary. Plugin workers run as isolated child processes communicating via newline-delimited JSON-RPC 2.0 over stdio.

---

## Agent Loop

Heartbeat-driven execution loop: (1) cron/schedule/approval triggers create heartbeatRun + wakeupRequest rows in DB; (2) heartbeat service polls DB, acquires agent-start lock, checks budget/approval gates; (3) workspace realized (git worktree or project workspace), skills materialized, PAPERCLIP_* env vars injected; (4) adapter.execute() called with runId, agent config, runtime, context snapshot containing issue context, wake payload, task markdown, and skill keys; (5) adapter streams stdout/stderr into file-based RunLogStore; (6) adapter returns AdapterExecutionResult with stopReason, usage, resultJson; (7) server persists cost events, work products, comments, continuation summary; (8) on success, handleSuccessfulRunHandoff promotes next issue; on transient failure, schedules bounded retry with jitter; on max-turns, schedules continuation retry. Recovery service independently monitors stranded runs, stale active runs, and orphaned issues, issuing wakeups to recover.

---

## Tool System

Tool registration is adapter-type-specific: each adapter module exports an execute() function that receives a standardized AdapterExecutionContext (runId, agent, runtime, config, context snapshot, runtimeCommandSpec, executionTransport, callbacks for onLog/onMeta/onSpawn). The server's adapter registry maps adapter types to their modules and exposes getServerAdapter(), findServerAdapter(), listServerAdapters(). The MCP server (packages/mcp-server) runs as a stdio process and exposes Paperclip API actions as MCP tools, each defined with a Zod schema and routing to a PaperclipApiClient. Tools include: list_issues, checkout_issue, update_issue, create_issue, add_issue_comment, upsert_document, create_approval, link_approval, ask_user_questions, suggest_tasks, request_confirmation. Plugins contribute tools via PluginToolDeclaration in their manifest; the host's plugin-tool-registry and plugin-tool-dispatcher handle validation and routing. Tool execution context carries scope (companyId, actorType, actorId, issueId, heartbeatRunId) for authorization checks. All tool parameters are validated against Zod schemas before execution.

---

## Memory System

Multi-layer: (1) DB rows — heartbeatRuns, agentRuntimeState, agentTaskSessions, issueDocuments, issueWorkProducts carry full structured state; (2) file-based RunLogStore — streaming log chunks appended per run, finalized with SHA256 on completion; (3) continuation summary documents — IssueDocuments with a special key summarizing previous sessions, avoiding re-sending full thread history; (4) adapter session codecs — compact binary state blobs stored per agent-task-session, enabling resumable agent state across heartbeats; (5) skill sync state — materialized skills tracked in filesystem with lock owner to prevent races; (6) execution workspace metadata — git refs, worktree paths, service states persisted per workspace.

---

## Skill System

Skills are structured markdown documents (SKILL.md files) with YAML front matter declaring name, description, category, trust level, required roles, and dependencies. The skills-catalog package ships a generated catalog.json listing all bundled skills with file inventories and content hashes. Skills come in two kinds: "bundled" (ship with the platform) and "optional" (company-installed). Trust levels are "markdown_only", "assets", or "scripts_executables". Company skills are installed via the company-skills service: the server copies skill files to the agent runtime directory, tracks file inventory (path, kind, size, sha256), and injects skill keys into PAPERCLIP_SKILL_SYNC_DESIRED in the adapter config. The adapter's listSkills/syncSkills callbacks materialize skills to disk. Skills can be referenced in issue text via @-mentions that are detected server-side (extractSkillMentionIds), looked up, and converted to env var entries.

---

## Key Files

- `server/src/services/heartbeat.ts`
- `server/src/services/run-log-store.ts`
- `server/src/services/recovery/service.ts`
- `server/src/services/issues.ts`
- `server/src/services/agents.ts`
- `server/src/services/company-skills.ts`
- `server/src/services/skills-catalog.ts`
- `server/src/adapters/registry.ts`
- `packages/mcp-server/src/tools.ts`
- `packages/mcp-server/src/index.ts`
- `packages/plugins/sdk/src/define-plugin.ts`
- `packages/plugins/sdk/src/worker-rpc-host.ts`
- `packages/adapter-utils/src/server-utils.ts`
- `packages/adapter-utils/src/session-compaction.ts`
- `packages/adapter-utils/src/workspace-restore-merge.ts`
- `packages/adapters/claude-local/src/index.ts`
- `packages/skills-catalog/src/index.ts`
- `packages/skills-catalog/src/types.ts`
- `skills/paperclip/SKILL.md`
- `server/src/routes/issues.ts`
- `server/src/services/execution-workspaces.ts`

---

## Patterns to Reuse

- Company-scoped entity pattern: every DB entity and every API route keyed by companyId with mandatory access checks — enables true multi-tenant isolation in one deployment
- Atomic issue checkout with expected-status list: prevents double-work and race conditions
- Bounded retry schedule with jitter: delays of [2, 10, 30, 120] minutes with 25% jitter ratio prevents thundering-herd on transient failures
- Context snapshot injection: server pre-builds a context object (issue summary, wake payload JSON, task markdown, continuation summary) that the agent uses before fetching more
- Structured run log pipeline: file-based append-only log chunks with byte-range reads and finalization with SHA256 — clean separation of streaming capture from query API
- Plugin worker isolation: JSON-RPC 2.0 over stdio with capability-gated host services, capability-scoped invocation context, and manifest validation
- Skills as env var injection: skill keys in PAPERCLIP_SKILL_SYNC_DESIRED injected as env vars, enabling runtime skill loading without retraining
- Schema propagation contract: changes to schema propagate through db → shared → services → routes → UI, never skipping layers
- Recovery service as separate concern: liveness monitoring runs independently of the heartbeat loop, issuing wakeups rather than blocking the main loop
- Session compaction per adapter: ADAPTER_SESSION_MANAGEMENT table maps adapter type to compaction policy (maxRuns, maxTokens, maxAgeHours) so each adapter type gets appropriate context rotation
- Execution workspace abstraction: git worktrees + operator branches provide isolated execution contexts per run without shared state pollution

---

## Patterns to Avoid

- Hardcoded adapter imports in plugin loader (adapters are registered dynamically)
- Storing full conversation history on issues across heartbeats (use continuation summary documents instead)
- Blocking heartbeat retries without exponential backoff and jitter
- Global mutable state in adapters (must be stateless per execute() call, using session codecs for state)
- Bypassing companyId scoping on any DB query
- Using interactive permission prompts in headless agents
- Relying on the filesystem as the only access path for artifacts (always upload to issue work products via the API)

---

## Key Insights

Heartbeat context must be compact: the server sends a structured context snapshot (issue summary, wake payload JSON, task markdown, continuation summary, skill keys) that agents use before fetching more. Continuation summaries avoid re-sending full conversation history by summarizing previous work into a digest document stored on the issue. Session compaction policies differ by adapter (some like acpx_local manage context natively; others need Paperclip-driven rotation at threshold). Recovery is a first-class parallel service, not part of the heartbeat loop — it runs independently and issues wakeups. Plugins are sandboxed child processes with JSON-RPC over stdio; they declare capabilities and the host validates invocation scope. Tool definitions use Zod schemas; each tool routes to an API client method. Skills are not runtime LLMs — they are structured markdown files injected as env vars that tell agents what workflow to follow. Atomic checkout with expected-status list prevents double-work and race conditions. The multi-company pattern (every entity keyed by companyId, every query scoped) is the fundamental isolation primitive.

---

*Generated for Logos Agent Architecture Study*