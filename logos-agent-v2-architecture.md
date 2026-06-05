# Logos Agent — Arquitetura de um Agente Pessoal Agêntico

> **Versão:** 1.0  
> **Data:** 2026-06-05  
> **Propósito:** Agente pessoal para Herna — assistente agêntico multi-funcional

---

## 1. Visão Geral

### 1.1 O que é o Logos Agent?

O Logos Agent é um **agente pessoal agêntico** — não um coding agent, mas um assistente inteligente que vive no seu contexto, conhece sua história, executa tarefas complexas, pensa junto com você, e evolui com o tempo.

Ele é inspirado no Hermes Agent (auto-melhorativo, memória, skills) mas com uma arquitetura de harness mais flexível, inspirado também nos padrões do Pi Agent, Archon e Claude Code.

### 1.2 Diferença de um Coding Agent

| Aspecto | Coding Agent (Claude Code, etc) | Logos Agent (este) |
|---------|----------------------------------|-------------------|
| **Foco** | Escrever código | Assistente pessoal completo |
| **Usuário** | Desenvolvedor | Herna (pessoa) |
| **Tarefas** | Código, testes, PRs | Tudo: pesquisa, escrita, código, organização |
| **Memória** | Contexto do projeto | Histórico pessoal completo |
| **Skills** | Fixed/predeterminadas | Auto-evolutivas |
| **Interface** | CLI terminal | Multi-interface (CLI + Web + etc) |
| **Personas** | Uma única | Múltiplas personas/agentes |
| **Sub-agentes** | Raro | Frequente e nativo |

### 1.3 Pilares do Logos Agent

```
┌─────────────────────────────────────────────────────────────┐
│                    LOGOS AGENT                               │
│                                                             │
│  ┌─────────┐  ┌──────────┐  ┌──────────┐  ┌─────────────┐ │
│  │Harness  │  │ Memory   │  │ Skills   │  │ Multi-Agent │ │
│  │ Engine  │  │ System   │  │ Engine   │  │ System      │ │
│  └─────────┘  └──────────┘  └──────────┘  └─────────────┘ │
│                                                             │
│  ┌─────────┐  ┌──────────┐  ┌──────────┐  ┌─────────────┐ │
│  │Terminal │  │ Research │  │ Writing  │  │ Persistence │ │
│  │Sandbox  │  │ Engine   │  │ Engine   │  │ Layer       │ │
│  └─────────┘  └──────────┘  └──────────┘  └─────────────┘ │
└─────────────────────────────────────────────────────────────┘
```

---

## 2. Arquitetura de Alto Nível

### 2.1 Diagrama de Componentes

```
                                    ┌─────────────────┐
                                    │   Interfaces    │
                                    │  ┌───┐ ┌───┐   │
                                    │  │CLI│ │Web│   │
                                    │  └───┘ └───┘   │
                                    └────────┬────────┘
                                             │
                              ┌──────────────┼──────────────┐
                              ▼              ▼              ▼
┌─────────────────────────────────────────────────────────────────┐
│                      HARNESS LAYER                              │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────────┐ │
│  │   Persona   │  │   Session   │  │     Event Bus           │ │
│  │  Manager    │  │   Manager   │  │  (tool_result, etc)     │ │
│  └─────────────┘  └─────────────┘  └─────────────────────────┘ │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────────┐ │
│  │   Skill     │  │    Tool     │  │     Scheduler           │ │
│  │  Loader     │  │   Registry  │  │  (cron, triggers)       │ │
│  └─────────────┘  └─────────────┘  └─────────────────────────┘ │
└────────────────────────────┬──────────────────────────────────┘
                             │
                    ┌────────▼────────┐
                    │   AGENT LOOP    │
                    │  (core engine)  │
                    └────────┬────────┘
                             │
        ┌────────────────────┼────────────────────┐
        ▼                    ▼                    ▼
┌─────────────┐      ┌─────────────┐      ┌─────────────┐
│   LLM       │      │   Tool      │      │   Memory    │
│   Gateway   │      │  Executor   │      │   System    │
└─────────────┘      └─────────────┘      └─────────────┘
```

### 2.2 Core Loop do Agente

