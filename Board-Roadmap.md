# Planejamento Arquitetural, Stack e Roadmap do Frontal

Documento oficial de especificação técnica da arquitetura, ecossistema de crates em Rust e fases de implementação do **Frontal**, consolidado após a engenharia reversa exaustiva do **Antigravity CLI (`agy`)** e do **OpenCode**.

---

## 1. Visão Geral e Objetivos de Engenharia

O Frontal é um harness de terminal (TUI) de alta performance escrito em **Rust**, projetado para desacoplar a interface visual da execução de modelos agênticos, consumindo o protocolo `stream-json` emitido via pipes (`stdin`/`stdout`) pelo Antigravity CLI (`agy`) e motores compatíveis.

### Metas Estratégicas
- **Latência Zero e 60 FPS Estáveis**: Eliminar travamentos de interface, quebras de scrollback e quedas de framerate durante fluxos massivos de streaming de tokens.
- **Isolamento de Processos**: Desacoplamento estrito entre o ciclo de vida do motor de IA (subprocesso) e a camada de renderização do terminal.
- **Ergonomia Visual Superior**: Incorporar a solidez de terminal do `agy` aliada à riqueza de apresentação do OpenCode (cards dedicados de ferramentas, blocos colapsáveis de raciocínio, pílulas de contexto e múltiplos painéis responsivos).
- **Consumo Mínimo de Recursos**: Binário compilado único em Rust com zero dependências externas de runtime (sem V8, Bun, Python ou Node).

---

## 2. Stack Tecnológica Oficial (Rust)

A seleção de crates foi rigorosamente avaliada para garantir velocidade de compilação, estabilidade e aderência às demandas de um harness de terminal em streaming contínuo.

### A. Tabela Oficial de Crates

| Camada Arquitetural | Crate / Biblioteca | Versão / Configuração | Papel e Justificativa Técnica |
| :--- | :--- | :--- | :--- |
| **Apresentação & TUI** | `ratatui` | `latest` (recursos base) | Motor de renderização em *immediate-mode* com double-buffering e layout determinístico via `Rect`. |
| **Backend de Terminal** | `crossterm` | `latest` (`event-stream`) | Manipulação de modo raw, suporte a TrueColor (24-bit), Kitty Keyboard Protocol e diff de células em microssegundos. |
| **Async Runtime & IPC** | `tokio` | `1.x` (`full`) | Runtime assíncrono para orquestração de subprocessos (`tokio::process`), canais IPC (`mpsc`, `broadcast`) e temporizadores. |
| **Leitura de Pipes** | `tokio-util` | `0.7.x` (`codec`) | Decodificação contínua via `LinesCodec::new_with_max_length(16 * 1024 * 1024)` para prevenção de alocação descontrolada e buffer overflow. |
| **Serialização** | `serde`, `serde_json` | `1.x` (`derive`) | Deserialização tipada de payloads `stream-json` e modelagem da máquina de estados do protocolo. |
| **Editor de Prompt** | `ropey` + Token Registry | `1.x` (custom buffer) | Buffer de texto baseado em árvore B-Tree (Rope) para edição rápida, suporte a menções atômicas (`@`, `/`) e colapso de pastes longos. |
| **Parsing de Markdown** | `pulldown-cmark` | `0.12.x` (stream parser) | Parser de eventos CommonMark de alto desempenho para montagem modular da árvore de mensagens (`MessageBlock`). |
| **Realce de Sintaxe** | `syntect` | `5.x` (`default-fancy`) | Destaque sintático incremental por linha (`HighlightLines`) com 150+ gramáticas embutidas sem compilação de bibliotecas C. |
| **Persistência Local** | `rusqlite` | `0.32.x` (`bundled`) | SQLite embutido configurado em modo WAL para histórico de comandos, metadados de sessões e cache local. |
| **Área de Transferência** | `arboard` + OSC 52 | `3.x` | Acesso nativo ao clipboard do sistema operacional com escape sequence OSC 52 para ambientes remotos (SSH). |
| **Terminal Virtual (PTY)** | `portable-pty` | `0.8.x` (escopo futuro) | Extensão opcional futura caso seja integrado um emulador de terminal interativo embutido (fora do MVP Fases 1–4). |

