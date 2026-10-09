# Especificação Técnica: Interface de Terminal (TUI) do OpenCode

Dossiê técnico exaustivo da interface de usuário em terminal (TUI) do **OpenCode** (`github.com/anomalyco/opencode`), construída com **SolidJS** (`solid-js@1.9.10`) e **OpenTUI** (`@opentui/core`, `@opentui/solid`, `@opentui/keymap`), baseado em engenharia reversa estrita do pacote `packages/tui`.

---

## 1. Integração com o OpenTUI, Pipeline de Renderização e Ciclo de Vida

O OpenCode TUI abandona o modelo procedural clássico ou baseado em loops de eventos puros (como Elm/TEA no Bubble Tea) em favor de uma **árvore de componentes reativa orientada a sinais (SolidJS)** renderizada diretamente sobre o buffer do terminal pelo **OpenTUI**.

### A. Inicialização do Renderer (`createCliRenderer`)
O ponto de entrada reside em `packages/tui/src/app.tsx` (`Tui.run`), encapsulado em um escopo gerenciado do Effect-TS (`Effect.scoped`):

```typescript
const renderer = yield* Effect.acquireRelease(
  Effect.tryPromise({
    try: () =>
      createCliRenderer({
        externalOutputMode: "passthrough",
        targetFps: 60,
        gatherStats: false,
        exitOnCtrlC: false,
        useKittyKeyboard: {},
        autoFocus: false,
        openConsoleOnError: false,
        useMouse: !Flag.OPENCODE_DISABLE_MOUSE && input.config.mouse,
        consoleOptions: {
          keyBindings: [{ name: "y", ctrl: true, action: "copy-selection" }],
        },
      }),
    catch: (error) => (error instanceof Error ? error : new Error(String(error))),
  }),
  (renderer) => Effect.sync(() => destroyRenderer(renderer)),
)
```

1. **Parâmetros Operacionais do Renderer**:
   - `targetFps: 60`: Taxa de quadros travada em 60 FPS com renderização sob demanda orientada a mudanças de sinal.
   - `exitOnCtrlC: false`: O renderer não encerra o processo no `Ctrl+C`. O controle de interrupção é gerenciado pelo keymap e pela máquina de estados do prompt/sessão.
   - `useKittyKeyboard: {}`: Habilita o protocolo avançado de teclado do Kitty para suporte a modificadores precisos (Super, Alt, Ctrl), distinção entre `Enter` e `Shift+Enter`, e eventos de liberação de tecla (`key release`).
   - `useMouse`: Captura eventos de clique, seleção e roda do mouse condicionados à configuração do usuário.
2. **Preaquecimento de Cores e Detecção de Tema**:
   - Antes da montagem visual, invoca `renderer.getPalette({ size: 16 })` em background para mitigar flashes visuais.
   - Executa `renderer.waitForThemeMode(1000)` para detectar se o terminal está em modo claro ou escuro via sequências de escape OSC (`\x1b[?997;1n` / `\x1b[?997;2n`) ou cálculo de luminância RGB (`0.299*r + 0.587*g + 0.114*b > 0.5`).
3. **Dimensionamento Reativo (`useTerminalDimensions`)**:
   - O contêiner raiz subscreve às dimensões do terminal:
     ```tsx
     <box
       width={dimensions().width}
       height={dimensions().height}
       flexDirection="column"
       backgroundColor={theme.background}
     >
     ```
   - O sinal reativo `dimensions()` propaga redimensionamentos instantâneos para toda a árvore JSX, recalculando larguras de sidebar, painéis de diff e limites de altura do prompt.

### B. Ciclo de Vida, Suspensão e Descarte (`destroyRenderer`)
- **Descarte Seguro (`src/util/renderer.ts`)**:
  - Restaura o título do terminal para vazio: `renderer.setTerminalTitle("")`.
  - Verifica se o renderer já foi destruído (`isDestroyed`) antes de disparar `renderer.destroy()`.
- **Sinais Operacionais**:
  - Escuta `SIGHUP` para encerramento gracioso.
  - Suspensão via `SIGTSTP` (`terminal.suspend`): suspende o renderer (`renderer.suspend()`), limpa buffers, aguarda `SIGCONT` e emite `process.kill(0, "SIGTSTP")`.
  - Libera buffers residuais do Windows console via `win32DisableProcessedInput()` e `win32FlushInputBuffer()`.

---

## 2. A Árvore de Context Providers

