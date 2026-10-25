# Especificação Técnica: Backend do OpenCode

Documento técnico de especificação exaustiva do motor de execução, ciclo de turnos agênticos, sistema de ferramentas, camada de persistência relacional e adaptadores de modelo do **OpenCode** (`github.com/anomalyco/opencode`), obtido via análise estática do código-fonte e especificações formais do repositório.

---

## 1. Visão Geral do Backend e Filosofia de Design

O backend do OpenCode é completamente desacoplado da interface gráfica e do terminal, podendo ser executado em três topologias distintas:

1. **Worker Thread via RPC In-Memory (`packages/opencode/src/cli/tui/worker.ts`)**: Topologia padrão quando o usuário executa a TUI interativa local (`opencode`). O motor backend opera isolado em uma thread trabalhadora, comunicando-se com a TUI através de RPC sobre message ports e requisições HTTP/SSE virtualizadas em memória (`http://opencode.internal`).
2. **Servidor Headless HTTP/SSE Permanente (`packages/opencode/src/server/server.ts`)**: Inicializado via `opencode serve`, fornecendo suporte a conexões remotas via TCP com cabeçalhos de autenticação e streaming via Server-Sent Events (SSE) e WebSockets.
3. **Embedded Runtime In-Process (`@opencode-ai/sdk-next`)**: Modelo de execução direta que executa o `HttpRouter` do Effect em memória sem abrir portas de rede, voltado para automações e SDKs programáticos.

O backend é inteiramente modelado sob **Effect-TS** (`effect@4.0.0-beta.83`). Cada subsistema é declarado como um serviço injetável (`Context.Service`), combinando camadas com `Layer`, executando tarefas em concorrência estruturada através de *Fibers* e liberando recursos de forma atômica e determinística via `Scope.Scope`.

---

## 2. O Ciclo de Turno Agêntico (Turn Loop & Prompt Engine)

O fluxo central de orquestração agêntica reside em `packages/opencode/src/session/prompt.ts` (`SessionPrompt.run` / `SessionPrompt.loop`) e é executado em cooperação direta com `packages/opencode/src/session/processor.ts` (`SessionProcessor.Service`).

### A. Algoritmo do Loop Principal (`while (true)`)

A cada turno de interação com o modelo, a função `SessionPrompt.run` executa a seguinte sequência determinística de etapas:

1. **Transição de Status**: A sessão tem seu estado atualizado para `busy` via `SessionStatus.set(sessionID, { type: "busy" })`.
2. **Carregamento e Filtragem de Histórico**:
   - As mensagens ativas da sessão são recuperadas através de `MessageV2.filterCompactedEffect(sessionID)`, aplicando os pontos de corte das compactações anteriores e removendo partes irrelevantes ou obsoletas.
3. **Inspeção de Continuação e Critério de Parada**:
   - A última mensagem de usuário (`lastUser`) e a última mensagem de assistente (`lastAssistant`) são identificadas via `MessageV2.latest(msgs)`.
   - Se o modelo encerrou a resposta (`lastAssistant.finish` é `"stop"`, `"end_turn"` ou similar) **E** não existem chamadas de ferramentas pendentes (`hasToolCalls === false`) **E** a resposta pertence ao prompt atual do usuário, o loop agêntico atinge sua condição de parada e é finalizado com `break`.
4. **Tarefas em Segundo Plano no Primeiro Passo**:
   - No primeiro passo de execução (`step === 1`), duas tarefas assíncronas são disparadas em *Fibers* independentes via `Effect.forkIn(scope)`:
     - Geração de título da sessão (`title(...)`).
     - Sumarização e cálculo de diffs preliminares (`summary.summarize(...)`).
5. **Processamento de Tarefas Internas Enfileiradas**:
   - Tarefas pendentes são inspecionadas via `tasks.pop()`.
   - Se for uma subtarefa (`task.type === "subtask"`), ela é despachada para o executor de subtarefas (`handleSubtask`).
   - Se for uma solicitação de compactação (`task.type === "compaction"`), o processo de compactação é executado imediatamente via `compaction.process(...)`.
