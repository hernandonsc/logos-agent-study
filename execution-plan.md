# Plano de Execução: Estudo de Agent Runtime Repositories

**Objetivo:** Analisar 6 repositórios de referência para construir a arquitetura do **Logos Agent** via engenharia reversa guiada.

**Diretrizes Metodologicas:**
- Nao analisar repositorios inteiros de uma vez
- Iterar por camadas: estrutura -> fluxo -> subsistemas -> sintese
- Focar em perguntas arquiteturais especificas
- Usar checkpoints de decisao entre semanas

---

## 1. Repositorios em Estudo

| # | Repositorio | Linguagem | Foco Principal |
|---|-------------|-----------|----------------|
| 1 | Pi Agent (`earendil-works/pi`) | TypeScript | Terminal/CLI, agent loop, skills, extensibilidade |
| 2 | Hermes Agent (`nousresearch/hermes-agent`) | Python/TS | Memoria persistente, skills auto-melhorativas, web UI |
| 3 | Archon (`coleam00/archon`) | TypeScript | Harness builder, workflows YAML, deterministic workflows |
| 4 | Claude Code (`tanbiralam/claude-code`) | TypeScript | Coding agent patterns, tool system, Bun runtime |
| 5 | OpenClaw (`openclaw/openclaw`) | TypeScript | Multi-canal (20+ plataformas), voice, local-first |
| 6 | OpenClaude (`Gitlawb/openclaude`) | TypeScript | Multi-provider (OpenAI, Gemini, Codex, Ollama), gRPC |

---

## 2. Estrutura de Pastas do Projeto

```
C:\_code\reverse-engineering\
  repos/                    # Repositorios clonados
    pi/
    hermes-agent/
    archon/
    claude-code/
    openclaw/
    openclaude/
  notes/                    # Anotacoes por fase
    01-visao-geral/
    02-arquitetura/
    03-agent-core/
    04-tool-system/
    05-memory-system/
    06-skill-system/
    07-scheduler/
    08-interfaces/
    09-comparativos/
  outputs/                  # Artefatos gerados
    pi-analysis.md
    hermes-analysis.md
    archon-analysis.md
    claude-code-analysis.md
    openclaw-analysis.md
    openclaude-analysis.md
    comparison-matrix.md
    logos-mvp.md
```

---

## 3. Metodo de Estudo: 4 Passadas por Repositorio

### Passada 1: Mapa Geral
**Objetivo:** Entender estrutura e organizacao

```
Entregavel: Lista de modulos principais, entry points, arquivos criticos
Perguntas-chave:
  - Qual e o objetivo do projeto?
  - Quais sao os principais modulos?
  - Onde esta o agent core?
  - Quais arquivos ler primeiro?
```

### Passada 2: Fluxo de Execucao
**Objetivo:** Entender o agent loop

```
Entregavel: Diagrama de fluxo input -> output
Perguntas-chave:
  - Como a mensagem do usuario chega ao modelo?
  - Como tools sao chamadas e retornam?
  - Qual a ordem de operacoes?
```

### Passada 3: Subsistemas
**Objetivo:** Analisar componentes isolados

```
Focos por subsistema:
  - tools: registro, validacao, execucao, retorno
  - memory: conversacao, persistente, sessoes
  - skills: definicao, descoberta, carregamento
  - terminal: execucao, sandbox, seguranca
  - scheduler: jobs, cron, eventos
```

### Passada 4: Sintese
**Objetivo:** Extrair licoes para o Logos Agent

```
Pergunta final:
  - O que copiar conceitualmente?
  - O que adaptar?
  - O que evitar?
```

---

## 4. Cronograma Sugerido

### Semana 1: Pi Agent (base do runtime)

**Dias 1-2: Estrutura + Agent Core**

| Dia | Tarefa | Entregavel |
|-----|--------|------------|
| 1 | Clone repo, analise package.json, estrutura de pastas, README | Mapa de modulos |
| 1 | Identifique entry points (CLI, TUI) | Lista de pontos de entrada |
| 2 | Analise agent core loop | Diagrama de fluxo do agent |
| 2 | Analise como modelo e chamado | Padrao de LLM integration |

**Dias 3-4: Tool System + TUI**

| Dia | Tarefa | Entregavel |
|-----|--------|------------|
| 3 | Analise registro de tools | Como tools sao definidas? |
| 3 | Analise validacao de tools | Schema validation? |
| 4 | Analise TUI/interfaces | Como o usuario interage? |
| 4 | Analise extensao de tools | Como adicionar novas tools? |

**Dia 5: Sintese Pi**

