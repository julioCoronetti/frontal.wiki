# Especificação Técnica: Arquitetura Geral do OpenCode

Documento técnico de especificação arquitetural, estrutura interna e modelo operacional do **OpenCode** (`github.com/anomalyco/opencode`), obtido via análise estática do código-fonte e documentação formal de domínio (`CONTEXT.md`).

---

## 1. Identificação e Metadados do Sistema

| Atributo | Definição Técnica |
| :--- | :--- |
| **Repositório** | `https://github.com/anomalyco/opencode` |
| **Licença** | MIT |
| **Gerenciador / Runtime** | Bun (`bun@1.3.14`) sob Turborepo (`turbo@2.10.2`) |
| **Linguagem Base** | TypeScript 5.8+ (compilação e typechecking via `tsgo` / `@typescript/native-preview`) |
| **Paradigma Operacional** | Programação Funcional Orientada a Efeitos com **Effect-TS** (`effect@4.0.0-beta.83`) |
| **Camada de Dados / ORM** | **Drizzle ORM** (`drizzle-orm@1.0.0-rc.2`) sobre **SQLite** (`@effect/sql-sqlite-bun`) |
| **Framework de TUI** | **OpenTUI** (`@opentui/core`, `@opentui/solid`, `@opentui/keymap`) + **SolidJS** (`solid-js@1.9.10`) |
| **Motor de Modelos (LLM)** | **Vercel AI SDK** (`ai@6.0.168`) estendido por adaptadores proprietários em `@opencode-ai/llm` |
| **Linters e Validação** | Oxlint (`oxlint@1.60.0`), Prettier (`3.6.2`) |

O OpenCode é um harness agêntico de desenvolvimento projetado sob uma separação estrita entre o motor de execução (Core/Server) e as superfícies de interação (TUI, CLI, Web, Desktop, Extensões de IDE).

---

## 2. Topologia do Monorepo e Divisão de Pacotes

O código-fonte é organizado em um monorepo modular composto por 34 pacotes em `packages/`, com responsabilidades desacopladas:

```
packages/
├── opencode/                  # Ponto de entrada CLI, orquestração de processos e worker thread
├── core/                      # Motor agêntico central, ciclo de contexto, banco e ferramentas
├── tui/                       # Interface de terminal (TUI) em OpenTUI e SolidJS
├── server/                    # Servidor HTTP/SSE headless baseado em Effect HTTP
├── client/                    # Clientes de rede tipados (Promise e Effect API)
├── protocol/                  # Contrato canônico de endpoints, rotas e payloads
├── schema/                    # Schemas estruturais Effect Schema (Schema.Struct)
├── llm/                       # Abstração de provedores LLM, streaming e cache de prompt
├── codemode/                  # Execução segura de código isolado sobre ferramentas tipadas
├── effect-drizzle-sqlite/     # Adaptador de persistência integrando Effect-TS e Drizzle ORM
├── effect-sqlite-node/        # Driver SQLite para ambiente Node
├── plugin/                    # SDK de plugins e host de extensibilidade
├── enterprise/                # Módulos corporativos e autenticação avançada
├── stats/                     # Métricas e telemetria de uso
├── desktop/                   # Aplicação desktop (Tauri/Electron)
├── app/ & web/                # Interface visual web
└── sdks/ & sdk-next/          # SDKs de consumo para desenvolvedores terceiros
```

### Detalhamento dos Pacotes Principais

#### A. `packages/opencode`
- Atua como binário principal (`bin/opencode`) e CLI unificada via `yargs`.
- Gerencia o ciclo de vida dos processos, flags de inicialização, pooling de threads e heap snapshots.
- Contém os subcomandos operacionais:
  - `$0 [project]` (TuiThreadCommand): Inicia a interface TUI completa interativa via Worker Thread.
  - `run`: Execução não-interativa pontual ou modo minimalista linear (`--mini`).
  - `serve`: Sobe o servidor HTTP/SSE headless permanente para acesso remoto ou de IDEs.
  - `attach <url>`: Conecta a interface TUI local a uma instância remota do servidor.
  - `mcp`: Gerenciamento e testes de servidores Model Context Protocol.
  - `acp`: Servidor compatível com o Agent Client Protocol.