6. **Detecção Preventiva de Overflow de Contexto**:
   - O consumo acumulado de tokens é verificado com `compaction.isOverflow({ tokens, model })`.
   - Caso o limiar configurado seja violado, uma tarefa de compactação automática é criada (`compaction.create({ auto: true })`) e o loop avança para o próximo ciclo sem chamar o modelo com contexto estourado.
7. **Resolução de Agente e Validação de Limites de Passos**:
   - O agente configurado na mensagem (`lastUser.agent`) é instanciado via `agents.get(agentName)`.
   - O limite máximo de passos configurado no agente (`agent.steps ?? Infinity`) é inspecionado. Se o passo atual atingir o limite (`step >= maxSteps`), a instrução especial `MAX_STEPS_PROMPT` é anexada como guia ao modelo para forçar uma conclusão textual imediata sem novas chamadas de ferramentas.
8. **Aplicação de Lembretes Dinâmicos**:
   - Lembretes e itens de pendência ativos são processados e aplicados no histórico via `SessionReminders.apply(...)`.
9. **Criação da Mensagem do Assistente no Banco**:
   - Uma nova mensagem `SessionV1.Assistant` é inserida atomicamente no banco SQLite com `MessageID.ascending()`, inicializando custos zerados e contadores de tokens limpos.
10. **Instanciação do Processador de Streaming**:
    - O manipulador `handle` é gerado chamando `processor.create({ assistantMessage, sessionID, model })`.
    - Uma rotina de interrupção (`Effect.onInterrupt`) é vinculada para finalizar e registrar a mensagem caso o processo seja abortado pelo usuário ou por sinal POSIX.
11. **Resolução e Vinculação de Ferramentas**:
    - O conjunto de ferramentas permitido para o agente, modelo e permissões da sessão é montado via `SessionTools.resolve(...)`.
    - Caso o usuário tenha solicitado resposta formatada (`lastUser.format.type === "json_schema"`), a ferramenta especial `StructuredOutput` é injetada dinamicamente.
12. **Montagem do Contexto de Sistema (System Context)**:
    - As fontes de contexto ativas são consultadas em paralelo:
      - Habilidades disponíveis para o agente: `sys.skills(agent)`.
      - Ambiente de execução e metadados do modelo: `sys.environment(model)`.
      - Instruções estáticas e dinâmicas do projeto (como `AGENTS.md`): `instruction.system()`.
      - Definições de ferramentas MCP conectadas: `sys.mcp(agent, permission)`.
    - Todas as seções são concatenadas em uma lista estruturada de instruções de sistema (`system`).
13. **Disparo do Stream do Provedor**:
    - O fluxo de streaming é acionado chamando `handle.process(...)`.
    - O retorno avalia uma entre três diretivas:
      - `"continue"`: O turno solicitou ferramentas ou continuou gerando; o loop repete o ciclo para o próximo passo.
      - `"compact"`: Uma compactação de contexto tornou-se mandatória durante a execução; o loop avança para compactar o histórico.
      - `"stop"`: O turno foi concluído, ocorreu erro terminal ou a permissão foi negada; o loop é encerrado.

---

## 3. O Processador de Streaming (`SessionProcessor`)

Localizado em `packages/opencode/src/session/processor.ts`, o `SessionProcessor` é a máquina de estados que consome os eventos brutos de streaming do LLM (`LLMEvent`), decompõe a saída em partes granulares (`Part`) e persiste as modificações no banco de dados SQLite.

### A. Mapeamento de Eventos e Decomposição de Partes