---

### B. Decisões Críticas de Troca de Ferramentas (Pós-Auditoria)

1. **Substituição de `tui-textarea` por `ropey` + Token Registry Próprio**:
   - *Limitação do `tui-textarea`*: Baseado em `Vec<String>` simples com estilização restrita a regex. Não possui representação nativa de **tokens semânticos atômicos** (pílulas de contexto `@arquivo`, referências de linha `main.rs#10-25` ou comandos `/cmd` que devem ser navegados e deletados como um único caractere).
   - *Limitação em Pastes Longos*: Inserções volumosas (> 5 linhas) no `tui-textarea` deslocam e deformam o layout do terminal. Manter centenas de linhas coladas diretamente no buffer enquanto são ocultadas na tela causaria divergência entre os índices de caractere/linha do Rope e a posição real do cursor.
   - *Solução Adotada*: Criação de uma struct dedicada `PromptEditor` utilizando a crate `ropey` associada a uma tabela de extmarks. Textos colados longos (> 5 linhas) são armazenados em um `HashMap<PasteId, String>` fora do `Rope`, inserindo no buffer apenas o token atômico visual `[Pasted #id: ~N lines]`. O payload bruto é reexpandido de forma transparente apenas na montagem da mensagem JSON enviada ao `stdin` do `agy`.

2. **Substituição de `ratatui-markdown` por Integração Direta com `pulldown-cmark`**:
   - *Limitação de crates prontas*: `ratatui-markdown` e similares geram uma estrutura estática `ratatui::text::Text` monolítica. Elas recalculam todo o documento a cada alteração e não suportam:
     - Streaming incremental de tokens delta.
     - Blocos colapsáveis de raciocínio interno (*thought blocks*).
     - Cards dinâmicos de chamada de ferramentas com status visual (`running`, `completed`, `error`).
   - *Solução Adotada*: Consumo direto dos eventos SAX do `pulldown-cmark` gerando uma árvore interna de blocos tipados (`enum MessageBlock { Text, Code, ToolCall, Thought }`), renderizados e cacheados individualmente.

3. **Manutenção do `syntect` (Rejeição de Tree-sitter em Rust)**:
   - *Avaliação do OpenCode*: O OpenCode utiliza Tree-sitter WASM porque o runtime Bun executa módulos WebAssembly sem compilação de código nativo C.
   - *Custo em Rust*: No Rust, o uso de gramáticas nativas Tree-sitter exigiria incluir mais de 30 crates `tree-sitter-*`, cada uma demandando compilação de código C via `cc` no build. Isso inflaria dramaticamente os tempos de compilação e quebraria a portabilidade entre plataformas.
   - *Vantagem do `syntect`*: Empacota gramáticas Sublime em binário serializado rápido, processando realce sintático incrementalmente linha a linha com zero overhead de compilador C.

---

## 3. Diretrizes Arquiteturais e Padrões de Engenharia

A análise cruzada entre a simplicidade do `agy` e a sofisticação do `opencode` define com precisão os limites arquiteturais do Frontal.