```
User Input / Scheduler Trigger
         │
         ▼
┌────────────────────────────────────────┐
│         PERSONA SELECTION              │
│    (qual "pessoa" está falando?)      │
└────────────────────────────────────────┘
         │
         ▼
┌────────────────────────────────────────┐
│         CONTEXT BUILDING              │
│   - Long-term memory retrieval         │
│   - Session context                    │
│   - Relevant skills loading            │
│   - User profile/偏好                  │
└────────────────────────────────────────┘
         │
         ▼
┌────────────────────────────────────────┐
│         HARNESS INJECTION             │
│   - System prompt from persona        │
│   - Active skills (loaded)            │
│   - Instructions/tools constraints     │
│   - Memory context window             │
└────────────────────────────────────────┘
         │
         ▼
┌────────────────────────────────────────┐
│         LLM CALL                       │
│        (provider abstraction)          │
└────────────────────────────────────────┘
         │
         ▼
    ┌────┴────┐
    │ Response│
    └────┬────┘
         │
    ┌────┴────┐
    │ Has     │──No──▶ Output (final)
    │ Tools?  │
    └────┬────┘
         │Yes
         ▼
┌────────────────────────────────────────┐
│       TOOL EXECUTION                   │
│  (sequential ou parallel, com hooks)   │
└────────────────────────────────────────┘
         │
         ▼
┌────────────────────────────────────────┐
│       OBSERVATION → LLM                │
│   (resultados voltam como messages)    │
└────────────────────────────────────────┘
         │
         ▼
         ◀────── Loop until done ────────
```

---

## 3. Sistema de Personas

### 3.1 Conceito

Uma **persona** é uma configuração completa do agente que define:
- Nome e identidade
- System prompt
- Conjunto de skills ativas
- Limitações e permissões
- Memória de longo prazo específica

### 3.2 Estrutura de Persona

```typescript
interface Persona {
  id: string;                    // ex: "logista", "pesquisador", "escritor"
  name: string;                  // ex: "Logos", "Hermes"
  description: string;            // Resumo da persona
  
  // Identity
  systemPrompt: string;          // Quem é, como pensa, limitações
  tone: 'formal' | 'casual' | 'technical';
  
  // Capabilities
  skills: Skill[];               // Skills ativas para esta persona
  tools: Tool[];                 // Tools disponíveis
  permissions: Permission[];     // O que pode/cannot fazer
  
  // Memory
  memory: {
    longTerm: string;            // Path para memories de longo prazo
    preferences: string;         // Preferências do usuário neste contexto
    context: string;             // Histórico relevante
  };
  
  // Sub-agents
  subAgents?: SubAgent[];        // Agentes que esta persona pode criar
  
  // Metadata
  createdAt: Date;
  updatedAt: Date;
  version: number;
}
```

### 3.3 Personas Padrão

| Persona | Descrição | Skills Padrão |
|---------|-----------|---------------|
| **Logos** (principal) | Assistente pessoal completo, versátil | research, terminal, writing |
| **Logista** | Especialista em lógica e análise | analysis, planning, math |
| **Pesquisador** | Focado em busca e análise de informações | web-search, summarization |
| **Escritor** | Criação de conteúdo, revisão | writing, editing, creative |
| **Coder** | Execução de código e automação | bash, code-execution, git |

### 3.4 Como Personas Diferem de Skills

```
Persona = "Quem você é"
├── Identity (system prompt)
├── Skills (conjunto)
├── Tools (conjunto)
├── Memórias específicas
└── Limitações específicas

Skill = "O que você sabe fazer"
├── Instruções especializadas
├── Ferramentas específicas
└── Padrões de execução

Exemplo:
Persona "Escritor" TEM a skill "writing"
Persona "Logos" TEM skills "research", "terminal", "writing"
```

---

## 4. Sistema de Memória

### 4.1 Camadas de Memória

```
┌─────────────────────────────────────────────────────────────┐
│                     MEMORY LAYERS                           │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ┌─────────────┐     ┌─────────────┐     ┌─────────────┐  │
│  │  Working    │     │  Episodic   │     │  Long-term  │  │
│  │  Memory     │     │  Memory     │     │  Memory     │  │
│  │             │     │             │     │             │  │
│  │ Contexto    │     │ Histórico   │     │ Conhecimento│  │
│  │ da sessão   │────▶│ de sessões  │────▶│ persistente │  │
│  │ atual       │     │ passadas    │     │ do usuário  │  │
│  └─────────────┘     └─────────────┘     └─────────────┘  │
│        │                   │                   │           │
│        ▼                   ▼                   ▼           │
│  Contexto do        Recuperação via       Semantic         │
│  LLM (mensagens)    search/FTS           retrieval          │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 4.2 Estrutura de Memória

```typescript
// Working Memory (sessão atual)
interface WorkingMemory {
  sessionId: string;
  messages: AgentMessage[];          // Histórico da conversa atual
  pendingTasks: Task[];              // Tasks pendentes
  activeContext: ContextSummary;      // Resumo do contexto atual
  tokenCount: number;                // Para gestão de janela de contexto
}

