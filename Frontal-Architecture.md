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

### 2.2 Cache de Renderização em 2 Níveis (`ui/cache.rs`)
- **Nível 1 (Semântico / Imutável):** Mensagens finalizadas geram nós `MessageBlock` (User, Assistant, Thought, Tool, Error) com sintaxe destacada incrementalmente via `syntect` e checkpoints salvos por linha.
- **Nível 2 (Visual / Dependente do Viewport):** Cache `CachedBlockLines` indexado por `(width, revision)`. Durante a renderização, a complexidade é $O(1)$, recalculando quebras de linha apenas sob redimensionamento ou toggle de colapso.
- **Sticky Scroll Inteligente (`ui/viewport.rs`):** Viewport ancorado automaticamente na base durante o streaming contínuo de tokens, com desancoragem sob scroll manual do operador e reancoragem ao retornar ao final.

### 2.3 Editor de Prompt e Extmarks (`ui/editor.rs` & `ui/input_stub.rs`)
- **Buffer Baseado em Rope (`ropey`):** Edição rápida sem travamentos em documentos grandes.
- **Tokens Semânticos Atômicos:** Pílulas de menção `@arquivo` e `/comando` navegadas e deletadas atomicamente sem descompasso de cursor.
- **Pílulas de Pastes Longos:** Colagens com mais de 5 linhas são substituídas na interface visual por `[Pasted #id: ~N lines]` mantendo o conteúdo integral fora do buffer visual, reexpandido apenas no envio JSON para o motor.
- **Persistência Concorrente (`ui/history.rs`):** SQLite embutido em modo WAL com flush determinístico para histórico de comandos.

### 2.4 Multissessão e Abas (`ui/tab.rs` & `ui/app.rs`)
- **Navegação Rápida:** Troca direta entre abas ativas via `Alt + 1` até `Alt + 9`.
- **Ciclo de Vida:** Criação de novas sessões com `Ctrl + T` e encerramento com `Ctrl + W`.
- **Isolamento de Segundo Plano:** Abas em background acumulam deltas e eventos sem processar layout visual de Nível 2, preservando o orçamento de 60 FPS do terminal. Notificações sensoriais (OSC 9 / OSC 777 / Bell) disparam sob conclusão de turnos em background.

### 2.5 Diálogos Modais (`ui/modal.rs` & `ui/diff.rs`)
- **Pilha de Modais (`ModalStack`):** Captura prioritária e exclusiva de teclas com foco protegido.
- **Seletor de Modelos e Esforço (`ModelEffortModal`):**
  - *Página 1 (SelectModel):* Busca em tempo real de modelos com confirmação direta em 1 toque (`Enter`) e inferência automática de nível de esforço para IDs com sufixo (`-low`, `-medium`, `-high`, etc.).
  - *Página 2 (SelectEffort):* Painel dedicado ativado via `Tab` para escolha de nível de raciocínio (`low`, `medium`, `high`, `xhigh`, `max`), com retorno limpo via `Esc`/`Backspace`.
- **Command Palette (`Ctrl + P`):** Acesso instantâneo a todas as rotinas e ações do harness.
- **Diff Viewer Integrado:** Visualização e navegação de diffs de código com realce de sintaxe de adições e remoções.
- **Hot-Respawn Modal:** Alternância rápida de modelos e parâmetros preservando o UUID da conversa (`--conversation`).

### 2.6 Estética Simétrica OpenCode & Integridade de Clipboard (`ui/theme.rs` & `ui/cache.rs`)
- **Faixa de Usuário 100% Contínua:** Bloco de prompt do operador destacado com fundo preenchido de ponta a ponta (`BG_USER_CONTAINER`).
- **Simetria Vertical de 3 Colunas:** Alinhamento perfeito entre o texto do operador (prefixado por `" ┃ "`) e os blocos de resposta do assistente, pensamentos e ferramentas (indentados com 3 espaços `"   "`).
- **Sumário Discreto de Turno:** Linha compacta de telemetria (`▣ <mode> · <model> · <duration> · <tok/s>`), alimentada dinamicamente via `TurnMeta`.
- **Extração Fiel para Clipboard:** Normalização e remoção de prefixos decorativos (`"   ▎ "`, `"   ! "`, `"     "`, `" ┃ "`, `"   "`) calculando offsets visuais para que seleções com mouse no terminal copiem texto puro sem resíduos de bordas ou espaços laterais.

---

## 3. Matriz de Cores e Estilo Visual

| Elemento Visual | Constante | Cor / Valor Hex | Papel na Interface |
| :--- | :--- | :--- | :--- |
| Container do Usuário | `BG_USER_CONTAINER` | `Rgb(30, 33, 39)` | Faixa contínua de largura total para mensagens do operador. |
| Acento Primário | `ACCENT_PRIMARY` | `Rgb(100, 180, 255)` | Borda lateral do prompt, foco de seleção e destaques. |
| Bordas Sutis | `BORDER_SUBTLE` | `Rgb(60, 68, 78)` | Caixas de modais, inputs e separadores sem contraste agressivo. |
| Texto Principal | `TEXT_PRIMARY` | `Rgb(220, 225, 235)` | Mensagens e títulos de alta legibilidade. |
| Texto Silenciado | `TEXT_MUTED` | `Rgb(120, 130, 145)` | Metadados, atalhos, pensamentos colapsados e timestamps. |
| Marcador de Aba Ativa | `TAB_ACTIVE_DOT` | `Rgb(130, 210, 150)` | Indicador circular verde minimalista (`●`). |

---

## 4. Cobertura de Testes e Gates de Qualidade

A suíte de testes automatizada do Frontal é composta por 73 testes distribuídos em 6 arquivos de gate:

| Arquivo de Gate | Quantidade | Escopo de Validação |
| :--- | :--- | :--- |
| `tests/phase1_gate.rs` | 16 testes | Parse do protocolo `stream-json`, isolamento POSIX, resiliência a 16MB e replay. |
| `tests/phase2a_gate.rs` | 11 testes | Loop de renderização TUI, Sticky Scroll, cache L1/L2 e redimensionamento. |
| `tests/phase2b_gate.rs` | 10 testes | Streaming de Markdown com fuzzing, realce `syntect` e cards de ferramentas. |
| `tests/phase3_gate.rs` | 12 testes | PromptEditor, tokens atômicos extmarks, SQLite WAL e busca assíncrona de arquivos. |
| `tests/phase4_gate.rs` | 20 testes | Abas multissessão, isolamento em background, modais, diff viewer e sensory cues. |
| `tests/ui_polish_gate.rs`| 4 testes | Simetria OpenCode, integridade de clipboard sem vazamentos, latência 60 FPS (<2ms) e terminais adversários (1x1). |
| **Total** | **73 testes** | **100% aprovados, zero warnings de clippy, zero comentários no código.** |
