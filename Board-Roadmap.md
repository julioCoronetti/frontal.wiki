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
| **Leitura de Pipes** | `tokio-util` | `0.7.x` (`codec`) | Decodificação contínua e sem buffer overflow de linhas NDJSON via `LinesCodec`. |
| **Serialização** | `serde`, `serde_json` | `1.x` (`derive`) | Deserialização tipada de payloads `stream-json` e modelagem da máquina de estados do protocolo. |
| **Editor de Prompt** | `ropey` + Token Registry | `1.x` (custom buffer) | Buffer de texto baseado em árvore B-Tree (Rope) para edição rápida, suporte a menções atômicas (`@`, `/`) e colapso de pastes longos. |
| **Parsing de Markdown** | `pulldown-cmark` | `0.12.x` (stream parser) | Parser de eventos CommonMark de alto desempenho para montagem modular da árvore de mensagens (`MessageBlock`). |
| **Realce de Sintaxe** | `syntect` | `5.x` (`default-fancy`) | Destaque sintático incremental por linha (`HighlightLines`) com 150+ gramáticas embutidas sem compilação de bibliotecas C. |
| **Persistência Local** | `rusqlite` | `0.32.x` (`bundled`) | SQLite embutido configurado em modo WAL para histórico de comandos, metadados de sessões e cache local. |
| **Terminal Virtual (PTY)** | `portable-pty` | `0.8.x` | Criação e controle de pseudo-terminais assíncronos multiplataforma para execução de comandos interativos. |
| **Área de Transferência** | `arboard` + OSC 52 | `3.x` | Acesso nativo ao clipboard do sistema operacional com escape sequence OSC 52 para ambientes remotos (SSH). |

---

### B. Decisões Críticas de Troca de Ferramentas (Pós-Auditoria)

1. **Substituição de `tui-textarea` por `ropey` + Token Registry Próprio**:
   - *Limitação do `tui-textarea`*: Baseado em `Vec<String>` simples com estilização restrita a regex. Não possui representação nativa de **tokens semânticos atômicos** (pílulas de contexto `@arquivo`, referências de linha `main.rs#10-25` ou comandos `/cmd` que devem ser navegados e deletados como um único caractere).
   - *Limitação em Pastes Longos*: Inserções volumosas (> 5 linhas) no `tui-textarea` deslocam e deformam o layout do terminal.
   - *Solução Adotada*: Criação de uma struct dedicada `PromptEditor` utilizando a crate `ropey` para armazenar o texto em árvore Rope, integrada a uma tabela de extmarks/spans. Permite colapso instantâneo de trechos colados (`[Pasted ~N lines]`) e deleção atômica de menções.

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
   - Mensagens de turnos concluídos são transformadas em `Vec<Line<'static>>` e armazenadas em cache imutável na memória.
   - Apenas o turno ativo em streaming processa deltas incrementais. Isso garante custo de desenho O(1) e 60 FPS contínuos, independentemente do tamanho do histórico da conversa.
2. **Sticky Scroll Inteligente**:
   - O viewport permanece ancorado na última linha durante o streaming de tokens.
   - Caso o usuário utilize o mouse wheel ou teclas de navegação para subir no histórico, a ancoragem é desativada imediatamente.
   - Ao rolar de volta para o final da conversa, a ancoragem automática é restaurada.
3. **Colapso Inteligente de Pastes Volumosos**:
   - Inserções de texto na área de transferência com mais de 5 linhas são compactadas visualmente em uma pílula `[Pasted ~N lines]`, preservando o buffer integral em memória e evitando distorções no terminal.
4. **Blindagem e Limpeza Estrita de Subprocessos**:
   - Configuração de `PR_SET_PDEATHSIG` (no Linux) e gerenciamento de grupos de processo (`setpgid` / `killpg`) para garantir que encerramentos inesperados ou comandos `Ctrl+C` no Frontal nunca deixem instâncias órfãs do `agy` consumindo CPU ou memória em segundo plano.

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