No arquivo `packages/tui/src/app.tsx`, a aplicação SolidJS é envolvida por uma pilha estrita de **28 Context Providers**, dispostos na seguinte ordem hierárquica (do mais externo ao mais interno):

| # | Provider | Arquivo | Responsabilidade Técnica |
| :---: | :--- | :--- | :--- |
| **1** | `ExitProvider` | `context/exit.tsx` | Intercepta solicitações de encerramento (`exit(reason)`), armazena motivo e destrói o renderer. |
| **2** | `EpilogueProvider` | `context/epilogue.tsx` | Captura texto de epílogo formatado (`sessionEpilogue`) para exibição no stdout após sair do modo TUI. |
| **3** | `ErrorBoundary` | *SolidJS* | Captura exceções em tempo de renderização e exibe o `<ErrorComponent />`. |
| **4** | `TuiPathsProvider` | `context/runtime.tsx` | Fornece caminhos do sistema (`cwd`, `home`, `state`, `worktree`). |
| **5** | `TuiTerminalEnvironmentProvider` | `context/runtime.tsx` | Detecta multiplexadores (`tmux`, `screen`) e servidor gráfico (`wayland`, `x11`). |
| **6** | `TuiStartupProvider` | `context/runtime.tsx` | Metadados de boot (`initialRoute`, flag de inicialização rápida `skipInitialLoading`). |
| **7** | `ClipboardProvider` | `context/clipboard.tsx` | Abstração multiplataforma para escrita/leitura na área de transferência. |
| **8** | `OpencodeKeymapProvider` | `keymap.tsx` | Instância central do `@opentui/keymap`, modos de atalho (`base`, `modal`, `input`) e resolução de conflitos. |
| **9** | `ArgsProvider` | `context/args.tsx` | Injeta argumentos CLI (`sessionID`, `fork`, `continue`, `agent`, `model`, etc.). |
| **10** | `KVProvider` | `context/kv.tsx` | Armazenamento reativo chave-valor persistente com método reativo `kv.signal<T>()`. |
| **11** | `ToastProvider` | `ui/toast.tsx` | Fila e exibição visual de notificações toast não-bloqueantes. |
| **12** | `RouteProvider` | `context/route.tsx` | Roteamento interno entre telas (`home`, `session`, `plugin`). |
| **13** | `TuiConfigProvider` | `config/index.tsx` | Configurações consolidadas do usuário (`mouse`, `diff_style`, `cursor`, `attention`). |
| **14** | `PluginRuntimeProvider` | `plugin/runtime.tsx` | Runtime do host de plugins e slots de extensão visual (`<Slot>`). |
| **15** | `SDKProvider` | `context/sdk.tsx` | Cliente HTTP/SSE conectado ao core do OpenCode. |
| **16** | `PermissionProvider` | `context/permission.tsx` | Fila de solicitações de permissão do usuário e toggle de auto-aprovação. |
| **17** | `ProjectProvider` | `context/project.tsx` | Informações de projetos, repositórios Git e worktrees. |
| **18** | `SyncProvider` | `context/sync.tsx` | Engine central de sincronização de cache reativo (mensagens, sessões, provedores, MCP). |
| **19** | `DataProvider` | `context/data.tsx` | Seletores computados para modelos, variantes de agentes e ferramentas. |
| **20** | `ThemeProvider` | `context/theme.tsx` | Tokens semânticos de cores, parser de sintaxe e detecção dark/light. |
| **21** | `LocalProvider` | `context/local.tsx` | Estado transitório local (modelo ativo, agente ativo, slots de quick switch 1-9). |
| **22** | `PromptStashProvider` | `component/prompt/stash.tsx` | Rascunhos de prompt temporários empilhados (*stashes*). |
| **23** | `DialogProvider` | `ui/dialog.tsx` | Pilha e gerenciamento de modais (`stack`, redimensionamento, foco). |
| **24** | `FrecencyProvider` | `component/prompt/frecency.tsx` | Algoritmo de frequência e recência para ranqueamento do autocomplete. |
| **25** | `PromptHistoryProvider` | `component/prompt/history.tsx` | Histórico persistente de prompts para navegação via setas. |
| **26** | `PromptRefProvider` | `context/prompt.tsx` | Ponte reativa para acesso direto ao editor de prompt ativo. |
| **27** | `EditorContextProvider` | `context/editor.ts` | Integração com editores externos e leitura de seleções do Zed/VSCode. |
| **28** | `LocationProvider` | `context/location.tsx` | Diretório de execução e identificador de workspace associados. |