// Episodic Memory (sessões passadas)
interface EpisodicMemory {
  entries: SessionEntry[];
  searchIndex: FTS5Index;            // Full-text search
  embeddings: VectorStore;           // Para retrieval semântico
}

// Long-term Memory (conhecimento persistente)
interface LongTermMemory {
  userProfile: UserProfile;          // Quem é o usuário
  preferences: Preferences;          // Preferências, hábitos
  knowledgeBase: KnowledgeEntry[];    // Conhecimento aprendido
  relationships: EntityRelationship[];// Entidades e relações
}
```

### 4.3 Recuperação de Memória

```typescript
class MemoryRetriever {
  // Busca por similaridade semântica
  async retrieve(query: string, context: SessionContext): Promise<MemoryItem[]>;
  
  // Busca por palavras-chave
  async search(keywords: string[]): Promise<MemoryItem[]>;
  
  // Recupera contexto relevante baseado no input atual
  async buildContextWindow(
    currentInput: string,
    maxTokens: number
  ): Promise<ContextWindow>;
  
  // Salva nova informação
  async store(knowledge: KnowledgeEntry): Promise<void>;
  
  // Atualiza memória com base em feedback
  async refine(memoryId: string, feedback: Feedback): Promise<void>;
}
```

### 4.4 Modelos de Persistência

```
Memory Storage:
├── SQLite (local, rápido)
│   ├── sessions.db      → Episodic memory
│   ├── memories.db       → Long-term memory
│   └── vector.db         → Embeddings (opcional)
│
├── File System
│   ├── memory/
│   │   ├── longterm/     → Documents, knowledge
│   │   └── sessions/     → Session archives
│   └── skills/           → Skill definitions
│
└── Optionally Cloud
    └── Sync para futuras features
```

---

## 5. Sistema de Skills

### 5.1 Conceito de Skill

Uma **skill** é uma unidade de conhecimento ou capacidade que pode ser:
- Carregada sob demanda
- Combinada com outras skills
- Auto-melhorada com uso
- Compartilhada entre personas

### 5.2 Estrutura de Skill

```typescript
interface Skill {
  id: string;                        // Identificador único
  name: string;                      // Nome legível
  description: string;               // O que faz
  
  // Content
  instructions: string;              // System prompt da skill
  examples?: string[];               // Exemplos de uso
  
  // Capabilities
  tools: Tool[];                     // Tools específicas desta skill
  templates?: PromptTemplate[];      // Templates de prompt
  
  // Meta
  version: number;
  author: string;
  tags: string[];
  
  // Learning
  usageCount: number;                // Quantas vezes foi usada
  successRate?: number;              // Taxa de sucesso (auto-melhoria)
  lastUsed?: Date;
  
  // Configuration
  autoLoad: boolean;                 // Carregar automaticamente?
  minContextLength?: number;         // Mínimo de contexto para ativar
}
```

### 5.3 Skill Categories

| Categoria | Descrição | Exemplos |
|-----------|-----------|----------|
| **Research** | Busca e análise de informações | web-search, summarization, fact-check |
| **Terminal** | Execução de comandos | bash, file-operations, process-management |
| **Writing** | Criação e edição de conteúdo | drafting, editing, proofreading |
| **Analysis** | Análise lógica e crítica | reasoning, math, comparison |
| **Planning** | Organização e planejamento | todo-management, scheduling, roadmap |
| **Communication** | Interação com o mundo | email, messages, reports |
| **Coding** | Desenvolvimento de software | code-generation, debugging, testing |
| **Creative** | Geração criativa | brainstorming, ideation, design |

### 5.4 Auto-melhoria de Skills (inspirado no Hermes)

```typescript
interface SkillImprovement {
  trigger: 'usage' | 'feedback' | 'error';
  
  //收集 dados
  collectMetrics(): SkillMetrics;
  
  // Analisa e sugere melhorias
  analyze(metrics: SkillMetrics): ImprovementSuggestion;
  