```
Entregavel: pi-analysis.md
Conteudo:
  - Arquitetura geral
  - Padroes de agent loop
  - Sistema de tools
  - Extensibilidade
  - O que usar no Logos Agent
```

---

### Semana 2: Hermes Agent (interface + memoria)

**Dias 1-2: Web UI + Memoria Persistente**

| Dia | Tarefa | Entregavel |
|-----|--------|------------|
| 1 | Analise estrutura, web interface | Arquitetura da UI |
| 1 | Identifique backend API | Endpoints, autenticacao |
| 2 | Analise sistema de memoria | Tipos de memoria |
| 2 | Analise persistencia | Onde e como salva? |

**Dias 3-4: Skills + Cron Jobs**

| Dia | Tarefa | Entregavel |
|-----|--------|------------|
| 3 | Analise sistema de skills | Definicao, carregamento |
| 3 | Analise auto-melhoracao | Como melhora com uso? |
| 4 | Analise scheduler | Cron jobs, eventos |
| 4 | Analise integracoes externas | APIs, webhooks |

**Dia 5: Comparacao com Pi**

```
Entregavel: hermes-analysis.md
Conteudo:
  - Arquitetura web + backend
  - Sistema de memoria
  - Skills vs tools (diferenca)
  - Scheduler
  - Comparacao com Pi
```

---

### Semana 3: Archon + Claude Code (harness + referencia)

**Dias 1-2: Archon Workflows**

| Dia | Tarefa | Entregavel |
|-----|--------|------------|
| 1 | Analise estrutura Archon | Arquitetura do harness |
| 1 | Analise workflows YAML | Como workflows sao definidos? |
| 2 | Analise deterministic workflows | Reproducibilidade |
| 2 | Analise builder patterns | Como criar novos harnesses |

**Dias 3-4: Claude Code Tool System**

| Dia | Tarefa | Entregavel |
|-----|--------|------------|
| 3 | Analise estrutura Claude Code | Modulos principais |
| 3 | Analise tool system | Registro, execucao |
| 4 | Analise Bun runtime | Por que Bun? |
| 4 | Analise coding patterns | Como resolve tarefas? |

**Dia 5: Analise Cruzada**

```
Entregavel: archon-analysis.md + claude-code-analysis.md
Conteudo:
  - Harness patterns (Archon)
  - Coding agent patterns (Claude Code)
  - Workflow deterministico
  - Tool execution patterns
```

---

### Semana 4: OpenClaw + OpenClaude

**Dias 1-2: OpenClaw Multi-Canal**

| Dia | Tarefa | Entregavel |
|-----|--------|------------|
| 1 | Analise arquitetura multi-canal | 20+ plataformas |
| 1 | Analise voice integration | Como funciona? |
| 2 | Analise local-first | Persistencia, sincronizacao |
| 2 | Analise adapters | Padrao para canais |

**Dias 3: OpenClaude Multi-Provider**

| Dia | Tarefa | Entregavel |
|-----|--------|------------|
| 3 | Analise arquitetura multi-provider | OpenAI, Gemini, etc |
| 3 | Analise gRPC integration | Comunicacao entre servicos |
| 3 | Analise provider abstraction | Padrao de provider |

**Dias 4-5: Sintese Final + MVP Definition**

| Dia | Tarefa | Entregavel |
|-----|--------|------------|
| 4 | Comparacao final entre todos | Matriz de comparacao |
| 4 | Identificacao de padroes comuns | Padroes extraidos |
| 5 | Definicao MVP do Logos Agent | Documento MVP |
| 5 | Roadmap inicial | Proximos passos |

---

## 5. Checkpoints por Semana

### Checkpoint Semana 1: Pi Agent

| Item | Descricao |
|------|-----------|
| **Entregavel Principal** | `pi-analysis.md` com arquitetura, agent loop, tool system |
| **Criterio de Qualidade** | Consegue explicar o fluxo completo de uma request ate a resposta |
| **Flag de Decisao** | O sistema de tools do Pi e reutilizavel? Precisa adaptar? |
| **Continuar se:** | Entendeu o agent loop e sabe onde ficam tools/memoria |
| **Ajustar se:** | Estrutura e muito diferente do esperado, adaptar метodo |

### Checkpoint Semana 2: Hermes Agent

| Item | Descricao |
|------|-----------|
| **Entregavel Principal** | `hermes-analysis.md` com memoria, skills, web interface |
| **Criterio de Qualidade** | Consegue diferenciar tools de skills e explicar persistencia |
| **Flag de Decisao** | Qual arquitetura de memoria usar? Web UI e necessaria? |
| **Continuar se:** | Identificou diferencas claras entre Pi e Hermes |
| **Ajustar se:** | Arquitetura de memoria nao serve para o contexto |