---

## 3. A Rota de Sessão (`src/routes/session/`)

A rota de conversação reside em `packages/tui/src/routes/session/index.tsx` (~2.700 linhas) e implementa a superfície de trabalho principal do usuário.

### A. Layout Estrutural e Viewport
O layout é montado em Flexbox:
```tsx
<box flexDirection="row" flexGrow={1} minHeight={0}>
  <box flexGrow={1} minHeight={0} paddingBottom={1} paddingLeft={2} paddingRight={2} gap={1}>
    <scrollbox
      ref={(r) => (scroll = r)}
      viewportOptions={{ paddingRight: showScrollbar() ? 1 : 0 }}
      verticalScrollbarOptions={{
        paddingLeft: 1,
        visible: showScrollbar(),
        trackOptions: { backgroundColor: theme.backgroundElement, foregroundColor: theme.border },
      }}
      stickyScroll={true}
      stickyStart="bottom"
      flexGrow={1}
      scrollAcceleration={scrollAcceleration()}
    >
      <For each={messages()}>{ (message) => <MessageItem message={message} /> }</For>
    </scrollbox>

    <box flexShrink={0}>
      <Show when={hasPermissions()}><PermissionPrompt /></Show>
      <Show when={hasQuestions()}><QuestionPrompt /></Show>
      <Show when={isSubagent()}><SubagentFooter /></Show>
      <Prompt onSubmit={toBottom} ref={bindPrompt} />
    </box>
    <Toast />
  </box>

  <Show when={sidebarVisible()}>
    <Sidebar wide={dimensions().width >= 120} />
  </Show>
</box>
```

1. **Ausência de Cabeçalho Vertical Fixo**:
   - Para maximizar a área útil de visualização vertical no terminal, o OpenCode não renderiza barras de cabeçalho fixas no topo da conversa.
   - O título da conversa e status são projetados no título da janela do terminal via sequências OSC (`renderer.setTerminalTitle('OC | ' + title)`) ou alocados no slot `sidebar_title`.
2. **Sidebar Responsiva (`42` colunas)**:
   - Em telas largas (`width >= 120`), aloca 42 colunas laterais em layout horizontal contíguo.
   - Em telas compactas (`width < 120`), a barra lateral abre como um painel flutuante em overlay com fundo escurecido (`RGBA.fromInts(0, 0, 0, 70)`).
3. **Mecânica de Rolagem e Sticky Bottom**:
   - O `<scrollbox>` opera nativamente com `stickyScroll={true}` e `stickyStart="bottom"`.
   - Novos tokens transmitidos via streaming mantêm a tela ancorada no rodapé se o usuário não rolou manualmente para cima.
   - Função `toBottom()` (com `setTimeout(..., 50)`) força a rolagem programática ao enviar comandos, alternar sessões ou realizar rollbacks.
   - Aceleração de roda do mouse (`scrollAcceleration`): aplica `CustomSpeedScroll(3)` por padrão ou `MacOSScrollAccel()` caso configurado.
   - Salto entre mensagens: comando `scrollToMessage("next" | "prev")` calcula a coordenada visual dos filhos (`child.y - scroll.y - 1`) e efetua saltos rápidos.
4. **Virtualização**:
   - O OpenCode não utiliza virtualizadores pesados de DOM web (como TanStack Virtual). A mitigação de custo de renderização é realizada pelo próprio engine do OpenTUI via **culling em tempo de buffer**, descartando nós fora dos limites do viewport.

### B. Renderização Decomposta de Partes de Mensagens
As mensagens são decompostas em partes individuais através de `<Dynamic component={PART_MAPPING[part.type]} />`:

```
+--------------------------------------------------------------------------+
| MENSAGEM DO USUÁRIO                                                      |
| ▌ Borda lateral com cor do agente (theme.secondary / agent.color)        |
| ▌ [Arquivo: src/main.rs] [Arquivo: Cargo.toml]                           |
| ▌ Texto do prompt submetido pelo usuário                                 |
+--------------------------------------------------------------------------+
| RESPOSTA DO ASSISTENTE                                                   |
|                                                                          |
| ⚙ ReasoningPart (Thinking Block)                                         |
|   ┌─ [Spinner] Thinking: analisando estrutura de tipos · 3.2s ──────────┐|
|   │ <code> Texto de raciocínio interno com sintaxe sutil                 │|
|   └──────────────────────────────────────────────────────────────────────┘|
|                                                                          |
| 🛠 ToolPart (Cards de Execução)                                           |
|   InlineTool: ✓ Read src/main.rs (120 lines)                             |
|   BlockTool:  ┌─ Bash: cargo check ──────────────────────────────────────┐|
|               │ Compiling frontal v0.1.0...                              │|
|               │ Finished `dev` profile [unoptimized + debuginfo]         │|
|               └─ (Click to collapse · 10 lines) ─────────────────────────┘|
|                                                                          |
| 📝 TextPart (Markdown Streaming)                                         |
|   <markdown streaming={true} internalBlockMode="top-level">              |
|   Renderização contínua com tabelas em grid e syntax highlighting Shiki. |
|                                                                          |
| 📊 Rodapé do Turno                                                       |
|   build · claude-3-7-sonnet · 4.8s · $0.012                              |
+--------------------------------------------------------------------------+
```