```
+-------------------------------------------------------------------------------+
| FLUXO ARQUITETURAL DO FRONTAL (Rust Engine)                                  |
|                                                                               |
|   +-----------------------+                                                   |
|   |  Subprocesso agy /    |                                                   |
|   |  stream-json Engine   |                                                   |
|   +-----------+-----------+                                                   |
|               | stdout (NDJSON stream)                                        |
|               v                                                               |
|   +-----------------------+     tokio::sync::mpsc                             |
|   |   tokio::process &    |----------------------------+                      |
|   |   LinesCodec Decoder  |                            |                      |
|   +-----------------------+                            v                      |
|                                             +--------------------+            |
|   +-----------------------+  Input Events   |     AppState       |            |
|   |  Crossterm Event Loop |---------------->| (State Machine &   |            |
|   |  (Key / Mouse / Resize|                 |  Render Cache)     |            |
|   +-----------------------+                 +---------+----------+            |
|                                                       |                       |
|                                                       | 60 FPS Debounced      |
|                                                       v                       |
|                                             +--------------------+            |
|                                             |  Ratatui Terminal  |            |
|                                             |  Double-Buffer     |            |
|                                             +--------------------+            |
+-------------------------------------------------------------------------------+
```

### A. O que NÃO Devemos Adotar do OpenCode (Anti-Patterns para o Frontal)
1. **Servidor HTTP/SSE In-Memory**: O OpenCode precisou de um servidor HTTP/SSE interno para unificar suas superfícies Web, Desktop e TUI. O Frontal é um harness focado em terminal e interage com o `agy` diretamente via pipes de processo. A adoção de HTTP/SSE traria risco de portas, overhead de serialização e vulnerabilidades de rede desnecessárias.
2. **Git Sombra no Terminal**: O OpenCode executa Git Plumbing (`write-tree`, `alternates`) porque é o próprio motor executor de ferramentas. No Frontal, o motor subjacente (`agy`) já é responsável pelo isolamento e modificação do sistema de arquivos. Recriar snapshots Git no harness causaria I/O concorrente desnecessário.
3. **CQRS e Event Sourcing Pesado**: O sequenciamento estrito (`seq`) e tabelas de projeção relacionais pesadas são desnecessárias para um harness de terminal. O Frontal utilizará SQLite de forma leve para metadados e histórico.

### B. O que Devemos Adotar do OpenCode e do Agy
1. **Cache de Renderização em Dois Níveis (Render Memoization)**:
   - Jamais processar Markdown ou realce de sintaxe dentro do closure de desenho `terminal.draw()`.
   - **Nível 1 (Semântico / Imutável):** Mensagens finalizadas são convertidas em uma AST interna de blocos (`Vec<MessageBlock>`), com tokens sintáticos do `syntect` gerados uma única vez, independentemente da largura do terminal.
   - **Nível 2 (Visual / Dependente do Viewport):** Cache visual `RenderedTurnCache { width: u16, revision: u64, visual_lines: Vec<Line<'static>> }`. As linhas são quebradas e cacheadas apenas para a largura atual `width`. O recálculo só é disparado sob evento de redimensionamento (`SIGWINCH` / `area.width != cached.width`) ou alteração de estado colapsado (quando o usuário expande/recolhe blocos de raciocínio ou ferramentas, incrementando `revision`).
   - Apenas o turno ativo em streaming processa deltas incrementais. Isso garante custo de desenho $O(1)$ e 60 FPS contínuos, sem recálculo repetido de word-wrapping no loop de renderização.
2. **Sticky Scroll Inteligente**:
   - O viewport permanece ancorado na última linha durante o streaming de tokens.
   - Caso o usuário utilize o mouse wheel ou teclas de navegação para subir no histórico, a ancoragem é desativada imediatamente.
   - Ao rolar de volta para o final da conversa, a ancoragem automática é restaurada.
3. **Colapso Inteligente de Pastes Volumosos**:
   - Inserções de texto na área de transferência com mais de 5 linhas são compactadas visualmente em uma pílula `[Pasted #id: ~N lines]`, preservando o buffer integral em memória e evitando distorções no terminal.