| Evento Recebido (`StreamEvent`) | Comportamento Técnico no Backend |
| :--- | :--- |
| `reasoning-start` | Inicializa uma parte atômica do tipo `reasoning` (`ReasoningPart`) associada à mensagem do assistente com timestamp inicial e metadados de provedor. |
| `reasoning-delta` | Aplica o delta de texto recebido diretamente no buffer em memória e invoca `session.updatePartDelta` no banco de dados para sincronização em tempo real via SSE. |
| `reasoning-end` | Finaliza a parte de raciocínio, preenche o timestamp final e persiste o estado consolidado. |
| `text-start` | Aloca uma nova parte do tipo `text` (`TextPart`) com ID ascendente monoatômico (`PartID.ascending()`). |
| `text-delta` | Incrementa o texto acumulado e emite atualização atômica de delta via `session.updatePartDelta`. |
| `text-end` | Dispara o hook de plugins `experimental.text.complete` permitindo transformações de texto pós-geração, define o timestamp de término e finaliza a parte de texto. |
| `tool-input-start` / `delta` | Cria ou atualiza uma parte do tipo `tool` (`ToolPart`) em estado `pending`, associada ao `callID` retornado pelo modelo. |
| `tool-call` | Atualiza a ferramenta para o estado `running`, salvando os argumentos de entrada tipados e associando um `Deferred<void>` para controle de concorrência. |
| `tool-result` | Recebe a conclusão da execução local, normaliza imagens e anexos (`FilePart`), atualiza o status da parte para `completed`, salva saída e metadados e resolve o `Deferred` da ferramenta. |
| `tool-error` | Atualiza o estado da ferramenta para `error` com a mensagem descritiva. Caso o erro seja uma rejeição de permissão (`PermissionV1.RejectedError`), sinaliza a interrupção da execução (`ctx.blocked = true`). |
| `step-start` | Registra o snapshot do repositório antes da execução dos comandos via `snapshot.track()`. |
| `step-finish` | Registra o snapshot final do passo, gera o patch unificado caso arquivos tenham sido alterados e atualiza a telemetria da sessão (`usage.tokens` e `usage.cost`). |

### B. Proteção contra Loops Infinitos de Ferramentas (Doom Loop Protection)

Para impedir que modelos entrem em laços infinitos executando ferramentas em falha contínua:
1. Limiar fixo: `DOOM_LOOP_THRESHOLD = 3`.
2. A cada evento `tool-call`, o processador inspeciona as últimas 3 partes da mensagem via `MessageV2.parts(messageID)`.
3. Se as últimas 3 chamadas forem para a **mesma ferramenta** com os **mesmos parâmetros JSON exatos**:
   - A execução é imediatamente congelada.
   - O processador aciona o subsistema de permissão solicitando autorização explícita do usuário: `permission.ask({ permission: "doom_loop", ... })`.

---

## 4. O Sistema de Execução de Ferramentas e Bounding de Saída

O catálogo de ferramentas nativas é gerenciado pelo `ToolRegistry` (`packages/opencode/src/tool/registry.ts`) e amarrado à sessão por `SessionTools.resolve` (`packages/opencode/src/session/tools.ts`).

### A. Catálogo Nativo de Ferramentas

| Ferramenta | Arquivo Fonte | Responsabilidade e Comportamento Operacional |
| :--- | :--- | :--- |
| `read` | `src/tool/read.ts` | Leitura de arquivos com paginação de offset e limite estrito de linhas para proteção de memória. |
| `write` | `src/tool/write.ts` | Criação e escrita atômica de arquivos no disco, criando diretórios intermediários automaticamente. |
| `edit` | `src/tool/edit.ts` | Substituição exata de blocos contíguos de texto no código-fonte, garantindo unicidade do alvo de edição. |
| `apply_patch` | `src/tool/apply_patch.ts` | Aplicação de diffs unificados no repositório de trabalho via Git. |
| `shell` | `src/tool/shell.ts` | Execução assíncrona de comandos no sistema operacional, com suporte a subprocessos PTY, captura contínua de buffers e propagação de sinais POSIX. |
| `glob` / `grep` | `src/tool/glob.ts`, `grep.ts` | Descoberta e busca de texto estruturada no projeto, respeitando automaticamente regras do `.gitignore`. |
| `lsp` | `src/tool/lsp.ts` | Cliente Language Server Protocol integrado que consulta definições de símbolos, referências e diagnósticos em tempo real. |
| `task` | `src/tool/task.ts` | Orquestrador de subagentes concorrentes em primeiro plano (bloqueante) ou segundo plano (assíncrono). |
| `skill` | `src/tool/skill.ts` | Descoberta dinâmica e injeção do corpo de habilidades personalizadas salvas no projeto ou na configuração do usuário. |
| `question` | `src/tool/question.ts` | Apresentação de formulários de perguntas interativas síncronas com opções pré-definidas ou campo livre. |
| `plan` | `src/tool/plan.ts` | Transição de modos de planejamento (`plan_enter` e `plan_exit`), ativando o perfil de agente somente leitura. |
| `webfetch` / `websearch` | `src/tool/webfetch.ts`, `websearch.ts` | Scraping HTTP seguro de páginas web e integração de busca externa. |
| `code-mode` (`execute`) | `src/tool/code-mode.ts` | Interpretador JavaScript/TypeScript confinado (`@opencode-ai/codemode`) para orquestrar e encadear múltiplas ferramentas MCP em um único script local, sob limites estritos de tempo (`timeoutMs`), quantidade de chamadas (`maxToolCalls`) e bytes de saída (`maxOutputBytes`). |