  // Aplica melhoria
  apply(suggestion: ImprovementSuggestion): Skill;
  
  // Valida melhoria
  validate(original: Skill, improved: Skill): boolean;
}

// Métricas coletadas
interface SkillMetrics {
  usageCount: number;
  successRate: number;           // % de tasks completadas
  avgDuration: number;           // Tempo médio por uso
  errorRate: number;             // Taxa de erros
  userFeedback: Feedback[];       // Feedback direto
  contextualSuccess: number[];    // Sucesso por contexto
}
```

### 5.5 Skill Loading

```typescript
// Carregamento dinâmico de skills baseado no contexto
class SkillLoader {
  async loadForContext(context: ExecutionContext): Promise<Skill[]>;
  
  // Carrega skill sob demanda
  async load(skillId: string): Promise<Skill>;
  
  // Descarrega skills não usadas
  async prune(): void;
  
  // Detecta skills relevantes baseado no input
  async detectRelevant(input: string): Promise<Skill[]>;
}

// Exemplo de detecção
async detectRelevant(input: string): Promise<Skill[]> {
  const inputEmbedding = await embed(input);
  const relevantSkills = await vectorStore.search(
    inputEmbedding,
    { topK: 5, threshold: 0.7 }
  );
  return relevantSkills;
}
```

---

## 6. Sistema de Tools

### 6.1 Design de Tool

```typescript
interface Tool<TParameters = unknown> {
  name: string;                    // Identificador único
  description: string;             // O que faz
  
  // Schema (TypeBox ou Zod)
  parameters: TSchema;
  
  // Execution
  execute: (
    params: Static<TParameters>,
    context: ToolContext
  ) => Promise<ToolResult>;
  
  // Metadata
  category: ToolCategory;
  permissions: Permission[];
  timeout?: number;
  
  // Hooks
  beforeExecute?: Hook<ToolContext>;
  afterExecute?: Hook<ToolContext, ToolResult>;
}
```

### 6.2 Categorias de Tools

```typescript
type ToolCategory = 
  | 'terminal'        // Execução de comandos
  | 'file'           // Operações com arquivos
  | 'web'            // Busca e navegação
  | 'data'           // Acesso a dados
  | 'code'           // Execução de código
  | 'ai'             // Chamadas a outros agentes
  | 'system'         // Operações de sistema
  | 'custom';        // Definidas pelo usuário
```

### 6.3 Tool Registry

```typescript
class ToolRegistry {
  private tools: Map<string, Tool> = new Map();
  
  register(tool: Tool): void;
  unregister(name: string): void;
  get(name: string): Tool | undefined;
  list(category?: ToolCategory): Tool[];
  listAll(): Tool[];
  
  // Geração de schema para LLM
  getToolSchema(): ToolSchema[];
}
```

### 6.4 Tools Padrão

| Tool | Categoria | Descrição | Capabilities |
|------|-----------|-----------|-------------|
| `BashTool` | terminal | Executa comandos shell | Qualquer comando, timeout configurável |
| `FileRead` | file | Lê arquivos | Com limitação de path |
| `FileWrite` | file | Escreve arquivos | Com validação de conteúdo |
| `FileEdit` | file | Edita partes de arquivos | Com diff preview |
| `WebSearch` | web | Busca na internet | DuckDuckGo, Firecrawl |
| `WebFetch` | web | Baixa páginas/conteúdo | Com parsing |
| `WebScrape` | web | Extrai dados de páginas | Com templates |
| `CodeExecution` | code | Executa código | Python, JS, sandboxed |
| `SubAgent` | ai | Cria/executa sub-agente | Com limite de recursion |
| `MemorySearch` | data | Busca na memória | FTS5 + embeddings |
| `MemoryStore` | data | Armazena conhecimento | Com deduplicação |
| `ScheduleTask` | system | Agenda tarefas | Cron expressions |
| `Webhook` | system | Faz callbacks HTTP | Com retry |

### 6.5 Tool Execution Flow

```
Tool Call Request (from LLM)
         │
         ▼
┌────────────────────────────────────────┐
│        TOOL VALIDATION                 │
│  - Validate parameters against schema  │
│  - Check permissions                   │
│  - Check rate limits                   │
└────────────────────────────────────────┘
         │
         ▼
┌────────────────────────────────────────┐
│        PRE-EXECUTION HOOK              │
│  - Log request                        │
│  - Update metrics                     │
│  - Potential block (security)         │
└────────────────────────────────────────┘
         │
         ▼