4. **Blindagem e Limpeza Estrita de Subprocessos**:
   - Configuração de liderança de grupo (`setpgid(0, 0)` via `std::os::unix::process::CommandExt::process_group(0)`).
   - No `pre_exec` do subprocesso `agy`, invocar `libc::prctl(libc::PR_SET_PDEATHSIG, libc::SIGTERM)`. Para blindar contra race conditions no boot, validar imediatamente: `if libc::getppid() != parent_pid { libc::_exit(1); }`.
   - O disparo de subprocessos deve ocorrer sempre na thread principal de orquestração do harness (nunca em worker threads efêmeras do Tokio onde `PR_SET_PDEATHSIG` ficaria vinculado a um TID descartável).
   - Registro de hook de pânico (`std::panic::set_hook`) no Frontal que restaura o terminal (`disable_raw_mode`, `LeaveAlternateScreen`) e despacha `killpg(pgid, SIGTERM)` antes de abortar o processo mestre.

---

## 4. Roadmap de Fases de Implementação

O desenvolvimento do Frontal está estruturado em quatro fases incrementais, guiadas pelos princípios de simplicidade, estabilidade e verificação contínua.

### Fase 1: Fundação, Protocolo e IPC Headless (MVP Engine)
- [ ] Configuração do workspace Cargo, linters (`clippy`) e formatação (`rustfmt`).
- [ ] Orquestração do subprocesso `agy` com flags de inicialização (`stream-json`).
- [ ] Gerenciamento assíncrono de pipes `stdin`/`stdout`/`stderr` via `tokio::process`.
- [ ] Leitura e decodificação de stream NDJSON utilizando `tokio-util::codec::LinesCodec`.
- [ ] Tipagem e deserialização serde dos eventos do protocolo `stream-json`.
- [ ] Tratamento estrito de sinais POSIX (`SIGINT`, `SIGTERM`, `SIGWINCH`) e encerramento limpo de processos filhos.

### Fase 2: Viewport da Conversa e Streaming Reativo
- [ ] Inicialização e desmontagem limpa do modo raw com `crossterm` e `ratatui`.
- [ ] Loop de eventos com taxa desacoplada (renderização debounced a 60 FPS).
- [ ] Implementação do viewport com histórico e algoritmo de `Sticky Scroll`.
- [ ] Pipeline incremental de Markdown (`pulldown-cmark`) com cache de spans em memória.
- [ ] Realce sintático de blocos de código via `syntect`.
- [ ] Renderização de cards de ferramentas com status visual (`running`, `completed`, `error`).
- [ ] Suporte a blocos colapsáveis de raciocínio (*thoughts*).

### Fase 3: Editor de Prompt com Tokens Semânticos e Autocomplete
- [ ] Implementação do buffer de edição multilinha sobre `ropey`.
- [ ] Sistema de extmarks/tokens para inserção atômica de menções (`@file`, `/cmd`).
- [ ] Interceptação de grandes blocos de texto colado com colapso em pílula `[Pasted ~N lines]`.
- [ ] Popup flutuante de autocomplete posicionado dinamicamente acima da caixa de digitação.
- [ ] Histórico de entradas navegável com persistência leve em SQLite (`rusqlite`).
- [ ] Integração com clipboard do sistema operacional (`arboard` com fallback para escape sequence OSC 52).

### Fase 4: Abas Multissessão, Diálogos Modais e Ergonomia Avançada
- [ ] Gerenciamento de abas e alternância de múltiplas sessões simultâneas (`Alt+1` a `Alt+9`).
- [ ] Pilha de diálogos modais flutuantes com backdrop translúcido e foco exclusivo (`Escape` para fechar).
- [ ] Modal de alternância de modelos e parâmetros de raciocínio.
- [ ] Paleta de comandos rápida (`Ctrl+P`).
- [ ] Visualizador de diffs integrado com navegação entre arquivos e blocos.
- [ ] Notificações sensoriais (terminal bell e OSC 9 / OSC 777 para background tasks).

---

## 5. Especificações de Recursos Futuros (RFCs & Extensibilidade)

### A. Roteamento de Modelos Específicos para Subagentes (Process-Level Agent Routing)