### Checkpoint Semana 3: Archon + Claude Code

| Item | Descricao |
|------|-----------|
| **Entregavel Principal** | `archon-analysis.md` + `claude-code-analysis.md` |
| **Criterio de Qualidade** | Consegue explicar harness patterns e coding agent patterns |
| **Flag de Decisao** | Workflows deterministicos sao relevantes? Bun como runtime? |
| **Continuar se:** | Extraiu padroes reutilizaveis para harness |
| **Ajustar se:** | Claude Code e muito complexo para referencia |

### Checkpoint Semana 4: OpenClaw + OpenClaude

| Item | Descricao |
|------|-----------|
| **Entregavel Principal** | `openclaw-analysis.md` + `openclaude-analysis.md` + `comparison-matrix.md` |
| **Criterio de Qualidade** | Matriz de comparacao completa com todos os repos |
| **Flag de Decisao** | Qual multi-canal usar? Multi-provider e necessario? |
| **Continuar se:** | Tem materia prima para definir MVP |
| **Ajustar se:** | Foco deve ser diferente do planejado |

---

## 6. MVP do Logos Agent

Baseado nos estudos das primeiras semanas, esta e a proposta inicial:

### Features Essenciais (Top 5)

| # | Feature | Descricao | Prioridade | Origem no Estudo |
|---|---------|-----------|------------|------------------|
| 1 | **Agent Core Loop** | Loop principal: input -> contexto -> modelo -> tool -> output | Critica | Pi (agent core) |
| 2 | **Tool System** | Registro, validacao, execucao, retorno de tools | Critica | Pi (tools) + Claude Code (tool system) |
| 3 | **Terminal Sandbox** | Execucao segura de comandos com timeout | Alta | Pi (TUI/terminal) |
| 4 | **Memory System** | Historico de conversa + contexto persistente | Alta | Hermes (memory) |
| 5 | **Session Management** | Salvar/restaurar sessoes, contexto recuperavel | Alta | Pi + Hermes |

### Features Nice-to-Have

| # | Feature | Descricao | Prioridade | Origem |
|---|---------|-----------|------------|--------|
| 6 | **Skill System** | Habilidade de auto-melhoracao | Media | Hermes (skills) |
| 7 | **Multi-Channel** | Telegram, Discord, Web | Media | OpenClaw |
| 8 | **Multi-Provider** | Suporte a OpenAI, Gemini, Claude | Media | OpenClaude |
| 9 | **Workflow Builder** | Harnesses YAML para automacao | Baixa | Archon |
| 10 | **Cron Jobs** | Tarefas agendadas | Baixa | Hermes (scheduler) |

### Timeline Estimado

| Fase | Duracao | Features | Entregavel |
|------|---------|----------|------------|
| **MVP Core** | 2 semanas | Agent Loop, Tools, Terminal | Logos Agent v0.1 |
| **MVP Persistence** | 1 semana | Memory, Sessions | Logos Agent v0.2 |
| **MVP Interfaces** | 2 semanas | CLI, Web UI, Telegram | Logos Agent v0.3 |
| **MVP Extensibility** | 1 semana | Skills, Extensoes | Logos Agent v0.4 |
| **MVP Advanced** | 2 semanas | Multi-provider, Workflows | Logos Agent v1.0 |

**Total estimado: 8 semanas**

---

## 7. Comandos Iniciais por Repositorio

### Estrutura de Pastas
```bash
tree -L 3 -I "node_modules|.git|dist|build|__pycache__|target"
```

### Arquivos Principais
```bash
find . -maxdepth 3 -type f \( -name "README*" -o -name "*.md" -o -name "package.json" -o -name "pyproject.toml" -o -name "requirements.txt" \)
```

### Padroes de Codigo
```bash
grep -R "class .*Agent\|function .*agent\|tool\|memory\|skill\|model" -n . \
  --exclude-dir=node_modules \
  --exclude-dir=.git \
  --exclude-dir=dist \
  --exclude-dir=build
```

---

## 8. Perguntas Arquiteturais por Subsistema

### Tool System
```
Como uma tool e registrada, validada, chamada e como seu resultado volta para o modelo?
```

### Memory System
```
Onde o projeto salva historico, memoria persistente, sessoes e contexto recuperavel?
Diferencie memoria de conversa, memoria longa e arquivos de configuracao.
```