#### B. `packages/core`
- Núcleo de regras de negócio, persistência, autorização e orquestração agêntica.
- Implementa o modelo de contexto unificado (`System Context`, `Context Epoch`, `Safe Provider-Turn Boundary`).
- Fornece o `ToolRegistry` centralizado, com bounding e truncamento de saídas de ferramentas.
- Fornece o `Database.Service` (SQLite WAL + Drizzle) e gerencia migrações automáticas.
- Gerencia subprocessos de terminal interativo (`pty.ts`), isolamento de worktrees e Git.

#### C. `packages/tui`
- Interface de usuário em terminal construída com **SolidJS** e primitivas de renderização do **OpenTUI**.
- Utiliza árvore de componentes JSX reativos (`<box>`, `<text>`, `<input>`) com layout baseado em Flexbox para terminal.
- Gerencia roteamento de telas (`Home`, `Session`), paleta de comandos (`CommandPaletteDialog`), lista de sessões (`DialogSessionList`), seleção de modelos e streaming com destaque de sintaxe Shiki (`shiki@4.2.0`).

#### D. `packages/server`
- Servidor headless que implementa a especificação `OpenCodeHttpApi` através de Effect HTTP e Hono.
- Fornece suporte tanto a conexões TCP tradicionais (HTTP/REST e SSE) quanto a transporte em memória (`in-memory fetch`) para consumo sem socket de rede local.
- Fornece endpoints para controle de instâncias, execução de prompts, streaming de eventos e streaming bidirecional de PTYs.

#### E. `packages/schema` e `packages/protocol`
- Camadas puras de contrato sem dependências pesadas de banco de dados, provedores ou runtime de execução.
- `packages/schema`: Define os dados fundamentais através de `Schema.Struct` (`Agent`, `Session`, `Message`, `Part`, `Event`, `Permission`, `Pty`).
- `packages/protocol`: Mapeia endpoints, rotas, códigos de erro e estruturas de envelope de rede (`Page`, `SessionApi`, `PtyApi`).

#### F. `packages/client`
- Biblioteca de cliente gerada automaticamente a partir da especificação `HttpApi`.
- Exportação `/` (raiz): Cliente assíncrono baseado em Promises puras (zero dependência de Effect), voltado para consumidores externos.
- Exportação `/effect`: Cliente nativo em Effect-TS com tipagem funcional de erros e streaming direto via `Stream`.

---

## 3. Modelo Operacional e Arquitetura de Processos

O OpenCode adota um modelo de execução bi-processo/thread para isolar a camada de renderização visual da carga de computação do motor de IA e banco de dados.

```
+-----------------------------------------------------------------------+
| PROCESSO PRINCIPAL (Main Process / TUI)                               |
|                                                                       |
|  [ OpenTUI Engine ] <---> [ SolidJS Reactive Tree ]                   |
|            |                        |                                 |
|            v                        v                                 |
|  [ Terminal Stdout/Stdin ]   [ EventSource / Fetch Adapter ]          |
+-----------------------------------------------------------------------+
                                  |
            Worker IPC RPC        |  client.call("fetch", ...)
          (Worker Message Port)   |  client.on("global.event", ...)
                                  v
+-----------------------------------------------------------------------+
| WORKER THREAD (Backend Worker: packages/opencode/src/cli/tui/worker)  |
|                                                                       |
|  [ Rpc.listen(rpc) ] ---> [ Server.Default().app.fetch() ]            |
|                                     |                                 |
|                  +------------------+------------------+              |
|                  |                                     |              |
|                  v                                     v              |
|         [ Effect-TS Runtime ]                 [ Drizzle SQLite ]      |
|                  |                         (session, event, message)  |
|         +--------+--------+                                           |
|         |                 |                                           |
|         v                 v                                           |
|  [ LLM Adapters ]   [ Tool Registry ]                                 |
|    (AI SDK/gRPC)     (FS, Shell, MCP)                                 |
+-----------------------------------------------------------------------+
```