### B. Bounding de Saída e Managed Tool Output Files (`truncate.ts`)

Para garantir que a saída de comandos de terminal ou leituras de grandes arquivos não esgote a janela de contexto do LLM:

1. **Limites Padrão de Bounding**:
   - Limite de linhas: `MAX_LINES = 2000`.
   - Limite de bytes: `MAX_BYTES = 50 * 1024` (50 KB UTF-8).
2. **Estratégia de Truncamento Unilateral**:
   - Caso o texto da ferramenta ultrapasse qualquer um dos dois limites, o `Truncate.Service` intercepta o resultado.
   - Aplica corte estritamente unilateral conforme a direção configurada (`direction: "head" | "tail"`, padrão `"head"`).
   - Se for `"head"`, preserva as primeiras linhas até o limite e descarta o restante, anexando: `\n\n...<removed> <bytes|lines> truncated...\n\n<hint>`.
3. **Delegação Inteligente ao Subagente Explore**:
   - O truncamento injeta no prompt uma diretriz contextual explícita:
     - Se o agente possui a ferramenta `task`, orienta a despachar o subagente `explore` para consultar o arquivo gerenciado usando `grep` e `read` paginado com offset/limit, advertindo: *"Do NOT read the full file yourself - delegate to save context."*.
     - Caso contrário, instrui o agente principal a usar `grep` ou `read` com offset/limit.
4. **Persistência em Arquivo Gerenciado (`Managed Tool Output File`)**:
   - O conteúdo textual completo e íntegro descartado é gravado em disco no diretório temporário gerenciado (`TRUNCATION_DIR`), sob o nome único `tool_<id>`.
   - Arquivos temporários possuem política de limpeza periódica com expiração após 7 dias (`RETENTION = Duration.days(7)`).

### C. Subagentes Concorrentes (`task.ts`)

A ferramenta `task` fornece execução multiagente robusta:
1. Cria uma sessão filha no banco SQLite vinculada através do campo `parent_id`.
2. **Modo Foreground (Padrão)**: A execução do agente pai é suspensa até que a sessão filha conclua todos os seus turnos. O resultado consolidado é encapsulado em tags XML `<task id="..." state="completed"><task_result>...</task_result></task>`.
3. **Modo Background (`background: true`)**: A sessão filha é despachada para o `BackgroundJob.Service` e executa de forma assíncrona. O agente pai é notificado automaticamente quando o subagente terminar suas operações.
4. **Herança de Políticas**: O subagente herda um conjunto restritivo de permissões derivado do agente pai através de `deriveSubagentSessionPermission(...)`.

---

## 5. Sistema de Snapshots do Repositório e Reversão (Undo / Redo)

O OpenCode fornece um mecanismo nativo de reversão de código sem depender de commits destrutivos no repositório de trabalho do usuário (`packages/opencode/src/snapshot/index.ts` e `packages/opencode/src/session/revert.ts`).

### A. O Repositório Git Sombra (Shadow Git Directory)
- Para cada projeto e worktree, o OpenCode cria um repositório Git isolado em:
  `~/.local/share/opencode/snapshot/<project_id>/<worktree_hash>`
- **Git Alternates (Zero Duplicação de Objetos)**:
  - O repositório sombra grava `objects/info/alternates` apontando para o `.git/objects` do repositório original. Isso permite referenciar blobs existentes sem duplicar armazenamento em disco.