### Skill System
```
Como uma skill e definida, descoberta, carregada e usada durante uma execucao?
Mostre se ela e carregada sempre ou sob demanda.
```

### Terminal/Sandbox
```
Como o agente executa comandos no terminal.
Identifique riscos de seguranca, permissoes, sandbox, timeout e limites.
```

### Fluxo de Execucao
```
Explique o fluxo de execucao desde a mensagem do usuario ate a resposta final.
Aponte os arquivos envolvidos e a ordem provavel de chamada.
```

---

## 9. Matriz de Analise por Repositorio

### Pi Agent
```
1. Linguagem: TypeScript
2. Como inicia: CLI/TUI
3. Como chama modelo: API unificada
4. Como define tools: Registro por decorators/funcoes
5. Como executa terminal: Sandbox integrado
6. Como salva sessao: Arquivos locais
7. Como lida com memoria: Historico em contexto
8. Como define skills: Extensibilidade
9. Como permite extensoes: Plugins/hooks
10. Como faria fork: Modular, copy core
11. O que copiar: Agent loop, tool system
12. O que evitar: Acoplamento vLLM
```

### Hermes Agent
```
1. Linguagem: Python/TypeScript
2. Como inicia: Web interface + API
3. Como chama modelo: API padrao
4. Como define tools: Skills
5. Como executa terminal: Via skills
6. Como salva sessao: Persistencia em disco
7. Como lida com memoria: Multi-layer (conversa + persistente)
8. Como define skills: Auto-melhorativas
9. Como permite extensoes: Skills como plugins
10. Como faria fork: Adaptar web para CLI
11. O que copiar: Memory system, skill auto-improvement
12. O que evitar: Complexidade web
```

### Archon
```
1. Linguagem: TypeScript
2. Como inicia: CLI
3. Como chama modelo: Via harness
4. Como define tools: Workflows YAML
5. Como executa terminal: Via harness
6. Como salva sessao: Deterministic replay
7. Como lida com memoria: Harness state
8. Como define skills: Workflow templates
9. Como permite extensoes: Builder pattern
10. Como faria fork: Copy harness builder
11. O que copiar: Workflow patterns, harness abstraction
12. O que evitar: Over-engineering
```

### Claude Code
```
1. Linguagem: TypeScript (Bun)
2. Como inicia: CLI
3. Como chama modelo: SDK Anthropic
4. Como define tools: Tool definitions
5. Como executa terminal: Node child_process
6. Como salva sessao: Arquivos locais
7. Como lida com memoria: Contexto do modelo
8. Como define skills: Via tools
9. Como permite extensoes: MCP
10. Como faria fork: Complexo, melhor inspiracao
11. O que copiar: Padroes de tool execution
12. O que evitar: Copiar codigo diretamente
```

### OpenClaw
```
1. Linguagem: TypeScript
2. Como inicia: Multi-interface
3. Como chama modelo: Multi-provider
4. Como define tools: Channel adapters
5. Como executa terminal: Local executables
6. Como salva sessao: Local-first
7. Como lida com memoria: Por canal
8. Como define skills: Plugins
9. Como permite extensoes: Channel plugins
10. Como faria fork: Copy adapter pattern
11. O que copiar: Multi-channel architecture
12. O que evitar: Overhead de canais nao usados
```

### OpenClaude
```
1. Linguagem: TypeScript
2. Como inicia: CLI
3. Como chama modelo: Multi-provider abstraction
4. Como define tools: Provider-agnostic
5. Como executa terminal: Via tools
6. Como salva sessao: gRPC state
7. Como lida com memoria: Provider-specific
8. Como define skills: Tools
9. Como permite extensoes: Provider plugins
10. Como faria fork: Copy provider abstraction
11. O que copiar: Provider abstraction pattern
12. O que evitar: Lock-in em provider
```

---

## 10. Proximos Passos Apos Estudo

### Documento Final: Logos Agent Architecture v0

Ao final do estudo, gerar documento com:

1. O que vou copiar do Pi
2. O que vou copiar do Hermes
3. O que vou copiar do OpenClaw
4. O que vou copiar do OpenClaude
5. O que vou copiar do Archon
6. O que vou copiar do Claude Code
7. O que vou construir do zero
8. Como sera meu sistema de skills
9. Como sera minha memoria
10. Como sera meu terminal sandbox
11. Como sera minha integracao (CLI, Telegram, Web)
12. Quais riscos de seguranca
13. Qual MVP construir primeiro

---

**Versao:** 1.0
**Criado:** 2026-06-04
**Ultima atualizacao:** 2026-06-04