┌────────────────────────────────────────┐
│        TOOL EXECUTION                  │
│  - Execute in sandbox                  │
│  - Stream progress (if applicable)     │
│  - Handle errors                       │
└────────────────────────────────────────┘
         │
         ▼
┌────────────────────────────────────────┐
│        POST-EXECUTION HOOK             │
│  - Log result                          │
│  - Update metrics                      │
│  - Transform result for LLM           │
└────────────────────────────────────────┘
         │
         ▼
       Result (as Observation to LLM)
```

---

## 7. Sistema Multi-Agent

### 7.1 Arquitetura de Sub-Agentes

```
Main Agent (Logos)
    │
    ├── pode criar sub-agentes para tarefas específicas
    │
    ├── SubAgent "Pesquisador"
    │   └── Focado em busca de informações
    │
    ├── SubAgent "Coder"
    │   └── Focado em escrever/testar código
    │
    └── SubAgent "Writer"
        └── Focado em criação de conteúdo
```

### 7.2 Estrutura de SubAgent

```typescript
interface SubAgent {
  id: string;
  name: string;
  
  // Configuração
  config: {
    model?: string;              // Override do modelo
    maxIterations?: number;      // Limite de iterações
    timeout?: number;            // Timeout total
    tools?: Tool[];              // Tools específicas
    skills?: Skill[];            // Skills específicas
  };
  
  // Instruções
  instructions: string;
  
  // Contexto herdado
  inheritedContext: {
    userProfile: UserProfile;
    memories: MemoryItem[];
    currentTask: Task;
  };
  
  // Resultados
  results: SubAgentResult;
}
```

### 7.3 Comunicação entre Agentes

```typescript
// O agente principal pode delegar tarefas
async delegate(
  task: Task,
  agentType: SubAgentType,
  context: DelegationContext
): Promise<TaskResult> {
  const subAgent = this.createSubAgent(agentType);
  
  // Passa contexto relevante
  subAgent.setContext(context);
  
  // Executa com monitoramento
  const result = await subAgent.execute(task);
  
  // Integra resultado
  this.integrateResult(result);
  
  return result;
}
```

### 7.4 Hierarquia de Agentes

```
Logos Agent (Root)
├── Persona Manager
│   ├── Logos (default)
│   ├── Logista
│   ├── Pesquisador
│   └── Escritor
│
├── SubAgent Pool
│   ├── Research Agent
│   ├── Code Agent
│   └── Writing Agent
│
└── Orchestrator
    └── Coordena múltiplas operações
```

---

## 8. Sistema de Scheduler

### 8.1 Tipos de Scheduled Tasks

```typescript
interface ScheduledTask {
  id: string;
  name: string;
  description: string;
  
  // Trigger
  trigger: 
    | { type: 'cron'; expression: string }
    | { type: 'interval'; seconds: number }
    | { type: 'event'; event: string }
    | { type: 'manual' };
  
  // Action
  action: {
    type: 'agent' | 'skill' | 'webhook';
    config: AgentConfig | SkillConfig | WebhookConfig;
  };
  
  // Settings
  enabled: boolean;
  retryPolicy?: RetryPolicy;
  notification?: NotificationConfig;
}
```

### 8.2 Exemplos de Tarefas Agendadas

| Task | Trigger | Ação |
|------|---------|------|
| Morning briefing | `0 8 * * *` | Resumo do dia + tarefas |
| Email digest | `0 9 * * *` | Resumo de emails importantes |
| Code review | `0 18 * * 1-5` | Revisar PRs pendentes |
| Memory cleanup | `0 2 * * 0` | Limpar memórias irrelevantes |
| Skill improvement | weekly | Avaliar e melhorar skills |
| Backup | `0 */6 * * *` | Backup de dados |

---

## 9. Harness Engine

### 9.1 O que é o Harness?

O **Harness** é a camada que orquestra tudo:
- Seleciona a persona correta
- Carrega skills relevantes
- Prepara o contexto
- Executa o loop
- Gerencia sessões e memória

Inspirado no Archon (workflow builder) e Pi Agent (agent core).

### 9.2 Arquitetura do Harness

```typescript
class LogosHarness {
  // Core components
  private personaManager: PersonaManager;
  private sessionManager: SessionManager;
  private memorySystem: MemorySystem;
  private skillEngine: SkillEngine;
  private toolRegistry: ToolRegistry;
  private scheduler: Scheduler;
  