- **Git Plumbing Puro (Zero Commits)**:
  - Não são gerados commits nem movidas referências de branches (`HEAD`, `refs/heads/*`).
  - A cada início de passo (`step-start`), o estado é capturado com `snap.track()`, que executa `git write-tree` para obter o hash SHA-1 da árvore de diretórios.
  - Para calcular diffs do turno (`snap.patch()`), executa `git diff --cached --no-ext-diff <hash> -- .`.
- **Filtro de Arquivos Volumosos**:
  - Arquivos superiores a 2 MB (`limit = 2 * 1024 * 1024`) são automaticamente ignorados e excluídos do snapshot para evitar overhead de I/O.

### B. Mecânica de Reversão (`SessionRevert`)
- **Operação de Reversão (`revert`)**:
  1. O usuário ou agente solicita o rollback informando o `sessionID` e o `messageID` (ou `partID`) alvo.
  2. O `SessionRevert` verifica que a sessão não está em execução (`assertNotBusy`).
  3. Recupera o snapshot registrado e executa restauração atômica via Git Plumbing:
     `git read-tree <snapshot>` seguido de `git checkout-index -a -f`.
  4. O estado dos arquivos no disco físico é restaurado exatamente ao ponto anterior à alteração.
  5. Um registro de reversão é salvo na sessão com os diffs computados e o evento `Session.Event.Diff` é emitido.
- **Operação de Desfazer Reversão (`unrevert`)**:
  - Restaura o snapshot gravado no momento em que a reversão foi ativada, desfazendo o rollback e restabelecendo o código mais recente.

---

## 6. Persistência Relacional, CQRS-lite e Compactação (SQLite + Drizzle ORM)

O OpenCode utiliza um banco relacional **SQLite** com WAL gerenciado via **Drizzle ORM** (`@opencode-ai/effect-drizzle-sqlite`) como única fonte de verdade.

### A. Estrutura do Esquema Relacional e Projeções

```
+--------------------------------------------------------------------------+
| ESQUEMA DE PERSISTÊNCIA RELACIONAL (SQLite & CQRS-lite)                  |
|                                                                          |
|  +------------------+         +---------------------+                    |
|  |     project      |-------->|  project_directory  |                    |
|  | (id, worktree,   | 1:N     | (project_id, dir,   |                    |
|  |  vcs, sandboxes) |         |  strategy, type)    |                    |
|  +------------------+         +---------------------+                    |
|           |                                                              |
|           | 1:N                                                          |
|           v                                                              |
|  +------------------+         +---------------------+                    |
|  |    workspace     |-------->|       session       |                    |
|  | (id, type, name, | 1:N     | (id, project_id,    |                    |
|  |  directory, etc) |         |  parent_id, title,  |                    |
|  +------------------+         |  cost, tokens, etc) |                    |
|                               +----------+----------+                    |
|                                          |                               |
|         +--------------------------------+------------------------+      |
|         |                                |                        |      |
|         | 1:N                            | 1:N                    | 1:1  |
|         v                                v                        v      |
|  +---------------+             +-------------------+    +--------------+ |
|  | session_input |             |      message      |    |session_epoch | |
|  | (id, prompt,  |             | (id, session_id,  |    | (session_id, | |
|  |  delivery,    |             |  data, created_at)|    |  baseline,   | |
|  |  admitted_seq,|             +---------+---------+    |  snapshot)   | |
|  |  promoted_seq)|                       |              +--------------+ |
|  +---------------+                       | 1:N                           |
|                                          v                               |
|  +-----------------------+     +-------------------+                     |
|  |    session_message    |     |       part        |                     |
|  | (id, session_id, type,|     | (id, message_id,  |                     |
|  |  seq, data: JSON)     |     |  session_id, data)|                     |
|  +-----------------------+     +-------------------+                     |
|                                                                          |
|  +-----------------------+     +-------------------+                     |
|  |    event_sequence     |---->|       event       |                     |
|  | (aggregate_id, seq)   | 1:N | (id, aggregate_id,|                     |
|  +-----------------------+     |  seq, type, data) |                     |
|                                +-------------------+                     |
+--------------------------------------------------------------------------+
```