### A. Comunicação In-Memory via Worker RPC
1. No comando padrão de TUI (`opencode`), o processo principal não abre portas TCP de rede nem sockets UNIX locais desnecessariamente.
2. É instanciada uma `Worker` thread executando `worker.ts`.
3. É estabelecido um canal de RPC assíncrono tipado (`Rpc.client<typeof rpc>(worker)`).
4. O cliente HTTP da TUI conecta-se ao endereço pseudo-interno `http://opencode.internal`:
   - Cada chamada HTTP (`fetch`) é serializada pelo adaptador `createWorkerFetch` e transmitida via `client.call("fetch", ...)`.
   - No worker, a requisição é despachada diretamente para a instância Hono/Effect: `Server.Default().app.fetch(request)`.
   - O stream de eventos globais SSE é despachado via RPC através do evento `global.event`.

### B. Modo Servidor de Rede (`--port` / `--hostname`)
1. Quando parâmetros de rede são fornecidos, o worker inicializa um listener HTTP real via `Server.listen(opts)`.
2. A camada de rede exige autenticação básica ou token através do cabeçalho `Authorization` validado por `ServerAuth`.
3. Permite o desacoplamento físico onde a TUI roda em uma máquina ou terminal local enquanto o motor de execução opera remotamente via `opencode attach <url>`.

### C. Modos de Operação da CLI

| Modo | Comando | Mecânica Operacional |
| :--- | :--- | :--- |
| **TUI Completa** | `opencode [project]` | Sobe a interface OpenTUI rica e isola o motor em Worker Thread. |
| **Mini TUI** | `opencode --mini` | Interface direta em terminal linear com rodapé fixo (*split-footer*), sem alternância de tela completa (*no alt-screen*). |
| **Headless Run** | `opencode run "prompt"` | Execução não-interativa pontual. Executa a tarefa solicitada, transmite deltas no terminal e encerra o processo após o turno. |
| **Headless Server** | `opencode serve` | Servidor HTTP/SSE contínuo em background para conexões remotas, extensões e integrações. |
| **Attach** | `opencode attach <url>` | Conecta uma TUI local a uma instância remota em execução. |
| **Agent Client Protocol** | `opencode acp` | Executa o harness como um servidor padronizado do protocolo ACP. |

---

## 4. O Runtime Effect-TS

O OpenCode utiliza **Effect-TS** (`effect@4.0.0-beta.83`) como espinha dorsal arquitetural em todas as camadas de backend, servidor e orquestração.

### Princípios do Runtime no OpenCode
1. **Tipagem Estrita de Efeitos**: Todas as operações assíncronas e passíveis de falha retornam `Effect<Success, Error, Requirements>`, garantindo tratamento explícito de todas as causas de erro sem exceções `throw` soltas.
2. **Injeção de Dependências Funcional**: Componentes centrais são declarados como classes `Context.Service` (ex: `Database.Service`, `Config.Service`, `LLM.Service`, `ToolRegistry.Service`), combinados deterministicamente através de `Layer`.
3. **Gerenciamento Determinístico de Ciclo de Vida (`Scope`)**:
   - Recursos como conexões SQLite, workers, processos filhos PTY e streams HTTP são alocados dentro de um `Scope.Scope`.
   - O encerramento do escopo fecha e limpa todos os recursos subordinados atomicamente, eliminando vazamentos de processos órfãos.
4. **Concorrência Estruturada**: Utilização de *Fibers* leves para background jobs, cancelamento cooperativo através de `Deferred` e `Latch`.

---

## 5. Gestão de Contexto e Ciclo de Sessão (`CONTEXT.md`)

