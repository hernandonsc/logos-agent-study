# Pi Agent Deep-Dive Analysis

Repository: https://github.com/earendil-works/pi
Data collected: June 2026

---

## 1. Estrutura de Packages do Monorepo

```
pi/
├── packages/
│   ├── agent/           # @earendil-works/pi-agent-core
│   ├── ai/              # @earendil-works/pi-ai
│   ├── tui/             # @earendil-works/pi-tui
│   └── coding-agent/     # @earendil-works/pi-coding-agent
├── scripts/
├── .github/
└── .pi/                 # Project config
```

### Packages Principais

| Package | Purpose | Key Files |
|---------|---------|-----------|
| `@earendil-works/pi-agent-core` | Agent runtime com tool calling e state management | `agent.ts`, `agent-loop.ts`, `types.ts`, `harness/` |
| `@earendil-works/pi-ai` | API LLM unificada multi-provider | `index.ts`, `types.ts`, `models.ts`, `providers/` |
| `@earendil-works/pi-tui` | Terminal UI com renderização diferencial | `tui.ts`, `editor-component.ts`, `components/` |
| `@earendil-works/pi-coding-agent` | Coding agent CLI interativo | `cli.ts`, `main.ts`, `core/` |

---

## 2. Arquitetura do Agent Core

### 2.1 Hierarquia de Arquivos/Modules

```
packages/agent/src/
├── index.ts                    # Barrel exports
├── agent.ts                    # Classe Agent (stateful wrapper)
├── agent-loop.ts               # Loop de execucao de baixo nivel
├── types.ts                    # Tipos TypeScript
├── node.ts                     # Node-related functionality
├── proxy.ts                    # Proxy-related functionality
└── harness/
    ├── agent-harness.ts        # High-level harness (skills, templates, session)
    ├── messages.ts             # Custom message types + convertToLlm
    ├── skills.ts               # Skill loading system
    ├── system-prompt.ts        # System prompt formatting
    ├── prompt-templates.ts     # Template formatting
    ├── types.ts                # Harness type definitions
    ├── compaction/
    │   ├── compaction.ts       # Context window management
    │   ├── branch-summarization.ts
    │   └── utils.ts
    ├── session/
    │   └── session.ts          # Session state management
    ├── env/
    └── utils/
```

### 2.2 Fluxo de Execucao

```
User Input
    │
    ▼
┌─────────────────────────────────────────────────────────────┐
│ Agent.prompt() / Agent.continue()                         │
│ (packages/agent/src/agent.ts)                              │
└─────────────────────────────────────────────────────────────┘
    │
    ▼
┌─────────────────────────────────────────────────────────────┐
│ runAgentLoop() / runAgentLoopContinue()                    │
│ (packages/agent/src/agent-loop.ts)                         │
│                                                             │
│ Loop principal:                                            │
│ ┌─────────────────────────────────────────────────────┐    │
│ │ 1. Inject pending messages (steering/follow-up)     │    │
│ │ 2. streamAssistantResponse()                        │    │
│ │    └─ transformContext() → convertToLlm()          │    │
│ │    └─ streamSimple() → LLM API                     │    │
│ │ 3. Extract tool calls from assistant message        │    │
│ │ 4. executeToolCalls() (sequential ou parallel)     │    │
│ │ 5. prepareNextTurn() → update context               │    │
│ │ 6. shouldStopAfterTurn() → check exit condition    │    │
│ └─────────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────────┘
    │
    ▼
Tool Execution (if tool calls found)
    │
    ├── prepareToolCall()
    │   ├── Validate arguments (TypeBox schema)
    │   ├── beforeToolCall hook
    │   └── Block or proceed
    │
    ├── executePreparedToolCall()
    │   ├── Call tool.execute()
    │   └── Stream partial results
    │
    └── finalizeExecutedToolCall()
        └── afterToolCall hook
            └── Emit tool result to conversation

    │
    ▼
Agent Event Stream
    │
    ├── agent_start
    ├── turn_start / turn_end
    ├── message_start / message_update / message_end
    ├── tool_execution_start / update / end
    └── agent_end
```