  // Main entry
  async run(input: UserInput, options?: HarnessOptions): Promise<Response>;
  
  // Sessions
  async createSession(persona?: string): Promise<Session>;
  async resumeSession(sessionId: string): Promise<Session>;
  
  // Context building
  async buildContext(input: UserInput): Promise<Context>;
  
  // Event handling
  on(event: HarnessEvent, handler: EventHandler): void;
}
```

### 9.3 Configuração de Harness

```typescript
interface HarnessConfig {
  // Persona
  defaultPersona: string;
  
  // Model
  model: {
    provider: LLMProvider;
    model: string;
    apiKey: string;
    fallback?: string;
  };
  
  // Memory
  memory: {
    maxContextTokens: number;
    retrievalTopK: number;
    autoCompact: boolean;
    compactionThreshold: number;
  };
  
  // Execution
  execution: {
    maxIterations: number;
    toolTimeout: number;
    parallelTools: boolean;
    streamResponses: boolean;
  };
  
  // Security
  security: {
    allowedPaths: string[];
    deniedCommands: string[];
    maxFileSize: number;
    sandboxMode: 'strict' | 'relaxed';
  };
}
```

---

## 10. Interfaces

### 10.1 CLI (Command Line Interface)

```
log@logos:~$ 
> Olá Logos, pode me ajudar a pesquisar sobre...
```

**Features:**
- TUI interativa com autocomplete
- Comandos slash (ex: `/skill add`, `/persona switch`)
- Histórico de comandos
- Multi-line input
- Syntax highlighting

### 10.2 Web UI

```
┌────────────────────────────────────────────────────────────┐
│  Logos Agent                              [Persona: Logos] │
├────────────────────────────────────────────────────────────┤
│                                                            │
│  ┌──────────────────────────────────────────────────────┐ │
│  │ Session: Pesquisa sobre AI agents                    │ │
│  │ Started: Today at 10:30                              │ │
│  └──────────────────────────────────────────────────────┘ │
│                                                            │
│  [User] Preciso de um resumo sobre agentic AI...          │
│  [Logos] Vou pesquisar e te dar um resumo completo...     │
│  [Logos] 🔍 Searching web...                               │
│  [Logos] ✓ Encontrei 5 fontes relevantes                   │
│  [Logos] 📝 Resumo pronto. Quer que eu salve na memória?   │
│                                                            │
│  ┌──────────────────────────────────────────────────────┐ │
│  │ Tools: web-search (executing...)                    │ │
│  │ Memory: 3 items retrieved                            │ │
│  │ Skills: research, writing                            │ │
│  └──────────────────────────────────────────────────────┘ │
│                                                            │
│  [Input: "Sim, salve e me dê o resumo"]                   │
│                                                            │
│  ┌────────┬────────┬────────┬────────┬────────┐           │
│  │Memory  │Skills  │History │Tasks   │Settings│           │
│  └────────┴────────┴────────┴────────┴────────┘           │
└────────────────────────────────────────────────────────────┘
```

### 10.3 API Backend

```typescript
// REST API para integrações
POST /api/sessions              // Criar sessão
GET  /api/sessions/:id          // Obter sessão
POST /api/sessions/:id/messages  // Enviar mensagem
GET  /api/memory/search          // Buscar memória
POST /api/memory/store           // Armazenar memória
GET  /api/personas               // Listar personas
POST /api/personas              // Criar persona
```

---

## 11. Stack Técnica

### 11.1 Linguagem e Runtime

| Componente | Escolha | Razão |
|------------|---------|-------|
| **Runtime** | Node.js 22+ ou Bun | Performance, compatibilidade |
| **Linguagem** | TypeScript | Tipagem, ecossistema MCP |
| **Database** | SQLite + Drizzle | Local, rápido, zero infra |
| **Vector DB** | SQLite-vss ou Chroma | Para embeddings |
| **UI Framework** | React + Vite | Web interface |
| **TUI** | Ink + React | CLI interativa |

### 11.2 Bibliotecas Principais

```json
{
  "dependencies": {
    // LLM
    "@anthropic-ai/sdk": "^0.40.0",
    
    // Framework
    "react": "^18.3.0",
    "react-router-dom": "^6.0.0",
    "@tanstack/react-query": "^5.0.0",
    
    // Database
    "better-sqlite3": "^11.0.0",
    "drizzle-orm": "^0.30.0",
    "sql.js": "^1.10.0",
    
    // TUI
    "ink": "^4.4.0",
    "react-reconciler": "^0.29.0",
    
    // Utils
    "zod": "^3.23.0",
    "typebox": "^0.34.0",
    "nanoid": "^5.0.0",
    "date-fns": "^3.0.0",
    "zod-config": "^1.0.0"
  }
}
```

### 11.3 Estrutura de Pastas

```
logos-agent/
├── packages/
│   ├── core/                 # Agent core (agent-loop, harness)
│   │   ├── src/
│   │   │   ├── agent-loop.ts
│   │   │   ├── harness.ts
│   │   │   ├── types.ts
│   │   │   └── events.ts
│   │   └── package.json
│   │
│   ├── memory/               # Memory system
│   │   ├── src/
│   │   │   ├── memory-manager.ts
│   │   │   ├── vector-store.ts
│   │   │   ├── episodic.ts
│   │   │   └── longterm.ts
│   │   └── package.json
│   │
│   ├── skills/               # Skill engine
│   │   ├── src/
│   │   │   ├── skill-loader.ts
│   │   │   ├── skill-improver.ts
│   │   │   └── templates.ts
│   │   └── package.json
│   │
│   ├── tools/                # Tool registry + builtins
│   │   ├── src/
│   │   │   ├── registry.ts
│   │   │   ├── terminal/
│   │   │   ├── web/
│   │   │   ├── file/
│   │   │   └── ai/
│   │   └── package.json
│   │
│   ├── personas/            # Persona definitions
│   │   ├── src/
│   │   │   ├── persona-manager.ts
│   │   │   └── personas/
│   │   └── package.json
│   │
│   ├── scheduler/            # Task scheduler
│   │   ├── src/
│   │   │   ├── scheduler.ts
│   │   │   └── triggers.ts
│   │   └── package.json
│   │
│   └── api/                  # Backend API
│       ├── src/
│       │   ├── routes/
│       │   ├── middleware/
│       │   └── services/
│       └── package.json
│
├── apps/
│   ├── cli/                  # TUI CLI app
│   │   ├── src/
│   │   │   ├── index.tsx
│   │   │   ├── components/
│   │   │   └── commands/
│   │   └── package.json
│   │
│   └── web/                  # Web UI app
│       ├── src/
│       │   ├── pages/
│       │   ├── components/
│       │   ├── hooks/
│       │   └── api/
│       └── package.json
│
├── docs/
│   └── architecture.md
│
├── drizzle/                  # Database schema
│   └── migrations/
│
├── package.json
├── pnpm-workspace.yaml
└── README.md
```

---

## 12. MVP Features

### Fase 1: Core (Semanas 1-2)

| Feature | Descrição | Prioridade |
|---------|-----------|------------|
| Agent Loop básico | Loop: input → LLM → output | 🔴 CRÍTICA |
| Tool System básico | Bash, FileRead, FileWrite | 🔴 CRÍTICA |
| CLI simples | Terminal interativo | 🔴 CRÍTICA |
| Session básica | Criar/resumir sessões | 🟡 ALTA |

### Fase 2: Memory (Semana 3)

| Feature | Descrição | Prioridade |
|---------|-----------|------------|
| Working memory | Contexto da sessão | 🔴 CRÍTICA |
| SQLite persistence | Salvar sessões | 🟡 ALTA |
| Search básico | Buscar histórico | 🟡 ALTA |

### Fase 3: Personas (Semanas 4-5)

| Feature | Descrição | Prioridade |
|---------|-----------|------------|
| Persona system | Criar/mudar personas | 🟡 ALTA |
| Skills básicas | Research, Writing | 🟡 ALTA |
| Web tools | WebSearch, WebFetch | 🟡 ALTA |

### Fase 4: Web UI (Semanas 6-7)

| Feature | Descrição | Prioridade |
|---------|-----------|------------|
| Web interface | UI React completa | 🟡 ALTA |
| Chat interface | Conversa visual | 🟡 ALTA |
| Memory viewer | Ver memórias | 🟢 MÉDIA |

### Fase 5: Advanced (Semanas 8+)

| Feature | Descrição | Prioridade |
|---------|-----------|------------|
| Sub-agents | Multi-agent | 🟢 MÉDIA |
| Scheduler | Tarefas agendadas | 🟢 MÉDIA |
| Auto-improvement | Skill evolution | 🟢 MÉDIA |
| Vector search | Semantic retrieval | 🟢 MÉDIA |

---

## 13. Comparação com Repositórios de Referência

### 13.1 O que pegamos de cada um

| Repo | O que copiar | Como adaptar |
|------|--------------|--------------|
| **Pi Agent** | Agent loop, tool execution, TypeBox validation | Usar como base do core, adaptar para uso pessoal |
| **Hermes Agent** | Skill auto-improvement, memory system, web UI | Inspirar memory multi-layer, skill evolution |
| **Archon** | Harness patterns, workflow builder | Adaptar para orchestrator de sub-agentes |
| **Claude Code** | Tool system completo, event streaming | Referência para tool design |
| **OpenClaw** | Multi-channel pattern, local-first | Adaptar para futuras integrações |
| **OpenClaude** | Multi-provider abstraction | Usar para LLM gateway flexível |

### 13.2 Diferenças fundamentais

| Aspecto | Repos de referência | Logos Agent |
|---------|---------------------|-------------|
| **Foco** | Coding agents, genéricos | Assistente pessoal pessoal |
| **Memória** | Contexto do projeto | Histórico pessoal completo |
| **Personas** | Rare, ou não existem | Nativas, múltiplas |
| **Sub-agentes** | Raro ou limitado | Frequente, nativo |
| **Skills** | Fixed ou uma skill | Sistema completo com auto-evolution |
| **Interface** | CLI única | Multi-interface |

---

## 14. Riscos e Mitigações

### 14.1 Riscos Técnicos

| Risco | Probabilidade | Impacto | Mitigação |
|-------|--------------|---------|-----------|
| LLM provider instável | Média | Alto | Fallback para provedor alternativo |
| Memory bloat | Alta | Médio | Compactação regular + limites |
| Tool injection attack | Baixa | Alto | Sandboxing + validation rigorosa |
| Recursive sub-agents | Alta | Médio | Limite de profundidade + timeout |

### 14.2 Riscos de Design

| Risco | Mitigação |
|-------|-----------|
| Over-engineering | MVP primeiro, features depois |
| Too many personas | Começar com 2-3 personas |
| Lock-in de provider | Abstrair LLM gateway |
| Complexity creep | Manter simplicidade do core |

---

## 15. Próximos Passos

### 15.1 Imediato (esta semana)

1. ✅ Definir arquitetura (este documento)
2. ⬜ Setup do projeto TypeScript monorepo
3. ⬜ Implementar Agent Loop básico
4. ⬜ Implementar Tool System básico (Bash, File)

### 15.2 Curto prazo (2 semanas)

5. ⬜ CLI TUI funcional
6. ⬜ Session persistence com SQLite
7. ⬜ Memory system básico

### 15.3 Médio prazo (1 mês)

8. ⬜ Persona system
9. ⬜ Web UI básica
10. ⬜ Skills system
11. ⬜ Web search tools

### 15.4 Longo prazo (2+ meses)

12. ⬜ Sub-agent system
13. ⬜ Scheduler
14. ⬜ Auto-improvement
15. ⬜ Vector search

---

## Anexo A: Glossário

| Termo | Definição |
|-------|-----------|
| **Harness** | Camada que orquestra o agente, ligando todos os componentes |
| **Persona** | Configuração completa do agente (identidade, skills, tools, memória) |
| **Skill** | Unidade de conhecimento/capacidade carregável sob demanda |
| **Tool** | Função executável que o agente pode chamar |
| **Memory** | Sistema de armazenamento de informação (working, episodic, long-term) |
| **Sub-agent** | Agente criado dinamicamente para tarefas específicas |
| **Context window** | Quantidade de informação que cabe no prompt do LLM |
| **Compactação** | Processo de resumir memórias para caber no context window |

---

## Anexo B: Referências

- Pi Agent: https://github.com/earendil-works/pi
- Hermes Agent: https://github.com/nousresearch/hermes-agent
- Archon: https://github.com/coleam00/archon
- Claude Code: https://github.com/tanbiralam/claude-code
- OpenClaw: https://github.com/openclaw/openclaw
- OpenClaude: https://github.com/Gitlawb/openclaude

---

*Documento criado para definição da arquitetura do Logos Agent*  
*Inspirado em Pi Agent, Hermes Agent, Archon, Claude Code, OpenClaw, OpenClaude*