O OpenCode implementa uma especificação rigorosa de montagem de contexto e gerenciamento de turnos denominada **Session Runtime**.

### Conceitos Canônicos de Domínio

| Conceito | Definição Técnica |
| :--- | :--- |
| **System Context** | A coleção estruturada de fatos contextuais apresentados ao modelo como instruções iniciais e atualizações cronológicas. |
| **Session History** | A conversa cronológica projetada para um turno do provedor após aplicar os cortes de compactação e a época de contexto ativa. |
| **Context Source** | Uma fonte de dados tipada e observada independentemente (ex: regras em `AGENTS.md`, data/hora do sistema, status do Git, skills ativas). Cada fonte possui chave estável, codec JSON e renderizadores puros. |
| **Baseline System Context** | O texto completo de contexto renderizado no início de uma época (`Context Epoch`), preservado duravelmente como prefixo imutável para **Prompt Caching** no provedor. |
| **Context Epoch** | O intervalo durante o qual uma linha de base permanece válida e imutável. Encerra-se apenas após compactação, mudança de diretório ou quebra incompatível de baseline. |
| **Context Snapshot** | Estado JSON oculto do modelo utilizado para comparar cada `Context Source` com o valor admitido no último turno e detectar divergências. |
| **Safe Provider-Turn Boundary** | Ponto imediatamente anterior à chamada do modelo onde mudanças contextuais são admitidas de forma determinística. |
| **Admitted Prompt** | Um prompt de usuário aceito na caixa de entrada da sessão (*inbox*), mas ainda não adicionado ao histórico visível do modelo. |
| **Prompt Promotion** | Transição atômica que consome uma entrada pendente e anexa a mensagem de usuário ao histórico da sessão (`Session History`). |
| **Mid-Conversation System Message** | Mensagem de sistema durável injetada no histórico cronológico informando ao modelo a mudança de estado de uma `Context Source` alterada durante a sessão. |
| **Session Drain** | Span de execução local que drena prompts elegíveis e executa turnos até que a sessão fique ociosa. |

### Invariantes de Contexto e Execução
1. **Admissão Preguiçosa (Lazy Admission)**: Fontes de contexto alteradas nunca acordam sessões ociosas. A checagem de alterações só ocorre na fronteira segura de turno (`Safe Provider-Turn Boundary`).
2. **Imutabilidade da Linha de Base**: O `Baseline System Context` nunca é recalculado dinamicamente dentro da mesma época de contexto, garantindo máximo aproveitamento de cache de prefixo do provedor LLM.
3. **Isolamento de Erros de Entrada**: Se a preparação inicial de contexto falhar, a promoção de input é suspensa, mantendo o prompt do usuário no estado pendente sem corromper o histórico da sessão.

---

## 6. Persistência de Dados e Esquema Relacional (SQLite)

Diferente do `agy`, que utiliza arquivos JSON em disco e um banco leve para sumários, o OpenCode utiliza um banco relacional **SQLite** com WAL como fonte primária da verdade para toda a sessão, estruturado via **Drizzle ORM**.

### Tabelas Principais do Esquema