### 2.3 Decisoes de Design Importantes

#### 2.3.1 Separacao Agent vs AgentLoop

```typescript
// Agent: stateful, high-level API
class Agent {
  private _state: MutableAgentState;
  private steeringQueue: PendingMessageQueue;
  private followUpQueue: PendingMessageQueue;
  
  async prompt(input: string | AgentMessage | AgentMessage[]): Promise<void>;
  async continue(): Promise<void>;
  steer(message: AgentMessage): void;      // Inject mid-run
  followUp(message: AgentMessage): void;  // Queue for after stop
}

// runAgentLoop: stateless, low-level
async function runAgentLoop(
  prompts: AgentMessage[],
  context: AgentContext,
  config: AgentLoopConfig,
  emit: AgentEventSink,
  signal?: AbortSignal,
  streamFn?: StreamFn,
): Promise<AgentMessage[]>
```

**Beneficio**: Testabilidade e composicao. O loop pode ser usado sem o Agent wrapper.

#### 2.3.2 Message Abstraction Layer

```typescript
// Custom messages extend via declaration merging
declare module "./types.ts" {
  interface CustomAgentMessages {
    bashExecution: BashExecutionMessage;
    custom: CustomMessage;
    branchSummary: BranchSummaryMessage;
    compactionSummary: CompactionSummaryMessage;
  }
}

type AgentMessage = Message | CustomAgentMessages[keyof CustomAgentMessages];
```

**Beneficio**: Extensibilidade sem modificar o core.

#### 2.3.3 Transformacao em Duas Etapas

```typescript
// 1. transformContext: opera em AgentMessage[]
transformContext?: (messages: AgentMessage[], signal?: AbortSignal) => Promise<AgentMessage[]>;

// 2. convertToLlm: converte para Message[] do LLM
convertToLlm: (messages: AgentMessage[]) => Message[] | Promise<Message[]>;
```

**Beneficio**: Separa preocupacoes de context management (pruning, etc.) da formatacao do LLM.

---

## 3. Sistema de Tools

### 3.1 Definicao de Tool

```typescript
// packages/agent/src/types.ts
interface AgentTool<TParameters extends TSchema = TSchema, TDetails = any> extends Tool<TParameters> {
  label: string;                          // Display name
  prepareArguments?: (args: unknown) => Static<TParameters>;  // Pre-validation transform
  execute: (
    toolCallId: string,
    params: Static<TParameters>,
    signal?: AbortSignal,
    onUpdate?: AgentToolUpdateCallback<TDetails>,
  ) => Promise<AgentToolResult<TDetails>>;
  executionMode?: ToolExecutionMode;      // "sequential" | "parallel"
}

interface AgentToolResult<T> {
  content: (TextContent | ImageContent)[];
  details: T;
  terminate?: boolean;  // Hint to stop after tool batch
}
```

### 3.2 Validacao de Argumentos

```typescript
// packages/ai/src/utils/validation.ts
// Usa TypeBox para validacao de schema em tempo de execucao
validateToolArguments(tool: AgentTool, toolCall: AgentToolCall): ValidatedArgs
```

### 3.3 Execucao de Tools

```typescript
// Execution modes:
// - "sequential": each tool waits for previous to complete
// - "parallel": preflight all, then execute concurrently

async function executeToolCallsSequential(...) {
  for (const toolCall of toolCalls) {
    await prepareToolCall(...);
    await executePreparedToolCall(...);
    await finalizeExecutedToolCall(...);
  }
}

async function executeToolCallsParallel(...) {
  // Preflight phase (sequential)
  const preparations = await Promise.all(toolCalls.map(prepareToolCall));
  
  // Execution phase (parallel for non-blocked tools)
  const results = await Promise.all(
    preparations.map(prep => executePreparedToolCall(prep))
  );
}
```

### 3.4 Hooks de Interceptacao

