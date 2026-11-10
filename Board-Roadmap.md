# Planejamento Arquitetural, Stack e Roadmap do Frontal

Documento oficial de especificação técnica da arquitetura, ecossistema de crates em Rust, domínios de capacidade e fluxo contínuo por cards do **Frontal**, consolidado após a engenharia reversa exaustiva do **Antigravity CLI (`agy`)** e do **OpenCode**.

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
| **Terminal Virtual (PTY)** | `portable-pty` | `0.8.x` (escopo futuro) | Extensão opcional futura caso seja integrado um emulador de terminal interativo embutido (fora do escopo ativo). |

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

## 4. Capacidades Arquiteturais Consolidadas e Critérios de Qualidade (v0.8.0)

A arquitetura do Frontal é organizada em domínios modulares de capacidade, evoluindo em fluxo contínuo orientado por cards do Project Board com critérios estritos de invariância e qualidade.

---

### 4.1 Fundação, Protocolo e IPC Headless
- [x] Configuração do workspace Cargo, linters (`clippy -- -D warnings`), formatação (`rustfmt`) e ausência total de comentários no código ([AGENTS.md](file:///home/julio_regino/workspace/Github/frontal/AGENTS.md)).
- [x] Envelope de eventos internos multiplexado com `(SessionId, EngineEvent)` desde a fundação.
- [x] Deserialização `serde` tipada do protocolo `stream-json` (`init`, `step_update`, `result`, chamadas de ferramentas e telemetria de uso), com tratamento resiliente de campos desconhecidos.
- [x] Abstração de transporte `EngineTransport` com implementação dupla: `SubprocessEngine` (execução do binário nativo `agy`) e `FixtureReplayEngine` (reprodução determinística de fluxos `.ndjson` para testes offline).
- [x] Orquestração assíncrona de subprocessos via `tokio::process`, decodificação de linhas via `LinesCodec::new_with_max_length(16 * 1024 * 1024)` e dreno contínuo do `stderr` em task dedicada.
- [x] Isolamento POSIX robusto: liderança de grupo (`process_group(0)`), `PR_SET_PDEATHSIG` na thread principal, validação de `getppid()` no `pre_exec` e método `EngineHandle::interrupt()` despachando `killpg(pgid, SIGINT)`.
- [x] Driver CLI headless (`cargo run -- --headless --prompt "..."` e `--replay-file <path>`) para verificação ponta a ponta sem TUI.

#### Invariantes Consolidadas — Fundação e IPC
- **Contrato Tipado Completo:** 100% dos eventos reais do `agy 1.4.7` mapeados sem falhas de parse em testes unitários.
- **Resiliência de Buffer:** Leitura de payloads NDJSON de até 16 MB sem estouro de buffer nem travamento de backpressure.
- **Zero Processos Órfãos:** Testes comprovando que encerramento normal, erro de pipe, `SIGINT` ou `kill -9` do Frontal finalizam imediatamente todos os subprocessos filhos.
- **Driver Headless Verificado:** Execução bem-sucedida de um turno real contra o `agy` e de um turno simulado via fixture `.ndjson`.

---

### 4.2 Core TUI, Viewport da Conversa e Cache de 2 Níveis
- [x] Inicialização limpa de terminal com `crossterm` e `ratatui`: modo raw, alternate screen, TrueColor e `EnableBracketedPaste`.
- [x] Registro de `std::panic::set_hook` para restauração garantida do terminal (`disable_raw_mode`, `LeaveAlternateScreen`) antes de abortar.
- [x] Loop de eventos com renderização assíncrona desacoplada a 60 FPS debounced.
- [x] Viewport com histórico e máquina de estados de `Sticky Scroll` (auto-scroll na base, desancoragem imediata em rolagem manual e reancoragem ao retornar ao rodapé).
- [x] Cache de renderização em 2 níveis: Nível 1 (AST semântica imutável `MessageBlock`) e Nível 2 (`RenderedTurnCache` indexado por `(width, revision)`).
- [x] Implementação do widget provisório `MinimalInputStub` (~40 linhas) para digitação básica (`String`, `Backspace`, `Enter`) viabilizando testes de turnos na TUI antes do editor avançado.
- [x] Testes de layout e renderização com `ratatui::backend::TestBackend` sem necessidade de TTY interativo.

#### Invariantes Consolidadas — Core TUI e Cache
- **Invariante $O(1)$ de Renderização:** Em conversa com centenas de mensagens, os turnos consolidados registram zero recomputações de layout a cada novo token no turno ativo.
- **Sticky Scroll Determinístico:** Testes automatizados cobrindo auto-scroll, desancoragem sob `ScrollUp` e reancoragem sob `ScrollDown`.
- **Restauração Limpa:** Zero corrupção de terminal em caso de pânico ou cancelamento.

---

### 4.3 Streaming de Markdown, Realce Incremental e Tool Cards
- [x] Pipeline incremental de Markdown sobre `pulldown-cmark`, tolerante a cercas de código e tabelas abertas durante o streaming.
- [x] Realce sintático incremental com `syntect` preservando checkpoints `(ParseState, HighlightState)` por linha concluída.
- [x] Cards visuais dedicados para execução de ferramentas (`running`, `completed`, `error`) com exibição de parâmetros e saídas.
- [x] Blocos colapsáveis de raciocínio interno (*thought blocks*) com toggle via teclado/mouse invalidando apenas o Nível 2 de cache daquela mensagem.

#### Invariantes Consolidadas — Streaming e Markdown
- **Estabilidade em Streaming:** Fuzzing com injeção caractere por caractere de Markdown e código complexo com zero *panics*.
- **Orçamento de Frame:** Renderização a 60 FPS estáveis mesmo durante streaming contínuo de código com mais de 300 linhas.
- **Cards Operacionais:** Exibição correta dos estados de início e conclusão de ferramentas capturados do protocolo real.

---

### 4.4 Editor de Prompt com Tokens Semânticos, Autocomplete e Persistência
- [x] Buffer de edição multilinha sobre árvore Rope (`ropey`).
- [x] Primitiva base de camada flutuante / popover overlay com captura prioritária de teclas (`Up`, `Down`, `Tab`, `Esc`, `Enter`), reutilizável no ecossistema modal.
- [x] Tabela de extmarks para menções semânticas atômicas (`@file`, `/cmd`) com deleção e navegação atômica.
- [x] Busca assíncrona de arquivos para `@` executada em background sem bloquear o loop de renderização da TUI.
- [x] Interceptação de pastes volumosos (> 5 linhas): payload armazenado em `HashMap<PasteId, String>` fora do `Rope`, mantendo no buffer apenas o token `[Pasted #id: ~N lines]`.
- [x] Histórico de entradas navegável e persistência local via `rusqlite` (modo WAL), com schema já estruturado para metadados de sessões.
- [x] Suporte a clipboard com `arboard` e escape sequence OSC 52 para terminais remotos.

#### Invariantes Consolidadas — Editor e Persistência
- **Integridade de Tokens e Cursor:** Deleção de tokens atômicos e expansão transparente de pastes longos no payload JSON sem divergência de cursor.
- **Zero Bloqueio no Autocomplete:** Digitação fluida mesmo em workspaces com mais de 10.000 arquivos.
- **Persistência Concorrente Segura:** Gravação e leitura de histórico no SQLite WAL sem contenção na thread principal do Tokio.

---

### 4.5 Abas Multissessão, Diálogos Modais e Ergonomia Avançada
- [x] Gerenciamento de abas multissessão (`Alt+1` a `Alt+9`) sobre o `SessionManager` unificado.
- [x] Isolamento de abas em segundo plano: sessões inativas acumulam AST sem processar layout visual (Nível 2).
- [x] Pilha de diálogos modais flutuantes sobre a primitiva de overlay com backdrop translúcido e foco exclusivo.
- [x] Modal de alternância de modelos e parâmetros via **hot-respawn** (`--conversation <UUID>`).
- [x] Paleta de comandos rápida (`Ctrl+P`).
- [x] Visualizador de diffs integrado baseado nos deltas de ferramentas e inspeção sob demanda.
- [x] Notificações sensoriais (terminal bell e OSC 9 / OSC 777).

#### Invariantes Consolidadas — Multissessão e Modais
- **Multissessão Isolada:** 3 sessões simultâneas em streaming sem vazamento de estado visual nem degradação de FPS.
- **Precedência Modal Estrita:** Modais consom 100% dos eventos de teclado sem vazamento para o editor ou viewport.
- **Qualidade Rigorosa:** `cargo check`, `cargo clippy -- -D warnings`, `cargo fmt --check` e `cargo test` 100% verdes, sem comentários no código.

---

### 4.6 Polimento de UI/UX, Ergonomia e Alinhamento Visual OpenCode (v0.7.1)
- [x] **Faixa Colorida Contínua de Usuário:** Bloco de prompt do operador renderizado com preenchimento 100% em largura (`BG_USER_CONTAINER`), destacando a intervenção do usuário do fluxo do modelo.
- [x] **Simetria Vertical e Indentação:** Indentação uniforme de 3 colunas para blocos de assistente, raciocínio (`thought`), ferramentas e erros, alinhando visualmente a coluna de texto com a margem `" ┃ "` do usuário.
- [x] **Sumário Discreto de Turno:** Telemetria inline minimalista no rodapé de cada turno finalizado (`▣ <mode> · <model> · <duration> · <tok/s>`), alimentada pelo contrato `TurnMeta`.
- [x] **Modal `/model` em Tela Única com Slider:** Busca em tempo real com normalização automática de catálogo (`normalize_catalog`) e *slider* horizontal de reasoning effort (`◀ ●──◎──● ▶`) controlado via `Left`/`Right`/`Tab`/`BackTab`.
- [x] **Rodapé Bipartido Limpo:** Diretório de trabalho atual (`cwd_display`) à esquerda e atalho prioritário (`Ctrl+P: Palette`) à direita, eliminando identificadores hash e atalhos redundantes.
- [x] **Fidelidade de Extração para o Clipboard:** Remoção precisa e ordenada de prefixos visuais (`"   ▎ "`, `"   ! "`, `"     "`, `" ┃ "`, `"   "`), garantindo cópia íntegra de texto sem resíduos de caracteres de desenho nem corte de letras.
- [x] **Tema Visual Atlas Crimson:** Paleta obsidiana com acentos carmesim e rubi profundo, incluindo *Backdrop Dimming Overlay* (`BACKDROP_BG`, `BACKDROP_FG`, `Modifier::DIM`).
- [x] **Welcome State Centralizado & Context Sidebar:** Painel de boas-vindas com transição limpa para chat e barra lateral responsiva exibindo métricas de sessão, janela de contexto e tokens.
- [x] **Popover de Autocompletação em 2 Colunas:** Menu flutuante alinhado com janela deslizante de 8 itens para comandos locais e arquivos.
- [x] **Componente Genérico `DialogSelect<T>` (Card #19):** Diálogo unificado de seleção com busca multitermo, categorias e navegação ergonômica para `/diff`, `/respawn` e `Ctrl+P`.
- [x] **Atalhos Readline & Edição Confortável:** Erradicação do `MinimalInputStub`, edição nativa $O(1)$ sobre `ropey` com extmarks atômicos, undo agrupado (`Ctrl+Z`) e navegação estilo Readline (`Ctrl+A`, `Ctrl+U`).
- [x] **Suíte Unificada de Testes:** 150 testes automatizados em 8 domínios herméticos em `tests/suite.rs` cobrindo layout, fidelidade de clipboard, latência < 2ms em 60 FPS e imunidade a redimensionamento.

---

### 4.7 Guardião de Contenção para Comandos Destrutivos e Confirmação Modal (Card #24 - v0.8.0)
- [x] **Matriz Determinística de Risco (`src/security.rs`):** Avaliação de risco (`DangerAssessment`, `RiskCategory`) cobrindo deleção recursiva (`rm -rf`, `rmdir`), VCS destrutivo (`git reset --hard`, `clean -fd`, `push -f`, `branch -D`), manipulação de disco (`dd`, `mkfs`, `shred`) e SQL destrutivo (`DROP`, `TRUNCATE`), com suporte a flags globais de Git e CLI de bancos (`psql`, `sqlite3`, `mysql`).
- [x] **Zero Falsos Positivos:** Ignora comandos seguros de leitura (`cat`, `ls`, `grep`, `echo`) e chamadas de ferramentas de leitura/escrita de arquivos (`write_file`, `edit_file`).
- [x] **Modal de Confirmação (`DangerConfirmationModal`):** Diálogo com borda rubi, largura dinâmica baseada em conteúdo (58–76 colunas) e altura compactada (11–12 linhas), com aprovação via `Enter` e bloqueio via `Esc` ou `Ctrl+C`.
- [x] **Suspensão de Streaming:** Interceptação imediata no fluxo assíncrono que suspende novos eventos em `suspended_events` até autorização do operador.
- [x] **Isolamento de Estado:** Sincronização e preservação de estado seguro durante o ciclo de swap de abas (`App` ↔ `TabState`).

---

### 4.8 Visual Minimalista, Expansão Interativa e Navegação por Mouse em Modais (Card #25 - In Review)
- [x] **Sanitização de Ferramentas e Auto-Colapso (`6d41ea6`, `9bc9ac5`):** Limpeza de caracteres de controle de terminal (`\r` e escapes ANSI), auto-colapso ao concluir execução e alternância interativa (accordion) sob clique esquerdo do mouse na linha de comando.
- [x] **Fila de Staging de Prompts e Barreira de Turno (`b44ed35`, `9bc9ac5`):** Bufferização em `queued_prompts` e `pending_engine_prompts` integrada no ciclo `std::mem::swap` entre `App` e `TabState`, bloqueando concorrência de turnos e despachando automaticamente na conclusão.
- [x] **Interceptação de Slash Commands Desconhecidos (`9bc9ac5`):** Interceptação na camada local da TUI de comandos iniciando com `/` não mapeados, exibindo bloco de erro imediato sem vazamento para o subprocesso do motor.
- [x] **Markdown Loose Lists (`src/ui/markdown/parse.rs`):** Buffering de marcadores de lista pendentes para evitar que o fechamento de parágrafos (`TagEnd::Paragraph`) capture prematuramente spans de itens de lista, eliminando marcadores órfãos em linhas isoladas (`d89a013`).
- [x] **Estilização Minimalista de Thoughts e Ferramentas (`src/ui/cache/format.rs`):** Substituição de badges ruidosos (`[DONE]`, `[RUNNING]`) por marcador circular `●` discreto (verde para concluído, amarelo para em execução e vermelho para erro). Adoção do padrão OpenCode para raciocínio (`+ Thought` / `- Thought`) com borda lateral em `ACCENT_RUBY` (`│ `) e saída indentada (`8979869`).
- [x] **Limpeza de Margens e Tags Ruidosas (`src/ui/app/render.rs`):** Remoção de tags `[auto]` do título do container de prompt e do rodapé do turno (`▣`), alinhando o fluxo de mensagens e o spinner à esquerda na coluna 0.
- [x] **Navegação e Seleção com Mouse em Modais (`src/ui/modal/select.rs`, `src/ui/modal/mod.rs`, `src/ui/app/events.rs`):** Suporte a clique de mouse e rolagem no componente genérico `DialogSelect`, permitindo selecionar e disparar ações diretamente com clique esquerdo compensando o deslocamento visual de cabeçalhos de categoria (`[Current Sessions]` e `[Past Sessions]`) (`d80a9a3`).

---

### 4.9 Comandos de Produtividade: /new, /quota e /resume com Hidratação Real (Card #22 - In Progress)
- [x] **Comando `/new`:** Abertura de nova aba limpa ou reinicialização de aba atual vazia sem persistência desnecessária.
- [x] **Comando `/quota`:** Modal de quotas de modelos (`Gemini Models`, `Claude and GPT models`, `Gemini 4 Argon`), dual-limit (semanal e 5 horas), plano e conta, extraído via subprocesso assíncrono one-shot do `agy` com isolamento POSIX, cache TTL de 60s em memória e design alinhado aos padrões do Frontal.
- [x] **Comando `/resume` com Hidratação Real de Histórico:**
  - Leitura e hidratação do `RenderCache` a partir de `~/.gemini/antigravity-cli/brain/<uuid>/.system_generated/logs/transcript.jsonl` ao retomar uma sessão, eliminando o viewport vazio ou tela de splash persistente.
  - Preservação do título semântico da sessão (ex.: `"Eae"` em `conversation_summaries.db`), evitando sobrescrita pelo UUID bruto em `tab.title` e no histórico SQLite.
  - Imutabilidade do timestamp histórico no seletor de sessões, impedindo que seja atualizado indevidamente para "just now" antes do envio de um novo prompt pelo operador.

---

### 4.10 Telemetria de Contexto, Gauge Semafórico e Compactação (/compact) (Cards #26 e #28 - Backlog)
- [ ] **Telemetria de Contexto na Sidebar e Rodapé (Card #26):** Resolução dinâmica de limites por modelo, margem de saturação e retenção de métricas no streaming.
- [ ] **Compactação Assíncrona de Contexto (/compact - Card #28):** Orquestração assíncrona com hot-respawn sem perda de UUID, semáforo visual de latência e clamping defensivo de saídas de ferramentas no `RenderCache`.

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

---

### B. Refinamentos de UX, Renderização e Ergonomia Visual Consolidados

Com base nos testes visuais empíricos no terminal real, os seguintes 5 pontos foram catalogados e consolidados na interface:

#### 1. Indicador de Processamento / Pensamento no Escopo de Saída (Inline Spinner / Status Card) [CONSOLIDADO]
- **Problema Observado:** Durante o intervalo entre o envio do prompt pelo operador e a chegada do primeiro token de resposta (ou durante o raciocínio interno do modelo), o feedback `"Thinking..."` / `"Streaming..."` era exibido apenas na barra inferior de status. O corpo do chat permanecia estático sem retorno imediato no campo de visão natural do operador.
- **Solução Implementada:** Spinner animado inline (`ACCENT_HIGHLIGHT`) e indicador de turno ativo no rodapé do fluxo de mensagens integrado ao `App::render`.

#### 2. Investigação da Emissão de Tokens de Raciocínio (`thought`) no `stream-json` do `agy` [CONSOLIDADO COM FALLBACK]
- **Problema Observado:** Mesmo com a flag `--effort high` e prompts solicitando raciocínio explícito, o binário nativo `agy` pode omitir deltas `thought` no evento `step_update` do protocolo NDJSON.
- **Solução Implementada:** Parser e RenderCache suportam nativamente blocos colapsáveis de raciocínio, mantendo fallback de exibição graciosa quando o motor emite diretamente a resposta consolidada.

#### 3. Renderização Limpa de Markdown para Seleção e Cópia (Remoção de `#`, `##`, `###` Literais) [CONSOLIDADO]
- **Problema Observado:** O renderer de Markdown prefixava visualmente os cabeçalhos com marcadores `#`, `##` e `###`. Ao selecionar e copiar o texto diretamente pelo emulador de terminal, esses marcadores eram copiados junto.
- **Solução Implementada:** Cabeçalhos estilizam visualmente com peso tipográfico e cores (`BOLD`, cor de acento) e padding vertical, eliminando `#` literais da árvore de renderização.

#### 4. Ancoragem e Alinhamento Natural do Viewport (Chat Muito Abaixo e Quebra de Cópia) [CONSOLIDADO]
- **Problema Observado:** O fluxo de conversa colava à base inferior da tela mesmo para respostas de poucas linhas, distorcendo seleção e rolagem.
- **Solução Implementada:** Alinhamento adaptativo no viewport: `Top-Aligned` quando o volume de linhas for menor que a altura visível, ativando sticky scroll ancorado na base apenas quando o conteúdo exceder a tela.

#### 5. Espaçamento e Ergonomia Visual (Respiro entre Chat, Barra de Status e Input) [CONSOLIDADO]
- **Problema Observado:** A última linha da conversa encostava diretamente na barra de status e caixa de digitação, sem respiro visual.
- **Solução Implementada:** Margens verticais e layout bipartido no Ratatui com respiro e layout ergonômico OpenCode.

---

### C. Suporte Multi-Backend: Integração com OpenCode e Isolamento Estrito do Agy (Card #27 - Backlog)

#### 1. Visão Geral e Motivação
- **Objetivo:** Permitir que o Frontal opere como harness TUI tanto para o Antigravity (`agy`) quanto para o OpenCode, viabilizando o uso de múltiplos provedores (Anthropic Claude, OpenAI, DeepSeek, etc.) e credenciais já configuradas no ambiente OpenCode.
- **Premissa Inegociável:** Manter o backend padrão do `agy` 100% isolado, intacto e sem camadas intermediárias que gerem regressões ou risco de detecção/bloqueio pelo Google.
- **Status do Card:** Backlog / Especificação Preliminar (a ser refinado após a conclusão dos cards ativos e consolidação das branches correntes).

#### 2. Funcionalidades Principais Planejadas
- **Abstração Desacoplada de Motores (`SessionEngine`):**
  - Módulos de motor completamente independentes (`AgyEngine` e `OpenCodeEngine`), compartilhando apenas o canal interno de despacho `mpsc::Sender<SessionEnvelope>`.
- **Execução Sob Demanda (*Lazy Spawning*):**
  - Instanciação de processos do OpenCode exclusivamente quando a aba configurada exigir, com encerramento de grupo de processos (`killpg`) ao fechar a sessão.
- **Tradução e Streaming de Protocolo:**
  - Conversão dos eventos de saída do OpenCode para a tipagem canônica `StreamEvent` consumida pelo Frontal.
- **Seleção Dinâmica de Modelos (`/model`):**
  - Apresentação de modelos em formato `<provider>/<model>` específicos do OpenCode sem corromper configurações ou flags do `agy`.
- **Governança Automatizada de Upstream:**
  - Workflow no GitHub Actions para monitoramento de novas releases estáveis do OpenCode e abertura automática de issues de acompanhamento.

#### 3. Requisitos Arquiteturais e Mitigações Críticas (Diretrizes do Advisor)
- **Segurança e Permissões sem Deadlock:**
  - Injeção obrigatória de permissões pré-configuradas no ambiente do subprocesso OpenCode (`OPENCODE_PERMISSION`) para evitar bloqueios interativos no backend Effect-TS.
  - Congelamento físico do processo via `SIGSTOP`/`SIGCONT` para ferramentas perigosas detectadas pelo Guardião de Segurança.
- **Adequação ao Ciclo de Vida do Subprocesso:**
  - Tratamento da semântica de processo por turno (evitando `BrokenPipe` em `stdin`).
- **Mapeamento Monotônico no RenderCache:**
  - Tabela interna de tradução de `callID` (strings alfanuméricas) para `step_index: u64` para impedir duplicação visual de cards de ferramentas.
- **Particionamento Estrito de Configuração e Histórico:**
  - Isolamento de chaves no `config.toml`, desativação de `strip_effort_suffix` para modelos externos e coluna discriminadora `backend` no `history.db` para não poluir o banco do Antigravity.