### C. Cards de Ferramentas e Bounding Visual
1. **`InlineTool` / `InlineToolRow`**:
   - Usado para operações sucintas (`read`, `glob`, `grep`, comandos rápidos sem output).
   - Ícone de 2 caracteres (`INLINE_TOOL_ICON_WIDTH = 2`): `~ Preparing...` (itálico), `Spinner` (running), `✓` (sucesso), riscado com `TextAttributes.STRIKETHROUGH` (rejeitado), ou `✗` (erro). Clique expande o erro inline.
2. **`BlockTool`**:
   - Card retangular com borda esquerda (`SplitBorder.customBorderChars`), realce de hover (`onMouseOver`).
   - Usado para comandos de shell, escritas de arquivo e diffs.
3. **Mecânica de Truncamento Visual (`collapseToolOutput`)**:
   - Implementado em `src/util/collapse-tool-output.ts`.
   - Limite visual do Shell: `maxLines = 10`, `maxChars = 10 * width`.
   - Limite visual genérico: `maxLines = 3`.
   - Se o texto exceder o limite, o componente trunca a visualização mantendo a linha de corte e exibe o botão interativo `"Click to expand"` / `"Click to collapse"`.
4. **Renderização de Diffs (`<diff>`)**:
   - Para ferramentas `edit` e `apply_patch`, utiliza o elemento nativo `<diff>` do OpenTUI.
   - Alterna entre modo lado a lado (`split`) ou unificado (`unified`) conforme a largura (`MIN_SPLIT_WIDTH = 100`).
   - Cores semânticas completas: `addedBg`, `removedBg`, `contextBg`, `lineNumberBg`, `wrapMode: "word"`.

### D. Subagentes e Rodapé Especializado (`SubagentFooter`)
- Card `Task`: Sincroniza a sessão filha via `sync.session.sync(sessionID)`, exibindo o progresso com contagem de ferramentas executadas (`tools()`), ferramenta ativa atual (`current()`) e retry com tempo decorrido. Clique navega diretamente para a sessão filha.
- **`SubagentFooter`**:
  - Exibido quando a sessão possui `parent_id`.
  - Mostra a posição da tarefa: `(X of Y)`.
  - Mostra consumo de tokens, uso percentual da janela de contexto (`%`) e custo total em USD (`session.cost`).
  - Fornece atalhos de navegação rápida:
    - `<leader>p`: Retorna à sessão pai (`session.parent`).
    - `<leader>[`: Alterna para o subagente anterior (`session.child.previous`).
    - `<leader>]`: Alterna para o próximo subagente (`session.child.next`).

---

## 4. O Editor de Prompt e Mecanismo de Entrada (`src/component/prompt/`)

O editor de prompt do OpenCode é um subsistema avançado de edição de texto com suporte a partes virtuais, expansão de colagem, auto-completar e persistência.

### A. Primitiva de Textarea e Extmarks Virtuais
1. **Componente Base**: Baseado no `TextareaRenderable` de `@opentui/core`.
2. **Altura Dinâmica (`maxHeight`)**:
   `maxHeight = createMemo(() => tuiConfig.prompt?.max_height ?? Math.max(6, Math.floor(dimensions().height / 3)))`.
3. **Sistema de Extmarks (`prompt-part`)**:
   - O OpenCode registra o tipo de extmark: `input.extmarks.registerType("prompt-part")`.
   - Partes não-textuais (menções de arquivo `@file.ts`, agentes `@plan`, texto colado) são marcadas no buffer visual como extmarks com cores e estilos próprios (`extmark.file`, `extmark.agent`, `extmark.paste`).
   - Mapeamento bidirecional mantido via `extmarkToPartIndex: Map<number, number>`.
   - A função `syncExtmarksWithPromptParts()` sincroniza as coordenadas reais de início e fim no array de partes à medida que o usuário digita ou apaga caracteres.