```typescript
// Before tool execution - can block
beforeToolCall?: (context: BeforeToolCallContext, signal?: AbortSignal) 
  => Promise<BeforeToolCallResult | undefined>

// After tool execution - can modify/override result  
afterToolCall?: (context: AfterToolCallContext, signal?: AbortSignal) 
  => Promise<AfterToolCallResult | undefined>
```

---

## 4. Sistema de TUI

### 4.1 Arquitetura de Componentes

```
packages/tui/src/
├── index.ts                    # Exports
├── tui.ts                      # Core TUI + Container + Differential rendering
├── editor-component.ts         # EditorComponent interface
├── components/
│   ├── box.ts                  # Box/border component
│   ├── editor.ts               # Default editor implementation
│   ├── input.ts                # Input field
│   ├── select-list.ts          # Selection list
│   ├── markdown.ts             # Markdown renderer
│   └── ...                     # Outros componentes
├── autocomplete.ts             # Autocomplete system
├── keybindings.ts              # Key binding manager
├── keys.ts                     # Key constants
├── terminal-image.ts           # Kitty image protocol
├── undo-stack.ts               # Undo/redo
├── word-navigation.ts          # Word-by-word navigation
├── kill-ring.ts               # Kill ring for yank
└── native-modifiers.ts        # Ctrl/Alt handling
```

### 4.2 Renderizacao Diferencial

```typescript
// Core rendering logic (tui.ts)
class TUI extends Container {
  private previousLines: string[] = [];
  
  render(width: number): void {
    const newLines = this.children.flatMap(c => c.render(width));
    
    // Compare with previous output
    const updates = computeMinimalDiff(this.previousLines, newLines);
    
    // Apply only changed lines
    for (const update of updates) {
      writeTerminalCommand(update);
    }
    
    this.previousLines = newLines;
  }
}
```

**Beneficio**: Minimiza writes no terminal, reduz flickering.

### 4.3 Overlay System

```typescript
interface Overlay {
  component: Component;
  position: Position;      // { anchor, x, y } | { percentage }
  focusOrder: number;
  onHide?: () => void;
  visible: boolean;
}
```

### 4.4 Componente de Editor

```typescript
// Interface para plugins de editor
interface EditorComponent extends Component {
  getText(): string;
  setText(text: string): void;
  handleInput(data: string): void;
  
  onSubmit?: (text: string) => void;
  onChange?: (text: string) => void;
  addToHistory?: (text: string) => void;
  insertTextAtCursor?: (text: string) => void;
  setAutocompleteProvider?: (provider: AutocompleteProvider) => void;
}
```

---

## 5. API Unificada (@earendil-works/pi-ai)

### 5.1 Providers Suportados

```typescript
// packages/ai/src/types.ts
type KnownProvider = 
  | "amazon-bedrock" | "anthropic" | "google" | "google-vertex"
  | "openai" | "azure-openai-responses" | "openai-codex"
  | "nvidia" | "deepseek" | "github-copilot" | "xai"
  | "groq" | "cerebras" | "openrouter" | "vercel-ai-gateway"
  | "zai" | "mistral" | "minimax" | "moonshotai"
  | "fireworks" | "together" | "huggingface" | ...

type KnownApi =
  | "openai-completions" | "openai-responses" | "azure-openai-responses"
  | "anthropic-messages" | "bedrock-converse-stream"
  | "google-generative-ai" | "google-vertex" | "mistral-conversations"
```

### 5.2 Interface Unificada

```typescript
// packages/ai/src/stream.ts
export function streamSimple<TApi extends Api>(
  model: Model<TApi>,
  context: Context,
  options?: SimpleStreamOptions,
): AssistantMessageEventStream {
  const provider = resolveApiProvider(model.api);
  return provider.streamSimple(model, context, options);
}
```

### 5.3 Event Stream Protocol

```typescript
// Stream events para streaming de respostas
type AssistantMessageEvent =
  | { type: "start"; partial: AssistantMessage }
  | { type: "text_start" | "text_delta" | "text_end"; contentIndex, delta?, content? }
  | { type: "thinking_start" | "thinking_delta" | "thinking_end" }
  | { type: "toolcall_start" | "toolcall_delta" | "toolcall_end"; toolCall? }
  | { type: "done"; reason; message }
  | { type: "error"; reason; error }
```