1. **Modelo Duplo (CQRS-lite)**:
   - **Histórico V1 (`message` e `part`)**: Tabela relacional clássica onde cada registro em `part` referencia estritamente `message_id` com deleção em cascata.
   - **Histórico V2 (`session_message`)**: Tabela otimizada onde a mensagem completa é armazenada como documento JSON estruturado na coluna `data`, indexada por `(session_id, seq)` e `(session_id, type, seq)`. Não há dependência de chave estrangeira com a tabela `part`.
2. **Motor de Projeção (`projector.ts`)**:
   - Conforme eventos ocorrem na sessão, o serviço `SessionProjector` consome o fluxo e atualiza as tabelas de projeção (`session_message`, `session`).
   - Consultas de histórico, reversão e renderização (TUI e REST) operam diretamente como `SELECT` indexados nas tabelas de projeção, eliminando o custo de reconstruir agregadores do zero via replay.

### B. Event Sourcing Estrito e Resiliência de Transporte

O subsistema de eventos em `packages/core/src/event.ts` implementa Event Sourcing canônico:
1. **Tabela `event_sequence`**: Mantém o ponteiro sequencial atômico mais recente (`seq: number`) para cada agregador (`aggregate_id`).
2. **Tabela `event`**: Grava o histórico imutável de eventos (`id`, `aggregate_id`, `seq`, `type`, `data`).
3. **Garantia de Entrega sem Perdas (Gapless SSE Replay)**:
   - O endpoint público `sessions.events({ sessionID, after })` aceita o parâmetro de cursor `after`.
   - Ao reconectar após uma queda de conexão de rede, o cliente informa o último número sequencial processado (`after = 42`).
   - O backend executa `readAggregate` consultando `WHERE aggregate_id = :sessionID AND seq > :after ORDER BY seq ASC`, transmitindo imediatamente todos os eventos que o cliente perdeu no período de desconexão.

### C. Compactação de Histórico em Dois Níveis (`compaction.ts`)

O OpenCode resolve a saturação de contexto através de uma estratégia progressiva em dois estágios:

1. **Estágio 1: Pruning Cirúrgico de Ferramentas Antigas**:
   - Antes de invocar o LLM de sumarização, o motor percorre o histórico identificando chamadas de ferramentas concluídas fora do orçamento recente (`preserveRecentBudget`).
   - Registra o timestamp `part.state.time.compacted = Date.now()` e substitui o payload bruto da ferramenta pela string constante:
     `"[Old tool result content cleared]"`
   - Esta limpeza prévia reduz em até 70% os tokens consumidos sem perder a rastreabilidade estrutural dos parâmetros invocados.
2. **Estágio 2: Sumarização Estruturada via LLM**:
   - Aciona o modelo de compactação (pequeno e rápido) utilizando prompt instruído para resumir objetivos alcançados, arquivos tocados e próximos passos.
   - O plugin hook `"experimental.session.compacting"` permite injetar contexto de domínio ou substituir o prompt padrão.
   - Ao concluir, gera uma nova mensagem de continuação sintética durável e avança a linha de base de contexto (`SessionContextEpoch`).

---

## 7. Gerenciamento de Contexto e Linha de Base (`CONTEXT.md` / `context-epoch.ts`)

O módulo `SessionContextEpoch` implementa as regras formais descritas em `CONTEXT.md` para proteger o cache de prompt e garantir previsibilidade nos turnos do modelo.

### A. Invariantes de Linha de Base de Contexto
1. **Verificação Preliminar (`SessionContextEpoch.prepare`)**:
   - O estado atual das fontes de contexto observáveis é avaliado contra o `Context Snapshot` armazenado no banco SQLite.
2. **Três Caminhos de Resolução**:
   - `Unchanged`: Nenhuma fonte de contexto foi modificada. A linha de base durável (`stored.baseline`) e o número de sequência (`stored.baseline_seq`) são reaproveitados verbatim sem invalidar o cache do provedor.
   - `ContextUpdated`: Uma ou mais fontes sofreram alteração durante a sessão. O evento `SessionEvent.ContextUpdated` é publicado contendo o texto da alteração, inserindo uma mensagem de sistema intermediária durável (**`Mid-Conversation System Message`**) no histórico e avançando o snapshot no banco atomicamente.
   - `ReplacementReady`: Uma compactação de sessão ocorreu ou a sessão foi movida para outro diretório. A época anterior é encerrada, uma nova linha de base completa é gravada e uma nova **`Context Epoch`** é inaugurada.

