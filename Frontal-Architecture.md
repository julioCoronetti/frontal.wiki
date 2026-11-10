# Arquitetura e Engenharia do Frontal (Harness Rust)

Documento oficial de especificação técnica e arquitetura implementada do **Frontal**, a interface TUI em Rust de alta performance e desacoplada para motores compatíveis com o protocolo `stream-json`.

---

## 1. Visão Geral e Topologia

O Frontal foi construído com base nas lições de engenharia reversa do Antigravity CLI (`agy`) e do `OpenCode`, garantindo **latência zero**, **estabilidade a 60 FPS** e **isolamento estrito de processos**.

```
+---------------------------------------------------------------------------------------+
| FRONT-END TUI (Rust / Ratatui / Crossterm)                                            |
|                                                                                       |
|   +-------------------+       +--------------------+       +----------------------+   |
|   |  PromptEditor     |       |  RenderCache (L2)  |       |  ModalStack          |   |
|   |  (Ropey + Extmark)|       |  (MessageBlock AST)|       |  (Palette, Model, ..)|   |
|   +---------+---------+       +---------+----------+       +----------+-----------+   |
|             |                           |                             |               |
|             v                           v                             v               |
|   +-------------------------------------------------------------------------------+   |
|   | App State Machine & Viewport (60 FPS Debounced Double-Buffer Render)          |   |
|   +-------------------------------------+-----------------------------------------+   |
|                                         |                                             |
|                                         | tokio::sync::mpsc                           |
|                                         v                                             |
|   +-------------------------------------------------------------------------------+   |
|   | SessionManager (Multiplexação de Sessões & Lifecycle de Subprocessos)         |   |
|   +-------------------------------------+-----------------------------------------+   |
+-----------------------------------------|---------------------------------------------+
                                          | Pipes POSIX (stdin / stdout / stderr)
                                          v
+---------------------------------------------------------------------------------------+
| MOTOR BACKEND SUBJACENTE (Antigravity CLI `agy` ou Motores Compatíveis `stream-json`) |
+---------------------------------------------------------------------------------------+
```

---

## 2. Camadas do Sistema

### 2.1 Protocolo e Transporte (`protocol.rs` & `transport.rs`)
- **Protocolo `stream-json`:** Modelagem completa e tipada com `serde` para eventos NDJSON (`init`, `step_update`, `result`, `error`).
- **Resiliência:** Decodificação de linhas via `LinesCodec::new_with_max_length(16 * 1024 * 1024)` prevenindo saturação de buffer ou alocações descontroladas em payloads grandes.
- **Isolamento POSIX:**
  - Liderança de grupo de processos com `process_group(0)`.
  - Sinalização de morte do pai com `PR_SET_PDEATHSIG` na thread principal do Tokio com checagem anti-race `getppid()`.
  - Despacho de interrupção limpo com `killpg(pgid, SIGINT)`.
  - Gancho de pânico global (`std::panic::set_hook`) para restauração de terminal e encerramento em cascata de filhos.
- **Implementações Duplas:** `SubprocessEngine` (execução real do binário nativo) e `FixtureReplayEngine` (reprodução determinística de fluxos gravados para suíte de testes).

### 2.2 Cache de Renderização em 2 Níveis e Markdown (`ui/cache/` & `ui/markdown/`)
- **Nível 1 (Semântico / Imutável):** Mensagens finalizadas geram nós `MessageBlock` (User, Assistant, Thought, Tool, Error) com parsing incremental `pulldown-cmark` (`ui/markdown/`) e sintaxe destacada incrementalmente via `syntect` com checkpoints salvos por linha.
- **Nível 2 (Visual / Dependente do Viewport):** Cache `CachedBlockLines` indexado por `(width, revision)`. Durante a renderização, a complexidade é $O(1)$, recalculando quebras de linha apenas sob redimensionamento ou toggle de colapso.
- **Sticky Scroll Inteligente (`ui/viewport.rs`):** Viewport ancorado automaticamente na base durante o streaming contínuo de tokens, com desancoragem sob scroll manual do operador e reancoragem ao retornar ao final.

### 2.3 Editor de Prompt e Extmarks (`ui/editor/`)
- **Buffer Baseado em Rope (`ropey`):** Edição rápida sem travamentos em documentos grandes e complexidade $O(1)$ sem alocações desnecessárias.
- **Tokens Semânticos Atômicos:** Pílulas de menção `@arquivo` e `/comando` navegadas e deletadas atomicamente sem descompasso de cursor.
- **Pílulas de Pastes Longos:** Colagens com mais de 5 linhas são substituídas na interface visual por `[Pasted #id: ~N lines]` mantendo o conteúdo integral fora do buffer visual, reexpandido apenas no envio JSON para o motor.
- **Persistência Concorrente (`ui/history.rs`):** SQLite embutido em modo WAL com flush determinístico para histórico de comandos.