```
+--------------------------------------------------------------------------+
| ESQUEMA RELACIONAL DO OPENCODE (SQLite & CQRS-lite)                      |
|                                                                          |
|  +------------------+        +------------------+        +-------------+ |
|  |     project      |------->|    workspace     |------->|   session   | |
|  | (id, worktree,   | 1:N    | (id, type, name, | 1:N    | (id, title, | |
|  |  vcs, sandboxes) |        |  directory, etc) |        |  slug, cost)| |
|  +------------------+        +------------------+        +------+------+ |
|                                                                 |        |
|                                                                 | 1:N    |
|        +--------------------------------------------------------+        |
|        |                     |                    |                      |
|        v                     v                    v                      |
|  +-------------+     +---------------+    +------------------------+     |
|  |   message   |     | session_input |    |  session_context_epoch |     |
|  | (id, data,  |     | (id, prompt,  |    | (session_id, baseline, |     |
|  |  created_at)|     |  delivery,    |    |  snapshot, seq)        |     |
|  +------+------+     |  promoted_seq)|    +------------------------+     |
|         |            +---------------+                                   |
|         | 1:N                                                            |
|         v                                                                |
|  +-------------+     +-----------------------+    +--------------------+ |
|  |    part     |     |    session_message    |    |   event_sequence   | |
|  | (id, data,  |     | (id, session_id, type,|    | (aggregate_id, seq,| |
|  |  message_id)|     |  seq, data: JSON)     |    |  owner_id)         | |
|  +-------------+     +-----------------------+    +---------+----------+ |
|                                                             |            |
|                                                             | 1:N        |
|                                                             v            |
|                                                   +--------------------+ |
|                                                   |       event        | |
|                                                   | (id, aggregate_id, | |
|                                                   |  seq, type, data)  | |
|                                                   +--------------------+ |
+--------------------------------------------------------------------------+
```

1. **`session`**: Armazena metadados da sessão, projeto associado, diretório de trabalho, tokens consumidos e custos monetários acumulados.
2. **`session_input`**: Fila de entrada de prompts pendentes e registrados.
3. **`session_context_epoch`**: Rastreia a linha de base de contexto ativa e o snapshot associado para controle de cache.
4. **Modelo Relacional Dual (CQRS-lite)**:
   - **Histórico V1 (`message` e `part`)**: A tabela `part` referencia `message.id` via chave estrangeira em cascata, decompondo mensagens em partes individuais (`TextPart`, `ToolPart`, `ReasoningPart`, `FilePart`).
   - **Histórico V2 (`session_message`)**: Armazena a mensagem consolidada com seu número sequencial (`seq`) e o payload completo serializado em formato JSON tipado na coluna `data`. Não possui chave estrangeira para `part`.
   - **Motor de Projeção (`projector.ts`)**: Conforme eventos brutos ocorrem, o projetor atualiza as tabelas de projeção (`session_message`, `session`). Consultas de leitura (API e TUI) operam diretamente sobre essas tabelas projetadas, dispensando replays custosos de eventos.
5. **`event_sequence` e `event`**: Arquitetura orientada a Event Sourcing estrito. Todos os eventos gerados possuem identificadores sequenciais monótonos (`seq`), permitindo replicação gapless e reconexão segura via SSE através do cursor `after`.

---

## 7. Sistema de Ferramentas e Bounding de Saída

O OpenCode fornece um catálogo nativo de ferramentas executadas localmente pelo `ToolRegistry`:

| Ferramenta | Finalidade Técnica |
| :--- | :--- |
| `read` | Leitura de arquivos com offset e limites de linhas. |
| `write` | Criação e escrita de arquivos completos. |
| `edit` | Substituição exata de blocos de texto contíguos. |
| `apply_patch` | Aplicação de diffs unificados no repositório. |
| `shell` | Execução assíncrona de comandos de terminal com captura de buffers. |
| `glob` / `grep` | Busca estruturada de arquivos por padrão e regex. |
| `lsp` | Integração direta com Language Server Protocol (definições, referências, diagnósticos). |
| `task` | Invocação e delegação de subtarefas para subagentes concorrentes. |
| `skill` | Descoberta e execução dinâmica de skills registradas. |
| `question` | Exibição de perguntas interativas para o usuário. |
| `plan_enter` / `plan_exit` | Transição de modos de planejamento estruturado. |
| `webfetch` / `websearch` | Consulta e scraping de conteúdo web. |
| `code-mode` (`execute`) | Interpretador TypeScript confinado (`@opencode-ai/codemode`) para encadear múltiplas ferramentas MCP em um único script local sob limites de tempo e chamadas. |