### B. Ciclo de Vida de Entrada: Admissão vs Promoção (`input.ts`)
- **`SessionInput.admit`**: Quando o usuário envia um comando ou texto, a entrada é registrada na tabela `session_input` como um **Admitted Prompt** com `admitted_seq`. Ela ainda não faz parte do histórico visível do modelo de linguagem.
- **`SessionInput.projectPrompted`**: Apenas na fronteira segura de turno (**`Safe Provider-Turn Boundary`**), imediatamente antes da invocação do modelo, o prompt pendente é promovido atomicamente (**`Prompt Promotion`**) para a tabela `session_message` com seu `promoted_seq`, tornando-se visível no histórico do turno.

---

## 8. Abstração de Provedores de LLM e Cache de Prompt

A camada de integração de modelos reside em `packages/llm/` e utiliza o catálogo em `packages/core/src/catalog.ts`.

### A. Normalização de Requisições e Telemetria
- **`LLMRequest` e `LLMResponse`**: Classes canônicas que unificam o formato de mensagens, parâmetros de amostragem (`temperature`, `topP`), definições de ferramentas e limites de tokens para múltiplos provedores (Anthropic, OpenAI, Google Gemini/Vertex, AWS Bedrock, Groq, Mistral, OpenRouter).
- **Telemetria de Uso (`Usage`)**: Captura e normaliza o consumo detalhado:
  - `tokens.input`: Tokens de entrada padrão.
  - `tokens.output`: Tokens gerados pelo assistente.
  - `tokens.reasoning`: Tokens dedicados ao raciocínio interno (*thinking tokens*).
  - `tokens.cache.read`: Tokens recuperados de cache com desconto de custo.
  - `tokens.cache.write`: Tokens gravados no cache de prefixo do provedor.

### B. Política de Cache de Prompt (`cache-policy.ts`)
Para minimizar custos financeiros e latência em conversas longas, o OpenCode aplica a política de cache automática (`CachePolicyObject`):

```typescript
const AUTO: CachePolicyObject = {
  tools: true,                     // Ponto de quebra na última definição de ferramenta
  system: true,                    // Ponto de quebra no final das instruções de sistema
  messages: "latest-user-message", // Ponto de quebra na última mensagem de usuário
}
```

- **Provedores com Cache Implícito**: Provedores como OpenAI e Google Gemini realizam correspondência de prefixo automaticamente; o OpenCode preserva a ordem exata de prefixo sem emitir marcadores sintéticos.
- **Provedores com Marcadores Inline**: Para Anthropic (`anthropic-messages`) e AWS Bedrock (`bedrock-converse`), o módulo injeta explicitamente o cabeçalho efêmero `CacheHint({ type: "ephemeral" })` nos três limites estratégicos definidos na política `AUTO`.

### C. Máquina de Retentativas de Streaming e Resiliência a Overflow (`retry.ts`)
O processador de streaming (`SessionProcessor` e `SessionRetry`) implementa uma máquina de estados robusta para tolerância a falhas transitórias em requisições de LLM:
1. **Política de Backoff Exponencial com Jitter**:
   - `RETRY_INITIAL_DELAY = 2000` ms (2 segundos).
   - `RETRY_BACKOFF_FACTOR = 2`.
   - `RETRY_JITTER_FACTOR = 0.25` (jitter estocástico de 25% para prevenir tempestades de requisições sincronizadas).
   - `RETRY_MAX_RETRIES = 5` (máximo de 5 tentativas).
2. **Respeito a Cabeçalhos Upstream**:
   - Analisa `retry-after-ms` e `retry-after` (em segundos ou timestamp HTTP), respeitando a janela estrita do provedor antes de tentar novamente.
3. **Conversão de ContextOverflow em Auto-Compactação**:
   - Erros de saturação de contexto (`SessionV1.ContextOverflowError`) **não são retentados** via backoff.
   - O processador intercepta o erro e ativa imediatamente `ctx.needsCompaction = true`, engatilhando a máquina de compactação automática da sessão sem falhar o turno do usuário.