### B. Expansão de Textos Colados (`expandTrackedPastedText`)
- Quando textos longos são colados no terminal (>= 3 linhas ou > 150 caracteres), o OpenCode não polui a área de digitação.
- O buffer do textarea recebe um placeholder compacto formatado como extmark: `[Pasted ~18 lines] `.
- No momento da submissão para a API, a função `expandTrackedPastedText` (em `src/prompt/part.ts`) reordena os intervalos em ordem decrescente de índice (`b.start - a.start`) e recompõe o texto bruto integral sem deslocar posições anteriores.

### C. Pipeline de Submissão e Suporte a IME
- **Duplo Defer para IME**:
  No evento `onSubmit`, o OpenCode executa `setTimeout(() => setTimeout(() => submit(), 0), 0)`. Essa espera em dois ticks do event loop garante que composições de teclado asiáticas (chinês, japonês, coreano) consolidem o buffer de texto antes da leitura de `input.plainText`.
- **Roteamento de Submissão**:
  1. Comandos de Saída (`exit`, `quit`, `:q`): invoca encerramento.
  2. Modo Shell (`!` no início do buffer): despacha `session.shell()`.
  3. Slash Commands (`/command`): extrai argumentos e invoca `session.command()`.
  4. Prompt Comum: despacha `session.prompt()` enviando o texto mesclado com partes anexadas e arquivos.
- **Retenção de Rascunho**: Se o usuário cancelar a digitação com `Ctrl+C`, rascunhos com 20 ou mais caracteres (`DRAFT_RETENTION_MIN_CHARS = 20`) são gravados automaticamente no histórico para evitar perda de dados acidental.

### D. Sistema de Autocomplete (`autocomplete.tsx`)
O popup de auto-completar abre **para cima** da caixa de digitação (`top = anchor.y - height`):
1. **Gatilhos**:
   - `@`: Menção de arquivos, agentes, repositórios referenciados e recursos MCP.
   - `/`: Slash commands registrados no keymap e no servidor.
   - `#`: Sufixo de intervalo de linhas em arquivos (regex `/^(\d+)(?:-(\d*))?$/`, e.g. `@src/main.rs#15-30`).
2. **Ranqueamento Fuzzy e Frecency**:
   - Arquivos locais são consultados no backend via indexador `fff` (que já aplica recência e bônus de caminho).
   - Comandos e agentes são filtrados via `fuzzysort.go` com multiplicador de frecência:
     $$\text{Score Final} = \text{score} \times (1 + \text{frecencyScore})$$
3. **Fórmula de Frecency (`src/prompt/frecency.tsx`)**:
   Armazena até 1.000 entradas em `frecency.jsonl` sob a fórmula de decaimento diário:
   $$\text{Frecency} = \frac{\text{frequência}}{1 + \frac{\text{Date.now}() - \text{últimoAcesso}}{86.400.000}}$$

### E. Histórico e Stash
- **Histórico (`history.tsx`)**: Persistido em `prompt-history.jsonl` (máximo de 50 entradas). Navegação via setas `Up`/`Down`. O `Up` move o cursor para o início do texto na primeira linha visual antes de carregar o comando anterior.
- **Stash (`stash.tsx` / `DialogStash`)**: Permite empilhar rascunhos com `<leader>s` e desempilhar com `<leader>S`, exibindo lista de rascunhos salvos com confirmação de deleção em duas etapas (`ctrl+d`).

### F. Integração com Editores Externos ($EDITOR e Zed)
- **Editor Externo Padrão (`src/editor.ts`)**:
  - Resolve `$VISUAL` ou `$EDITOR`.
  - Gera arquivo temporário `os.tmpdir()/${Date.now()}.md`.
  - Suspende o renderer (`renderer.suspend()`), limpa o buffer de vídeo e dispara o processo filho com `stdio: inherit`.
  - Ao encerrar, limpa o arquivo temporário, retoma o renderer (`renderer.resume()`) e remapeia as partes e extmarks.