### 5.4 Model Registry

```typescript
// packages/ai/src/models.ts
const MODELS = loadModelsFromGenerated();  // models.generated.ts

function getModel(id: string): Model<any> | undefined;
function getProviders(): Provider[];
function getModels(provider?: Provider): Model<any>[];
function calculateCost(usage: Usage, model: Model<any>): Cost;
```

---

## 6. Entry Points e Fluxo de Inicializacao

### 6.1 Coding Agent Entry

```typescript
// packages/coding-agent/src/cli.ts
async function main(args, options?) {
  // 1. Parse arguments
  const parsed = parseArgs(args);
  
  // 2. Session management
  const session = await resolveSession(parsed);
  
  // 3. Create harness
  const harness = createAgentSessionRuntime({
    session,
    model: resolvedModel,
    tools: loadedTools,
  });
  
  // 4. Run in selected mode
  switch (mode) {
    case "interactive": startInteractiveMode(harness);
    case "print": printMode(harness);
    case "json": jsonMode(harness);
    case "rpc": rpcMode(harness);
  }
}
```

### 6.2 AgentHarness Initialization

```typescript
// packages/agent/src/harness/agent-harness.ts
class AgentHarness<...> {
  constructor(options: AgentHarnessOptions) {
    this.env = options.env;
    this.session = options.session;
    this.model = options.model;
    this.tools = new Map(tools.map(t => [t.name, t]));
    this.resources = { skills, promptTemplates };
  }
}

// Entry methods
async prompt(text: string): Promise<AssistantMessage>;
async skill(name: string, instructions?: string): Promise<AssistantMessage>;
async promptFromTemplate(name: string, args: string[]): Promise<AssistantMessage>;
```

### 6.3 Session System

```typescript
// packages/agent/src/harness/session/session.ts
class Session<TMetadata> {
  private storage: SessionStorage<TMetadata>;
  
  // Tree operations
  async getBranch(fromId?: string): Promise<SessionTreeEntry[]>;
  async buildContext(): Promise<SessionContext>;
  async moveTo(entryId: string | null, summary?: {...}): Promise<string | undefined>;
  
  // Append operations
  async appendMessage(message: AgentMessage): Promise<string>;
  async appendModelChange(provider: string, modelId: string): Promise<string>;
  async appendThinkingLevelChange(level: string): Promise<string>;
  async appendCompaction(summary: string, ...): Promise<string>;
}
```

---

## 7. Padroes de Extensibilidade

### 7.1 Skills System

```typescript
// packages/agent/src/harness/skills.ts
interface Skill {
  name: string;           // MAX 64 chars
  description: string;    // MAX 1024 chars
  filePath: string;
  content: string;
  disableModelInvocation?: boolean;
}

function loadSkills(dir: string, ignoreRules?: string[]): Skill[];
function formatSkillInvocation(skill: Skill, instructions?: string): string;
```

Skills sao arquivos Markdown com frontmatter opcional:

```markdown
---
name: code-review
description: Performs comprehensive code review
---
# Code Review Skill

[Full skill instructions here]
```

### 7.2 Prompt Templates

```typescript
// packages/agent/src/harness/prompt-templates.ts
interface PromptTemplate {
  name: string;
  description: string;
  arguments: { name: string; description: string }[];
  content: string;
  filePath: string;
}
```

### 7.3 Custom Message Types

```typescript
// Extensao via declaration merging
declare module "@earendil-works/pi-agent-core" {
  interface CustomAgentMessages {
    artifact: ArtifactMessage;
    notification: NotificationMessage;
  }
}

// Exemplo de conversao em messages.ts
function convertToLlm(messages: AgentMessage[]): Message[] {
  return messages.map(m => {
    if (m.role === "custom" && m.customType === "artifact") {
      return { role: "user", content: formatArtifact(m) };
    }
    // ...
  });
}
```