### Política de Truncamento e Managed Tool Output Files
- Para impedir a saturação descontrolada da janela de contexto, saídas textuais excessivas são interceptadas pelo `Truncate.Service` (`packages/opencode/src/tool/truncate.ts`).
- Limites padrão: `maxLines = 2000` linhas ou `maxBytes = 50 * 1024` (50 KB UTF-8).
- **Truncamento Unilateral**: O truncamento opera com direção explícita (`direction: "head" | "tail"`, padrão `"head"`). Se ultrapassar os limites, preserva estritamente o início (ou fim), descartando o restante e anexando a contagem de linhas/bytes omitidos.
- **Delegação ao Subagente Explore**: O truncamento injeta no retorno da ferramenta uma instrução explícita ao modelo: se a ferramenta `task` estiver disponível, o modelo é instruído a despachar o subagente `explore` para consultar o arquivo gerenciado usando `grep` e `read` paginado com offset/limit, prevenindo o esgotamento do contexto principal.
- **Managed Tool Output File**: O conteúdo integral descartado é gravado em disco sob o diretório temporário gerenciado (`tool_<id>`), com expiração automática após 7 dias.

---

## 8. Modelo de Segurança, Políticas e Agentes

A execução de ações no OpenCode é estritamente regulada pelo motor de autorização baseado em regras (`PermissionV1.Ruleset`):

### Políticas Granulares
- Cada ferramenta e recurso pode receber um dos três níveis de política:
  - `allow`: Execução automática e autônoma.
  - `ask`: Interrupção da execução para solicitação de confirmação explícita ao usuário.
  - `deny`: Bloqueio imediato da operação com notificação de recusa ao modelo.

### Regras Defensivas Padrão
1. **Proteção de Segredos**: Leitura de arquivos `.env` ou correlatos é interceptada como `ask`.
2. **Isolamento de Escopo**: Acesso a diretórios fora do worktree do projeto é interceptado como `ask`.
3. **Doom Loop Protection**: Se o modelo tentar executar repetidamente a mesma ferramenta com falha consecutiva (limite padrão = 3), a execução é pausada para confirmação manual do usuário.

### Perfis de Agentes Nativos

| Agente | Tipo | Perfil de Acesso e Permissões |
| :--- | :--- | :--- |
| `build` | Primário (Default) | Execução completa com ferramentas de edição, escrita e terminal ativadas conforme permissões gerais. |
| `plan` | Primário | Modo de análise arquitetural. Todas as ferramentas de edição de código são desativadas (`deny`); escrita restrita a `.opencode/plans/*.md`. |
| `general` | Subagente | Agente utilitário para tarefas concorrentes e pesquisas delegadas pelo agente principal via ferramenta `task`. |
| `explore` | Subagente | Agente somente leitura para exploração rápida de repositórios e busca de documentação. |

### Segurança de Transporte de PTY (WebSockets Anti-Hijacking)
Para mitigar riscos de sequestro de terminal (Cross-Site WebSocket Hijacking):
1. **Handshake via Ticket Temporário**: Clientes da TUI ou web não se conectam diretamente ao socket do PTY. Requerem uma chamada prévia autenticada: `POST /api/pty/:ptyID/connect-token`.
2. **Validação Estrita de Origem e Token**: A rota de upgrade do WebSocket (`GET /pty/:ptyID/connect?ticket=...`) valida a presença do ticket em memória e o cabeçalho interno `x-opencode-ticket`, rejeitando requisições sem credencial ou com CORS inválido.

### Ciclo de Extensibilidade e Hooks de Plugins (`@opencode-ai/plugin`)
O OpenCode expõe um ciclo de interceptação programática via interface `Hooks`:
- `"chat.params"`: Modificação dinâmica dos parâmetros do LLM (`temperature`, `topP`, `topK`, `maxOutputTokens`) antes do despacho do turno.
- `"chat.headers"`: Injeção de headers HTTP adicionais para requisições a provedores de modelos.
- `"permission.ask"`: Interceptação e decisão programática sobre pedidos de autorização de ferramentas.
- `"shell.env"`: Injeção de variáveis de ambiente personalizadas em subprocessos de terminal gerados pela ferramenta `shell` ou PTY.
- `"experimental.session.compacting"`: Injeção de contexto específico de domínio antes do início da compactação de histórico por LLM.
- `"experimental.compaction.autocontinue"`: Habilitação ou supressão da mensagem sintética de continuação do usuário após compactação bem-sucedida.
- `"tool.definition"`: Reescrita dinâmica de descrições e esquemas de parâmetros das ferramentas expostas ao modelo.