- **Integração Nativa com Zed (`src/editor-zed.ts`)**:
  - Detecta se o terminal está rodando dentro do Zed (`ZED_TERM=true` ou `TERM_PROGRAM=zed`).
  - Lê diretamente o banco SQLite do Zed em `~/.local/share/zed/db/0-stable/db.sqlite` com `bun:sqlite` (`readonly: true`).
  - Identifica o arquivo ativo e seleções correntes na tabela `editor_selections`.
  - Converte offsets de bytes UTF-8 para posições de caracteres JavaScript.
  - Exibe a seleção no rodapé do prompt (ex.: `main.rs#10-25`) e injeta o trecho de código selecionado como contexto na mensagem.

---

## 5. Diálogos Modais, Keymaps, Temas e Diff Viewer

### A. O Subsistema de Diálogos (`src/ui/dialog.tsx`)
1. **Gerenciamento de Pilha**:
   - `stack: { element: JSX.Element; onClose?: () => void }[]`.
   - Modais possuem tamanhos padronizados: `medium` (60 cols), `large` (88 cols), `xlarge` (116 cols).
   - Posicionados com `paddingTop = dimensions().height / 4`.
2. **Backdrop e Focus Trapping**:
   - Overlay em tela cheia com `zIndex: 3000` e cor translúcida `RGBA.fromInts(0, 0, 0, 150)`.
   - Clique fora fecha o diálogo caso não haja seleção de texto em curso.
   - Empilha o modo de teclado `"modal"` via `modeStack.push("modal")`, desativando atalhos de navegação da tela de fundo.
   - Preserva o elemento focado antes da abertura e restaura o foco (`refocus()`) ao fechar.
   - Teclas `Escape` e `Ctrl+C` desempilham o modal imediatamente.
3. **Componente Genérico `DialogSelect<T>`**:
   - Base para diálogos de seleção. Implementa busca fuzzy com `fuzzysort`, agrupamento por categorias, colapso de seções e navegação por teclado (`up`/`down`, `pageup`/`pagedown`, `home`/`end`, `return`).

### B. Catálogo de Diálogos Nativos

| Modal | Componente | Destaques Técnicos |
| :--- | :--- | :--- |
| **Command Palette** | `command-palette.tsx` | Lista comandos registrados no keymap via `getCommandEntries`, priorizando comandos sugeridos. Ativado por `Ctrl+P`. |
| **Model Selector** | `dialog-model.tsx` | Agrupa modelos em *Favoritos*, *Recentes* e *Provedores*. Permite favoritar com `Ctrl+F` e configurar provedores com `Ctrl+A`. |
| **Session List** | `dialog-session-list.tsx` | Lista de conversas com busca em debounce de 150ms, pin de sessões (`Ctrl+F`), renomeação (`Ctrl+R`) e exclusão em duas etapas (`Ctrl+D`). |
| **MCP Manager** | `dialog-mcp.tsx` | Status visual de servidores MCP (`✓ Enabled`, `○ Disabled`, `⋯ Loading`). Alternância de servidores via tecla `Espaço`. |
| **Workspaces / Worktrees** | `dialog-workspace-*.tsx` | Gerenciamento de worktrees com migração de sessões (*warp*), verificação de conflitos de VCS e visualização de arquivos alterados antes da troca. |
| **Theme Selector** | `dialog-theme-list.tsx` | Pré-visualização ao vivo: altera o tema em tempo real ao navegar na lista; se cancelado com `Escape`, restaura o tema inicial automaticamente. |
| **Provider Connect** | `dialog-provider.tsx` | Assistente de autenticação para provedores com suporte a OAuth automático, fluxo de código manual e chave de API direta. |

### C. Sistema de Keymaps e Modos de Teclado (`src/keymap.tsx`)
O OpenCode implementa uma máquina de estados de teclado multicamadas com Leader Key cronometrada:
1. **Modos Operacionais**:
   - `base` (`OPENCODE_BASE_MODE`): Modo padrão de navegação da aplicação.
   - `modal`: Ativo quando há um diálogo aberto na tela.
   - `input`: Ativo sob foco em textareas, habilitando atalhos de edição de texto.
2. **Leader Key Cronometrada (`registerTimedLeader`)**:
   - Tecla líder padrão: `Ctrl+X`.
   - Timeout configurável (`config.leader_timeout`). Se o usuário não pressionar a tecla subsequente no intervalo, a sequência é cancelada.
3. **Mapeamento de Atalhos Globais e Base**:
   - `session.list`: `<leader>l`
   - `session.new`: `<leader>n`
   - `session.quick_switch.1..9`: `<leader>1` até `<leader>9` (troca instantânea de sessão)
   - `command.palette.show`: `Ctrl+P`
   - `model.list`: `<leader>m`
   - `model.cycle_recent`: `F2` (reverso: `Shift+F2`)
   - `agent.list`: `<leader>a`
   - `agent.cycle`: `Tab` (reverso: `Shift+Tab`)
   - `session.timeline`: `<leader>g`
   - `session.export`: `<leader>x`
   - `session.compact`: `<leader>c`
   - `session.sidebar.toggle`: `<leader>b`