### 7.4 Hook System (AgentHarness)

```typescript
// Eventos interceptaveis
type AgentHarnessOwnEvent =
  | { type: "before_agent_start"; prompt, images, systemPrompt }
  | { type: "before_provider_request"; model, sessionId, streamOptions }
  | { type: "before_provider_payload"; model, payload }
  | { type: "tool_call"; toolCallId, toolName, input }
  | { type: "tool_result"; toolCallId, toolName, input, content, isError }
  | { type: "session_before_compact"; preparation, branchEntries }
  | { type: "session_before_tree"; preparation, signal }
  | { type: "context"; messages }  // transformContext hook
  // ... mais eventos
```

---

## 8. Sistema de Compaction

### 8.1 Purpose

Gerenciar contexto quando a janela de contexto do modelo esta proxima de饱和.

### 8.2 Arquitetura

```typescript
// packages/agent/src/harness/compaction/compaction.ts
interface CompactionPreparation {
  messages: AgentMessage[];
  entries: SessionTreeEntry[];
  tokenCount: number;
}

async function compact(
  preparation: CompactionPreparation,
  model: Model<any>,
  apiKey: string,
  instructions?: string,
): Promise<{ summary: string; firstKeptEntryId: string; tokensBefore: number }>;
```

### 8.3 Flow

1. `prepareCompaction()`: Analisa entries, estima tokens
2. Chama LLM para gerar resumo
3. `session.appendCompaction()`: Adiciona entry de resumo
4. Mensagens antigas sao marcadas para exclusao
5. `convertToLlm()` filtra mensagens compactadas

---

## 9. O que e Reutilizavel para Logos Agent

### 9.1 Padroes Arquiteturais

| Padrao | Reutilizavel | Como Usar |
|--------|-------------|-----------|
| Separation Agent/Loop | SIM | Isolar `runAgentLoop` para teste/composicao |
| Message Abstraction | SIM | Extension via declaration merging para custom messages |
| Two-phase transform | SIM | Separar context management de LLM formatting |
| Event-based streaming | SIM | Event stream para UI updates |
| Hook system | SIM | Interceptar before/after tool call, provider request |
| Tool schema validation | SIM | TypeBox + validation decorators |
| Session tree | SIM | Adaptar para Logos state persistence |
| Skills system | SIM | Markdown skills com frontmatter |
| Prompt templates | SIM | Variavel templates com arguments |

### 9.2 Componentes Diretamente Reutilizaveis

```
Reutilizavel:
├── packages/ai/           # API layer (modelos, providers)
├── packages/agent/src/agent-loop.ts  # Core loop logic
├── packages/agent/src/types.ts       # Type definitions
├── packages/agent/src/harness/messages.ts  # convertToLlm
├── packages/agent/src/harness/skills.ts    # Skill loading
├── packages/agent/src/harness/session/     # Session management
└── packages/agent/src/harness/compaction/  # Context management
```

### 9.3 Modelos de Design Recomendados

#### Agent Core Pattern

```typescript
// Para Logos Agent
interface LogosAgent {
  prompt(input: string): Promise<Response>;
  steer(message: string): void;      // Mid-run injection
  followUp(message: string): void;   // Queue for after stop
  subscribe(listener: EventListener): Unsubscribe;
  abort(): void;
}

// Separation of concerns
async function logosLoop(messages, config, emit, signal) {
  // Pure loop logic - testavel isoladamente
}
```

#### Tool System Pattern

```typescript
// Para Logos Agent
interface Tool<T = unknown> {
  name: string;
  description: string;
  schema: TSchema;
  execute(params: T, ctx: ExecutionContext): Promise<ToolResult<T>>;
}

// Validation with TypeBox
function validateToolCall(tool: Tool, call: ToolCall): ValidatedCall;
```

#### Streaming Pattern

```typescript
// Event-based streaming
type StreamEvent =
  | { type: "start"; partial: Message }
  | { type: "delta"; content: string | ToolCall }
  | { type: "done"; message: Message }
  | { type: "error"; error: Error };

// Consumer
for await (const event of stream) {
  emit(event);
}
```