### Arquitetura MCP Multi-Transporte e Fluxo OAuth
O subsistema de Model Context Protocol (`packages/opencode/src/mcp`) suporta múltiplos transportes de comunicação:
1. `StdioClientTransport`: Comunicação com binários locais via `stdin`/`stdout`.
2. `SSEClientTransport`: Conexão com servidores MCP remotos via Server-Sent Events.
3. `StreamableHTTPClientTransport`: Transporte HTTP streaming de baixa latência.
4. **Servidor Embutido de OAuth Callback**: O OpenCode inicializa um listener HTTP embutido (`/mcp/oauth/callback`) em porta configurável para receber redirecionamentos de autorização de ferramentas MCP remotas, capturando tokens de acesso e refresh automaticamente.

---

## 9. Análise Comparativa Direta: OpenCode vs Agy

| Dimensão Técnica | Antigravity CLI (`agy`) | OpenCode |
| :--- | :--- | :--- |
| **Linguagem / Stack** | Go (binário único ELF compilado) | TypeScript sobre Bun (Node-compatible) |
| **Arquitetura Geral** | Monólito em Go com gRPC interno | Monorepo modular (Turborepo) com Effect-TS |
| **Modelo do Harness** | Subprocesso que emite NDJSON via pipes | Servidor HTTP/SSE completo (em rede ou in-memory) |
| **Interface de Usuário** | Bubble Tea v2 (Elm Architecture / TEA) | OpenTUI + SolidJS (reatividade fina, JSX e Flexbox) |
| **Protocolo de Comunicação** | NDJSON no `stdin`/`stdout` (`stream-json`) | REST / SSE tipado (`HttpApi` com schemas Effect) |
| **Gestão de Processos** | Single Process com Process Group POSIX | Bi-Processo (Main TUI + Worker Thread via RPC) |
| **Banco de Dados** | SQLite WAL para sumários (`conversation_summaries.db`) | SQLite WAL com Drizzle ORM como storage primário completo |
| **Gestão de Contexto** | Montagem sob demanda com `promptcacheorder` | `System Context`, `Context Epoch` e `Mid-Conversation Messages` |
| **Extensibilidade** | Skills locais e regras declarativas | Plugins JavaScript/TypeScript, MCP e SDK extensível |
| **Segurança** | Policy Guardian interno com checagem de risco | Ruleset granular declarativo (`allow` / `ask` / `deny`) |

---

## 10. Implicações Técnicas para o Frontal em Rust

A análise da arquitetura do OpenCode fornece parâmetros arquiteturais vitais para a reescrita do `frontal`:

1. **Separação Rigorosa de Domínios**:
   - Manter o núcleo de parsing de protocolo (`stream-json`) e orquestração de subprocessos totalmente desacoplado da engine de apresentação do terminal.
2. **Reatividade e State Machine**:
   - O uso de uma máquina de estados explícita para o ciclo de sessões e eventos com sequenciamento estrito (`seq`) previne inconsistências de renderização em turnos complexos com streaming intensivo.
3. **Resiliência de Processos Filhos**:
   - Tanto o OpenCode quanto o `agy` tratam subprocessos com extrema cautela (encapsulamento em workers ou grupos de processo POSIX `setpgid`). O `frontal` deve adotar gerenciamento assíncrono via `tokio::process` com descarte limpo de processos ao sinal de interrupção.
4. **Isolamento de Cache de Contexto**:
   - Preservar prefixos imutáveis de prompt reduz o custo de tokens e acelera drasticamente as respostas do modelo em sessões longas.