### D. Theming e 33 Temas Nativos
- **Tokens de Cor Semânticos**: A interface `Theme` expõe mais de 40 tokens RGBA estruturados (`primary`, `accent`, `background`, `backgroundPanel`, `border`, `diffAddedBg`, `syntax*`, etc.).
- **Catálogo de 33 Temas JSON**: Localizados em `src/theme/assets/` com validação de schema:
  `aura`, `ayu`, `carbonfox`, `catppuccin`, `catppuccin-frappe`, `catppuccin-macchiato`, `cobalt2`, `cursor`, `dracula`, `everforest`, `flexoki`, `github`, `gruvbox`, `kanagawa`, `lucent-orng`, `material`, `matrix`, `mercury`, `monokai`, `nightowl`, `nord`, `one-dark`, `opencode`, `orng`, `osaka-jade`, `palenight`, `rosepine`, `solarized`, `synthwave84`, `tokyonight`, `vercel`, `vesper`, `zenburn`.
- **Motor de Syntax Highlighting da TUI (Tree-sitter WASM)**:
  - Ao contrário das interfaces web/desktop que utilizam **Shiki** (`@shikijs/stream`), a TUI de terminal do OpenCode executa renderização de sintaxe de altíssima performance diretamente no buffer do terminal através do **OpenTUI integrado a WebAssembly (WASM)**.
  - O arquivo `packages/tui/src/parsers-config.ts` configura 34 gramáticas compiladas em `.wasm` (Rust, Python, Go, TypeScript, C++, Bash, etc.) e compila dinamicamente consultas de captura de sintaxe (`highlights.scm`, `locals.scm`) originárias do ecossistema Neovim/Tree-sitter.
  - Suporte a Markdown nativo e renderização de blocos de código com streaming incremental sem repintura completa do terminal.

### E. Terminal Embutido e Conexão PTY Segura
- **Renderização de Terminal PTY**: Componentes de terminal embutidos na TUI (`TerminalView`) interagem com o daemon do backend através de conexões WebSocket dedicadas.
- **Handshake de Autenticação com Ticket**: Para blindar a conexão contra hijacking e acessos não autorizados locais, a TUI realiza uma chamada HTTP prévia para `POST /api/pty/:ptyID/connect-token`. O ticket de uso único emitido é repassado no parâmetro de consulta `?ticket=` e validado pelo servidor via cabeçalho `x-opencode-ticket`, estabelecendo a ponte de I/O em tempo real.

### F. O Visualizador de Diffs (`DiffViewer`)
Localizado em `src/feature-plugins/system/diff-viewer.tsx`:
1. **Modos de Diff**:
   - `"git"`: Diff da working tree contra `HEAD` com 12 linhas de contexto.
   - `"branch"`: Comparação do branch atual contra o branch padrão do repositório.
   - `"last-turn"`: Alterações geradas especificamente no último turno do assistente.
2. **Árvore de Arquivos Inteligente (`diff-viewer-file-tree.tsx`)**:
   - Concatena automaticamente cadeias de diretórios de filho único (ex.: `src/components/ui/` em um único nó colapsado).
   - Exibe status do Git (`A`, `D`, `M`) e suporte a marcação de arquivo revisado via tecla `m` (esmaecendo cores para indicar progresso).
3. **Navegação por Hunks**:
   - Pula entre hunks de diff com as teclas `]` (`next_hunk`) e `[` (`previous_hunk`), calculando a coordenada visual exata das linhas com prefixo `@@` e rolando o painel.
   - Pula entre arquivos com `n` (`next_file`) e `p` (`previous_file`).
   - Alterna foco entre árvore e patches via `Tab`.

---

## 6. Sistema de Atenção, Áudio e Animações em Framebuffer

1. **Engine de Áudio Nativo (`src/audio.ts`)**:
   - Encapsula o subsistema de áudio do `@opentui/core`.
   - Carrega arquivos MP3 em memória via `node:fs/promises.readFile` e armazena em cache.
   - Soundpack embutido (`bip-bop-01.mp3`, `bip-bop-03.mp3`, `staplebops-06.mp3`, `nope-03.mp3`, `yup-01.mp3`).