---

## 9. Subprocessos, PTY e Protocolo MCP

### A. Subprocessos e PTY (Pseudo-Terminais Interativos)
O subsistema `Pty` (`packages/core/src/pty.ts`) gerencia processos interativos em background:
1. **Multiplexação de Terminais**: Utiliza `@lydell/node-pty` encapsulado em serviços Effect para criar processos com pseudo-terminais reais associados a um `PtyID`.
2. **Buffer Rotativo em Memória**: Mantém um buffer circular de até 2 MB (`BUFFER_LIMIT = 1024 * 1024 * 2`) por terminal ativo.
3. **Anexação por Cursor Absoluto (`AttachInput`)**:
   - Suporta anexação dinâmica através de chamadas WebSocket ou IPC.
   - Permite que novos observadores recebam a reprodução histórica desde um cursor específico (`cursor`), ativando em seguida o stream síncrono de chunks ao vivo via `onData(chunk)`.
4. **Política de Retenção de Terminais Encerrados**:
   - Terminais finalizados permanecem acessíveis para consulta de status, código de saída e buffers até o limite de 25 instâncias (`EXITED_LIMIT = 25`), evitando vazamentos de memória por processos zumbis abandonados.
5. **Segurança contra Hijacking de Terminal**:
   - Abertura de WebSocket para o terminal exige obtenção prévia de ticket temporário (`POST /api/pty/:ptyID/connect-token`) e inclusão do token na URL (`?ticket=...`), além do cabeçalho `x-opencode-ticket`.

### B. Arquitetura Multi-Transporte de MCP (`packages/opencode/src/mcp`)
O OpenCode conecta ferramentas externas através da biblioteca oficial `@modelcontextprotocol/sdk`:
1. **Clientes Multi-Transporte**:
   - `StdioClientTransport`: Executa executáveis MCP locais via pipe `stdin`/`stdout`.
   - `SSEClientTransport`: Conexão com servidores MCP remotos via Server-Sent Events.
   - `StreamableHTTPClientTransport`: Transporte HTTP bidirecional com suporte a streaming contínuo.
2. **Servidor Embutido de Autenticação OAuth (`McpOAuthCallback`)**:
   - Servidor HTTP dedicado na rota `/mcp/oauth/callback` que escuta em porta dedicada para gerenciar trocas de token OAuth de ferramentas MCP terceiras.

---

## 10. Lições e Diretrizes para o Frontal em Rust

A engenharia reversa do backend do OpenCode fornece decisões arquiteturais maduras a serem aproveitadas no projeto `frontal`:

| Subsistema do OpenCode | Implementação no OpenCode | Equivalente Recomendado para o Frontal (Rust) |
| :--- | :--- | :--- |
| **Orquestração Assíncrona** | Effect-TS (`Effect`, `Fiber`, `Scope`) | Tokio Runtime (`tokio::task`, `tokio::select!`, `CancellationToken`) |
| **Banco de Dados** | SQLite WAL via Drizzle ORM (CQRS-lite) | SQLite WAL via `rusqlite` com transações imediatas |
| **Streaming e Eventos** | SSE com sequenciamento `seq` | Broadcast channels (`tokio::sync::broadcast`) e NDJSON pipes |
| **Isolamento de Snapshots** | Shadow Git dir com Git Alternates e Plumbing | Rejeitado para o Frontal: o motor subjacente (`agy`) gerencia modificações de disco; diffs do harness são extraídos diretamente dos eventos NDJSON de ferramentas (`write_to_file`, `replace_file_content`) ou via `git status`/`git diff` sob demanda no workspace. |
| **Bounding de Ferramentas** | Truncamento unilateral + dump em disco de 50 KB | Bounding em streaming via buffer circular + gravação tempfile |
| **Doom Loop Protection** | Limiar de 3 chamadas idênticas consecutivas | Análise de janela deslizante no histórico recente de tool calls |
| **Subprocessos de Terminal** | Node-PTY com buffer de 2 MB | Pipes assíncronos (`tokio::process`) com `LinesCodec` de 16 MB (`portable-pty` reservado como extensão futura para emulador de terminal). |