### 2.4 Multissessão e Abas (`ui/tab.rs` & `ui/app/`)
- **Navegação Rápida:** Troca direta entre abas ativas via `Alt + 1` até `Alt + 9`.
- **Ciclo de Vida:** Criação de novas sessões com `Ctrl + T` e encerramento com `Ctrl + W`.
- **Isolamento de Segundo Plano:** Abas em background acumulam deltas e eventos sem processar layout visual de Nível 2, preservando o orçamento de 60 FPS do terminal. Notificações sensoriais (OSC 9 / OSC 777 / Bell) disparam sob conclusão de turnos em background.

### 2.5 Diálogos Modais & Guardião de Segurança (`ui/modal/`, `security.rs` & `ui/diff.rs`)
- **Pilha de Modais (`ModalStack`):** Captura prioritária e exclusiva de teclas com foco protegido.
- **Guardião de Contenção e Confirmação (`security.rs` & `ui/modal/danger.rs`):** Matriz determinística de avaliação de risco (`DangerAssessment`, `RiskCategory`) que intercepta chamadas destrutivas (`rm -rf`, `git reset --hard`, `git clean -fd`, `dd`, `DROP DATABASE`, etc.), suspendendo o fluxo de eventos em `suspended_events` até confirmação explícita via `DangerConfirmationModal` (`Enter` aprova, `Esc`/`Ctrl+C` bloqueia e interrompe).
- **Backdrop Dimming Overlay:** Escurecimento visual automático da tela de fundo (`BACKDROP_BG`, `BACKDROP_FG`, `Modifier::DIM`) com foco e atenção direcionados ao diálogo ativo.
- **Componente Genérico `DialogSelect<T>` (`ui/modal/select.rs`):** Componente unificado para diálogos de seleção (Card #19), com busca multitermo (título, categoria, descrição, atalho, badge), agrupamento visual por categoria, scroll offset persistente, navegação ergonômica completa (`Up`/`Down`, `Ctrl+N`/`Ctrl+P`, `Ctrl+J`/`Ctrl+K`, `PageUp`/`PageDown`, `Home`/`End`) e suporte nativo a interação por mouse (clique de seleção e rolagem com compensação de cabeçalhos de categoria via `last_area: Cell<Rect>`).
- **Seletor de Modelos e Esforço (`ModelEffortModal`):** Interface em tela única com busca incremental em tempo real, normalização automática de catálogo (`normalize_catalog`) desacoplando sufixos de esforço e *slider* horizontal de reasoning (`◀ ●──◎──● ▶`) controlado por `Left`/`Right`/`Tab`/`BackTab`.
- **Command Palette (`Ctrl + P`):** Acesso instantâneo a todas as rotinas e ações do harness implementado sobre `DialogSelect`.
- **Diff Viewer Integrado:** Visualização e navegação de diffs de código com realce de sintaxe de adições e remoções.
- **Hot-Respawn Modal:** Alternância rápida de modelos e parâmetros preservando o UUID da conversa (`--conversation`).
- **Seletor de Sessões Anteriores (`/resume`):** Diálogo de retomada de conversas baseado em `DialogSelect<ModalAction>` que consulta o histórico de sessões persistido no SQLite WAL com deduplicação por UUID, busca instantânea, suporte a clique do mouse e disparo transparente de hot-respawn.
- **Painel de Cotas e Limites de Modelos (`/quota` via `ui/modal/usage/`):** Inspeção em tempo real de limites semanais e de janela (5h) de cotas de modelos (Gemini Flash/Pro, Claude/GPT, Gemini 4 Argon) com extração em subprocesso isolado via `agy` CLI e POSIX process group, barra de preenchimento proporcional padronizada, cache local com TTL de 60 segundos e suporte a refresh manual (`r`).

### 2.6 Estética Simétrica OpenCode, Visual Minimalista & Integridade de Clipboard (`ui/theme.rs`, `ui/cache/` & `ui/viewport.rs`)
- **Faixa de Usuário 100% Contínua:** Bloco de prompt do operador destacado com fundo preenchido de ponta a ponta (`BG_USER_CONTAINER`).
- **Visual Minimalista de Thoughts e Ferramentas (Card #25):** Blocos de raciocínio colapsáveis adotam o padrão OpenCode `+ Thought` / `- Thought` com gutter vertical contínuo `│ ` em `ACCENT_RUBY`. Ferramentas e comandos substituem badges volumosos (`[DONE]`, `[RUNNING]`) por marcador circular minimalista `●` colorido por status (verde, amarelo, vermelho) e indentação estruturada.
- **Alinhamento na Coluna 0:** Remoção de identificadores ruidosos `[auto]` do título do input e do rodapé do turno (`▣`), alinhando mensagens e spinner na coluna zero do terminal.
- **Extração Fiel para Clipboard:** Normalização e remoção de prefixos decorativos (`"   ▎ "`, `"   ! "`, `"     "`, `" ┃ "`, `"   "`, `"│ "`) calculando offsets visuais para que seleções com mouse no terminal copiem texto puro sem resíduos de bordas ou espaços laterais.

### 2.7 Welcome State, Context Sidebar e Pop-up em 2 Colunas (`ui/app/render.rs` & `ui/autocomplete.rs`)
- **Welcome State Centralizado:** Exibição de cabeçalho Frontal e atalhos rápidos (`/help`, `/model`, `/diff`, `Ctrl+P`) antes do primeiro envio, transitando fluidamente para a conversa.
- **Context Sidebar Responsiva:** Layout dinâmico de duas colunas ativado em terminais largos ($\ge 100$ colunas), exibindo identificador de sessão ativa, contagem de tokens, barra de consumo percentual da janela de contexto e path do workspace.
- **Indicador Flutuante de Rolagem:** Botão efêmero `" ▼ Scroll to bottom "` renderizado com camada de limpeza sobre o chat sob desancoragem manual do viewport.
- **Popover de Autocompletação em 2 Colunas:** Menu flutuante em duas colunas alinhadas (comando + descrição funcional) e janela deslizante de rolagem para listas longas (`> 8` itens).

---

## 3. Matriz de Cores e Estilo Visual (Atlas Crimson)

| Elemento Visual | Constante | Cor / Valor Hex | Papel na Interface |
| :--- | :--- | :--- | :--- |
| Container do Usuário | `BG_USER_CONTAINER` | `Rgb(24, 15, 28)` (`#180F1C`) | Fundo obsidiana com matiz bordô para container de prompt do operador. |
| Acento Primário | `ACCENT_PRIMARY` | `Rgb(177, 12, 41)` (`#B10C29`) | Vermelho carmesim para logotipo `frontal`, bordas ativas e seleção principal. |
| Acento Highlight | `ACCENT_HIGHLIGHT` | `Rgb(255, 59, 80)` (`#FF3B50`) | Vermelho sangue elétrico para spinner de streaming ativo e cursores. |
| Acento Rubi | `ACCENT_RUBY` | `Rgb(134, 16, 44)` (`#86102C`) | Rubi médio para badges de ambiente, pílulas e seleções de diálogo. |
| Bordas Sutis | `BORDER_SUBTLE` | `Rgb(96, 18, 40)` (`#601228`) | Caixas de modais, inputs e divisórias em vinho profundo. |
| Texto Principal | `TEXT_PRIMARY` | `Rgb(255, 255, 255)` (`#FFFFFF`) | Mensagens e títulos de alta legibilidade. |
| Texto Silenciado | `TEXT_MUTED` | `Rgb(140, 125, 136)` (`#8C7D88`) | Metadados, atalhos, pensamentos colapsados e timestamps. |
| Marcador de Aba Ativa | `TAB_ACTIVE_DOT` | `Rgb(177, 12, 41)` (`#B10C29`) | Indicador circular carmesim sincronizado com `ACCENT_PRIMARY` (`●`). |
| Backdrop Dimming Fundo | `BACKDROP_BG` | `Color::Black` | Fundo preto sólido para escurecimento de modais. |
| Backdrop Dimming Texto | `BACKDROP_FG` | `Color::DarkGray` | Atenuação do texto sob modais ativos. |

---

## 4. Cobertura de Testes e Gates de Qualidade

A suíte de testes automatizada do Frontal (versão `0.8.0`) é compilada em binário único de integração (`tests/suite.rs`) e particionada em 8 domínios herméticos com 150 testes aprovados:

| Domínio de Teste | Quantidade | Escopo de Validação |
| :--- | :--- | :--- |
| `tests/domains/architecture.rs` | 4 testes | Invariantes mecânicas de arquitetura (teto de 500 linhas, ausência de comentários, matriz adversarial e sincronização de metadados). |
| `tests/domains/protocol_and_cli.rs` | 13 testes | Protocolo `stream-json`, NDJSON, buffer 16MB, flags CLI e `--version` / `-V`. |
| `tests/domains/engine_and_session.rs` | 10 testes | Subprocesso `agy`, isolamento POSIX `setpgid`/`killpg`, replay e multiplexação MPSC. |
| `tests/domains/cache_and_markdown.rs` | 16 testes | RenderCache L1/L2 $O(1)$, streaming Markdown, realce `syntect` e cards de ferramentas. |
| `tests/domains/viewport_and_clipboard.rs` | 16 testes | Sticky scroll, seleção limpa, word-wrap UTF-8, OSC 52 e notificações sensoriais. |
| `tests/domains/editor_and_history.rs` | 16 testes | Editor `ropey`, extmarks atômicos, paste pills, autocomplete e SQLite WAL. |
| `tests/domains/tabs_and_modals/` | 55 testes | Ciclo de abas, streaming em segundo plano, modais, diff viewer, DialogSelect e dimming backdrop. |
| `tests/domains/tui_integration/` | 20 testes | Layout OpenCode, tema Atlas Crimson, welcome state, context sidebar, popover 2 colunas e dimensões adversariais. |
| **Total** | **150 testes** | **100% aprovados, zero warnings de clippy, zero comentários no código.** |