2. **Notificações Baseadas em Foco (`src/attention.ts`)**:
   - Monitora eventos de foco e desfoque do terminal (`renderer.on("focus")`, `on("blur")`).
   - Dispara sons e notificações de desktop via escape sequences OSC 9 / OSC 777 quando perguntas ou permissões necessitam de intervenção com o terminal em segundo plano.
3. **Animação em Framebuffer 30 FPS (`BgPulse`)**:
   - Componente `GoUpsellArtRenderable` herdando de `FrameBufferRenderable`.
   - Renderiza anéis de pulso de atenção (*pulse rings*) e efeito de respiração diretamente no framebuffer a 30 FPS usando caracteres de meio bloco (`▀`, `█`) com interpolação de canais RGB.

---

## 7. Comparativo Direto: OpenCode TUI vs Agy Bubble Tea UI

| Dimensão Técnica | Antigravity CLI (`agy` - Bubble Tea) | OpenCode TUI (SolidJS + OpenTUI) |
| :--- | :--- | :--- |
| **Paradigma de Interface** | Elm Architecture (TEA) com Model / Update / View procedurais | Reatividade fina orientada a Sinais com JSX declarativo |
| **Engine de Layout** | Flexbox procedural manual via Lip Gloss v2 | Flexbox nativo para terminal via `<box>` e `<scrollbox>` |
| **Árvore de Componentes** | 48 modelos Bubble Tea hierárquicos isolados | Árvore reativa com 28 Context Providers e slots de plugins |
| **Editor de Entrada** | `EditArea` customizado com UAX #29 em Go | `TextareaRenderable` com Extmarks virtuais e placeholders |
| **Tratamento de Colagem** | Buffer linear comum | Substituição por extmark `[Pasted ~X lines]` e expansão reversa |
| **Autocomplete** | Fila simples de menções `@` e `/` | Popup com abertura para cima, `#` para linhas e Frecency decay |
| **Suporte a Editores** | Sem integração externa | `$VISUAL` / `$EDITOR` com suspensão de renderer e integração Zed SQLite |
| **Estratégia de Viewport** | Alternância estrita: `AltScreen` vs `Inline` | `AltScreen` permanente com canvas virtual e scrollbox |
| **Navegação Multissessão** | Sessão única por execução do binário | Slots de quick switch 1-9 (`<leader>1..9`) e bifurcação de timeline |
| **Subagentes na Interface** | Linhas lineares sem controles de árvore | Card com ferramentas ativas e `SubagentFooter` (`(X of Y)`, tokens, cost) |
| **Diff Viewer** | Diff inline em texto formatado | Visualizador completo com árvore colapsável, split/unified e salto `[` / `]` |
| **Notificações Sensoriais** | Terminal Bell (`\a`) simples | Engine de áudio nativo MP3 + notificações OSC 9/777 + animação Framebuffer |

---

## 8. Diretrizes de Arquitetura para o Frontal em Rust (Ratatui + Crossterm)

A engenharia reversa do OpenCode TUI estabelece as soluções ideais para reproduzir essa experiência no Frontal em Rust:

1. **Layout e Viewport**:
   - Utilizar `ratatui::layout::Layout` em modo flexível para reproduzir o particionamento responsivo (conversa fluida + sidebar de 42 colunas colapsável).
   - Implementar histórico com buffer virtual delimitado, ancorando a rolagem no rodapé durante o streaming de tokens (`sticky scroll`).
2. **Editor Multiline e Extmarks**:
   - Utilizar a crate `tui-textarea` estendida com suporte a estilos inline (spans de estilo para simular extmarks para menções `@` e tokens de texto colado).
   - Adotar a lógica de expansão reversa de placeholders para evitar travamentos de renderização em pastes gigantescos.
3. **Máquina de Estados de Modais e Foco**:
   - Criar uma pilha explícita `DialogStack` no estado global do Frontal, com overlay escurecido (caracteres `░` ou cores atenuadas com alpha blending) e captura incondicional da tecla `Escape`.
4. **Autocomplete Flutuante**:
   - Renderizar o popup de sugestões flutuando imediatamente acima da caixa de digitação via `ratatui::widgets::Clear` e cálculo de área `Rect { y: prompt_y - height, height, .. }`.
5. **Navegação Multissessão**:
   - Implementar abas e atalhos rápidos `Alt+1` a `Alt+9` no Frontal, viabilizando monitoramento paralelo de múltiplos agentes do `agy`.