#### 1. Diagnóstico e Limitação do Mecanismo Atual (`agy`)
No Antigravity CLI original, o disparo de subagentes é bloqueado em quatro tiers abstratos:
- O schema da ferramenta `invoke_subagent` valida estritamente o enum: `["inherit", "flash_lite", "flash", "pro"]`.
- O binário Go rejeita explicitamente qualquer identificador livre com o erro interno:
  `agent: model must be 'inherit', 'flash_lite', 'flash', or 'pro', got %q`.
- Isso impede que o operador ou o agente escolham modelos específicos disponíveis no ecossistema (por exemplo, `claude-sonnet-5-5-high`, `gemini-3.8-flash-high`, ou checkpoints específicos listados por `agy models`).

#### 2. Arquitetura da Solução no Frontal (Rust Harness)
Como o binário Go do `agy` processa chamadas de ferramentas internamente e rejeita modelos fora de `["inherit", "flash_lite", "flash", "pro"]` antes que qualquer IPC atinja o harness, a interceptação transparente da tool `invoke_subagent` interna não é viável. A solução do Frontal utiliza duas vias determinísticas e desacopladas:

1. **Despacho Direto via Interface do Frontal (UI & Prompt Triggers)**:
   - O operador ou atalhos na TUI invocam subagentes explicitamente via menções no prompt (ex.: `@researcher <tarefa>` ou `/agent researcher <tarefa>`).
   - O Frontal (`SubprocessSupervisor`) instancia um processo filho via `tokio::process::Command` executando `agy --input-format stream-json --output-format stream-json --model <profile.model> --mode <profile.mode> --effort <profile.effort>`.
   - A saída NDJSON do subagente é roteada para uma aba em segundo plano ou painel de tarefas no Frontal, e seu resultado final pode ser injetado de volta no contexto do turno principal.

2. **Servidor MCP Local do Frontal (`frontal_delegate`)**:
   - O Frontal expõe um servidor MCP local leve via pipes stdio, registrado na configuração do `agy` (`agy mcp add frontal stdio ...`).
   - Esse MCP expõe a ferramenta `delegate_agent(role: string, prompt: string)`.
   - Quando o LLM orquestrador decide delegar trabalho, ele invoca a ferramenta MCP do Frontal (em vez do `invoke_subagent` nativo do `agy`), permitindo o roteamento dinâmico para os perfis configurados no `.frontal/agents.toml`.

2. **Perfis Declarativos de Agentes (`.frontal/agents.toml`)**:
   O Frontal permitirá configurar perfis de agentes no repositório (`./.frontal/agents.toml`) ou globalmente (`~/.frontal/agents.toml`):
   ```toml
   [agents.researcher]
   model = "gemini-3.8-flash-high"
   effort = "medium"
   mode = "plan"
   description = "Exploração rápida e leitura de código"

   [agents.reviewer]
   model = "claude-sonnet-5-5-high"
   effort = "high"
   description = "Revisão rigorosa de código e testes adversariais"

   [agents.fast-linter]
   model = "gemini-3.8-flash-low"
   effort = "low"
   description = "Validação pontual de lint e tipagem"
   ```

3. **Salvaguardas de Engenharia Obrigatórias**:
   - **Controle de Concorrência (`tokio::sync::Semaphore`)**: Cada instância de subprocesso consome memória (~50–150 MB). O harness limitará execuções concorrentes a um teto seguro (ex: 2 a 4 subagentes simultâneos).
   - **Prevenção de Processos Zumbis**: Aplicação de `PR_SET_PDEATHSIG` (Linux) e grupos de processo POSIX (`setpgid`/`killpg`) para garantir que o encerramento do Frontal finalize todos os subagentes filhos imediatamente.
   - **Isolamento de Estado**: Cada subagente operará sob um ID de conversa dedicado para evitar conflitos de gravação concorrente no SQLite (`conversation_summaries.db`). Subagentes paralelos devem rodar em modo somente leitura (`--mode plan`), reservando modificações de arquivos para turnos serializados.