---

## 10. O que Nao e Reutilizavel ou e Acoplado

### 10.1 Altamente Acoplado ao Use Case

| Componente | Razao | Alternativa |
|------------|-------|-------------|
| `bashExecution` message | Coding agent specific | Logos Agent precisa de seus proprios tipos |
| `pi-tui` components | Editor/terminal specific | Logos pode usar Web UI ou diferente TUI |
| Coding agent tools | Bash, file editing, git | Logos precisa de tools de research/browser |
| Session storage impl | Depends on file system | Logos pode usar database ou memory |

### 10.2 Divergencias Arquiteturais

#### Pi Agent vs Logos Agent

| Aspecto | Pi Agent | Logos Agent (Proposed) |
|---------|----------|----------------------|
| UI | Terminal (TUI) | Web/mobile-first |
| Session | File-based tree | Database + cloud sync |
| Primary tools | Bash, edit files | Research, browser, API calls |
| Skills | File-based markdown | Database + versioned |
| Context | Token counting | Vector DB + retrieval |

### 10.3 Codigo Especifico a Remover

```
Nao reutilizar:
├── packages/tui/           # TUI especifica para terminal
├── packages/coding-agent/ # CLI especifica para coding
├── packages/agent/src/harness/messages.ts  # bashExecution types
├── packages/agent/src/harness/session/session-storage-*.ts  # Storage specific
└── .pi/                   # Project config
```

### 10.4 Adaptacoes Necessarias

1. **Remove TUI dependency**: Logos Agent usa web UI
2. **Adapt Session**: File tree -> database schema
3. **New tools**: Bash/editor -> Research/Browser tools
4. **Skills storage**: File system -> Database + versioning
5. **Custom messages**: Code-specific -> Research-specific types

---

## 11. Resumo de Recomendacoes

### 11.1 Para Implementar em Logos Agent

1. **Adotar**:
   - Separation Agent/Loop para testabilidade
   - Event stream para UI updates
   - TypeBox para tool schema validation
   - Hook system para extensibilidade
   - Skills como extensibilidade de prompt
   - Session tree para conversation branching

2. **Adaptar**:
   - pi-ai provider abstraction para Logos LLM layer
   - Compaction system para Logos context management
   - convertToLlm pattern para Logos message types

3. **Ignorar**:
   - TUI components (web-first)
   - Coding-specific tools
   - File-based session storage

### 11.2 Arquitetura Sugerida para Logos

```
logos-agent/
├── core/
│   ├── agent-loop.ts       # Adapted from pi
│   ├── event-stream.ts     # Adapted from pi
│   └── types.ts           # Extended types
├── tools/
│   ├── registry.ts         # Tool registration
│   ├── validation.ts       # TypeBox validation
│   └── builtins/          # Research, browser, etc.
├── context/
│   ├── session.ts         # Adapted from pi
│   ├── compaction.ts      # Adapted from pi
│   └── vector-store.ts    # NEW: vector retrieval
├── skills/
│   ├── loader.ts          # Adapted from pi
│   └── storage.ts         # NEW: DB-backed
├── api/
│   ├── providers/         # Multi-provider LLM
│   └── models.ts         # Model registry
└── ui/
    └── web/               # NEW: Web UI layer
```

---

## Referencias

- Repositorio: https://github.com/earendil-works/pi
- Packages: `agent`, `ai`, `tui`, `coding-agent`
- Key files analyzed:
  - `packages/agent/src/agent.ts`
  - `packages/agent/src/agent-loop.ts`
  - `packages/agent/src/types.ts`
  - `packages/agent/src/harness/agent-harness.ts`
  - `packages/agent/src/harness/session/session.ts`
  - `packages/agent/src/harness/messages.ts`
  - `packages/agent/src/harness/skills.ts`
  - `packages/ai/src/types.ts`
  - `packages/ai/src/stream.ts`
  - `packages/tui/src/tui.ts`
