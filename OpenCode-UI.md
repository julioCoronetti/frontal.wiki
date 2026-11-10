# Technical Specification: OpenCode Terminal User Interface (TUI)

Exhaustive technical dossier on the terminal user interface (TUI) of **OpenCode** (`github.com/anomalyco/opencode`), built with **SolidJS** (`solid-js@1.9.10`) and **OpenTUI** (`@opentui/core`, `@opentui/solid`, `@opentui/keymap`), based on strict reverse engineering of the `packages/tui` package.

---

## 1. OpenTUI Integration, Rendering Pipeline, and Lifecycle

The OpenCode TUI departs from the classical procedural or pure event-loop model (such as Elm/TEA in Bubble Tea) in favor of a **reactive signal-oriented component tree (SolidJS)** rendered directly to the terminal buffer via **OpenTUI**.

### A. Renderer Initialization (`createCliRenderer`)
The entry point resides in `packages/tui/src/app.tsx` (`Tui.run`), wrapped in a managed Effect-TS scope (`Effect.scoped`):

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

1. **Renderer Operational Parameters**:
   - `targetFps: 60`: Framerate locked at 60 FPS with signal-driven on-demand rendering.
   - `exitOnCtrlC: false`: The renderer does not terminate the process on `Ctrl+C`. Interrupt handling is managed by the keymap and prompt/session state machine.
   - `useKittyKeyboard: {}`: Enables the Kitty advanced keyboard protocol for precise modifiers (Super, Alt, Ctrl), distinction between `Enter` and `Shift+Enter`, and key release events.
   - `useMouse`: Captures mouse click, selection, and wheel events conditional on user configuration.
2. **Color Warmup and Theme Detection**:
   - Prior to visual mounting, calls `renderer.getPalette({ size: 16 })` in the background to mitigate visual flashes.
   - Executes `renderer.waitForThemeMode(1000)` to detect dark or light terminal mode via OSC escape sequences (`\x1b[?997;1n` / `\x1b[?997;2n`) or RGB luminance calculation (`0.299*r + 0.587*g + 0.114*b > 0.5`).
3. **Reactive Sizing (`useTerminalDimensions`)**:
   - The root container subscribes to terminal dimensions:
     ```tsx
     <box
       width={dimensions().width}
       height={dimensions().height}
       flexDirection="column"
       backgroundColor={theme.background}
     >
     ```
   - The reactive signal `dimensions()` propagates instantaneous resizes across the entire JSX tree, recalculating sidebar widths, diff panels, and prompt height constraints.

### B. Lifecycle, Suspension, and Teardown (`destroyRenderer`)
- **Safe Teardown (`src/util/renderer.ts`)**:
  - Restores terminal title to empty: `renderer.setTerminalTitle("")`.
  - Verifies whether renderer is destroyed (`isDestroyed`) before calling `renderer.destroy()`.
- **Operational Signals**:
  - Listens to `SIGHUP` for graceful termination.
  - Suspension via `SIGTSTP` (`terminal.suspend`): suspends renderer (`renderer.suspend()`), flushes buffers, waits for `SIGCONT`, and raises `process.kill(0, "SIGTSTP")`.
  - Clears residual Windows console buffers via `win32DisableProcessedInput()` and `win32FlushInputBuffer()`.

---

## 2. The Context Providers Tree

In `packages/tui/src/app.tsx`, the SolidJS application is wrapped in a strict stack of **28 Context Providers**, arranged in the following hierarchical order (outermost to innermost):

| # | Provider | File | Technical Responsibility |
| :---: | :--- | :--- | :--- |
| **1** | `ExitProvider` | `context/exit.tsx` | Intercepts shutdown requests (`exit(reason)`), stores reason, and destroys renderer. |
| **2** | `EpilogueProvider` | `context/epilogue.tsx` | Captures formatted epilogue text (`sessionEpilogue`) for stdout display after exiting TUI mode. |
| **3** | `ErrorBoundary` | *SolidJS* | Catches runtime rendering exceptions and renders `<ErrorComponent />`. |
| **4** | `TuiPathsProvider` | `context/runtime.tsx` | Supplies system paths (`cwd`, `home`, `state`, `worktree`). |
| **5** | `TuiTerminalEnvironmentProvider` | `context/runtime.tsx` | Detects multiplexers (`tmux`, `screen`) and display servers (`wayland`, `x11`). |
| **6** | `TuiStartupProvider` | `context/runtime.tsx` | Boot metadata (`initialRoute`, fast boot flag `skipInitialLoading`). |
| **7** | `ClipboardProvider` | `context/clipboard.tsx` | Cross-platform abstraction for clipboard read/write. |
| **8** | `OpencodeKeymapProvider` | `keymap.tsx` | Central `@opentui/keymap` instance, keybinding modes (`base`, `modal`, `input`), and conflict resolution. |
| **9** | `ArgsProvider` | `context/args.tsx` | Injects CLI arguments (`sessionID`, `fork`, `continue`, `agent`, `model`, etc.). |
| **10** | `KVProvider` | `context/kv.tsx` | Persistent key-value reactive storage with `kv.signal<T>()` reactive method. |
| **11** | `ToastProvider` | `ui/toast.tsx` | Non-blocking toast notification visual queue and rendering. |
| **12** | `RouteProvider` | `context/route.tsx` | Internal screen routing (`home`, `session`, `plugin`). |
| **13** | `TuiConfigProvider` | `config/index.tsx` | Consolidated user configurations (`mouse`, `diff_style`, `cursor`, `attention`). |
| **14** | `PluginRuntimeProvider` | `plugin/runtime.tsx` | Plugin host runtime and visual extension slots (`<Slot>`). |
| **15** | `SDKProvider` | `context/sdk.tsx` | HTTP/SSE client connected to the OpenCode core. |
| **16** | `PermissionProvider` | `context/permission.tsx` | User permission request queue and auto-approval toggle. |
| **17** | `ProjectProvider` | `context/project.tsx` | Project metadata, Git repositories, and worktrees. |
| **18** | `SyncProvider` | `context/sync.tsx` | Central reactive cache sync engine (messages, sessions, providers, MCP). |
| **19** | `DataProvider` | `context/data.tsx` | Computed selectors for models, agent variants, and tools. |
| **20** | `ThemeProvider` | `context/theme.tsx` | Semantic color tokens, syntax parser, and dark/light mode detection. |
| **21** | `LocalProvider` | `context/local.tsx` | Transient local state (active model, active agent, quick switch slots 1-9). |
| **22** | `PromptStashProvider` | `component/prompt/stash.tsx` | Stacked temporary prompt drafts (*stashes*). |
| **23** | `DialogProvider` | `ui/dialog.tsx` | Modal stack and management (`stack`, resizing, focus). |
| **24** | `FrecencyProvider` | `component/prompt/frecency.tsx` | Frequency and recency algorithm for autocomplete ranking. |
| **25** | `PromptHistoryProvider` | `component/prompt/history.tsx` | Persistent prompt history for arrow-key navigation. |
| **26** | `PromptRefProvider` | `context/prompt.tsx` | Reactive bridge for direct access to the active prompt editor. |
| **27** | `EditorContextProvider` | `context/editor.ts` | External editor integration and Zed/VSCode selection extraction. |
| **28** | `LocationProvider` | `context/location.tsx` | Execution directory and associated workspace identifier. |

---

## 3. The Session Route (`src/routes/session/`)

The conversation route resides in `packages/tui/src/routes/session/index.tsx` (~2,700 lines) and implements the primary user workspace.

### A. Structural Layout and Viewport
The layout is mounted using Flexbox:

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

1. **Absence of Fixed Vertical Header**:
   - To maximize usable vertical terminal area, OpenCode does not render fixed header bars at the top of the conversation.
   - Conversation title and status are reflected in the terminal window title via OSC escape sequences (`renderer.setTerminalTitle('OC | ' + title)`) or assigned to the `sidebar_title` slot.
2. **Responsive Sidebar (42 Columns)**:
   - On wide screens (`width >= 120`), reserves 42 lateral columns in contiguous horizontal layout.
   - On compact screens (`width < 120`), the sidebar opens as a floating overlay with dimmed backdrop (`RGBA.fromInts(0, 0, 0, 70)`).
3. **Scroll Mechanics and Sticky Bottom**:
   - `<scrollbox>` operates natively with `stickyScroll={true}` and `stickyStart="bottom"`.
   - Streaming tokens keep the viewport anchored to the bottom unless the user has manually scrolled up.
   - `toBottom()` (with `setTimeout(..., 50)`) forces programmatic scrolling upon sending commands, switching sessions, or rolling back.
   - Mouse wheel acceleration (`scrollAcceleration`): applies `CustomSpeedScroll(3)` by default or `MacOSScrollAccel()` when configured.
   - Jumping between messages: `scrollToMessage("next" | "prev")` computes child visual coordinates (`child.y - scroll.y - 1`) for rapid traversal.
4. **Virtualization**:
   - OpenCode avoids heavy web DOM virtualizers (like TanStack Virtual). Rendering cost mitigation is handled directly by OpenTUI's **buffer-time culling**, discarding nodes outside viewport bounds.

### B. Decomposed Message Part Rendering
Messages are rendered via `<Dynamic component={PART_MAPPING[part.type]} />`:

```text
+--------------------------------------------------------------------------+
| USER MESSAGE                                                             |
| ▌ Side border with agent color (theme.secondary / agent.color)           |
| ▌ [File: src/main.rs] [File: Cargo.toml]                                 |
| ▌ Prompt text submitted by the user                                      |
+--------------------------------------------------------------------------+
| ASSISTANT RESPONSE                                                       |
|                                                                          |
| ⚙ ReasoningPart (Thinking Block)                                         |
|   ┌─ [Spinner] Thinking: analyzing type structure · 3.2s ────────────────┐|
|   │ Internal reasoning text with subtle syntax highlighting              │|
|   └──────────────────────────────────────────────────────────────────────┘|
|                                                                          |
| 🛠 ToolPart (Execution Cards)                                             |
|   InlineTool: ✓ Read src/main.rs (120 lines)                             |
|   BlockTool:  ┌─ Bash: cargo check ──────────────────────────────────────┐|
|               │ Compiling frontal v0.1.0...                              │|
|               │ Finished `dev` profile [unoptimized + debuginfo]         │|
|               └─ (Click to collapse · 10 lines) ─────────────────────────┘|
|                                                                          |
| 📝 TextPart (Markdown Streaming)                                         |
|   <markdown streaming={true} internalBlockMode="top-level">              |
|   Continuous rendering with grid tables and Shiki syntax highlighting.   |
|                                                                          |
| 📊 Turn Footer                                                           |
|   build · claude-3-7-sonnet · 4.8s · $0.012                              |
+--------------------------------------------------------------------------+
```

### C. Tool Cards and Visual Bounding
1. **`InlineTool` / `InlineToolRow`**:
   - Concise operations (`read`, `glob`, `grep`, fast zero-output commands).
   - 2-char icon (`INLINE_TOOL_ICON_WIDTH = 2`): `~ Preparing...` (italic), `Spinner` (running), `✓` (success), struck-through with `TextAttributes.STRIKETHROUGH` (rejected), or `✗` (error). Clicking expands error inline.
2. **`BlockTool`**:
   - Rectangular card with left border (`SplitBorder.customBorderChars`), hover highlight (`onMouseOver`).
   - Used for shell commands, file writes, and diffs.
3. **Visual Truncation Mechanics (`collapseToolOutput`)**:
   - Implemented in `src/util/collapse-tool-output.ts`.
   - Shell visual limit: `maxLines = 10`, `maxChars = 10 * width`.
   - Generic visual limit: `maxLines = 3`.
   - If output exceeds limit, truncates view at cutoff line and displays interactive `"Click to expand"` / `"Click to collapse"` button.
4. **Diff Rendering (`<diff>`)**:
   - Uses native OpenTUI `<diff>` element for `edit` and `apply_patch`.
   - Toggles between side-by-side (`split`) or unified mode based on width (`MIN_SPLIT_WIDTH = 100`).
   - Full semantic colors: `addedBg`, `removedBg`, `contextBg`, `lineNumberBg`, `wrapMode: "word"`.

### D. Subagents and Specialized Footer (`SubagentFooter`)
- **`Task` Card**: Syncs child session via `sync.session.sync(sessionID)`, displaying progress with executed tools counter (`tools()`), active tool (`current()`), and elapsed time retry. Click navigates directly to child session.
- **`SubagentFooter`**:
  - Rendered when session has `parent_id`.
  - Displays task position: `(X of Y)`.
  - Displays token consumption, context window utilization percentage (`%`), and total cost in USD (`session.cost`).
  - Rapid navigation shortcuts:
    - `<leader>p`: Return to parent session (`session.parent`).
    - `<leader>[`: Switch to previous subagent (`session.child.previous`).
    - `<leader>]`: Switch to next subagent (`session.child.next`).

---

## 4. The Prompt Editor and Input Mechanism (`src/component/prompt/`)

The OpenCode prompt editor is an advanced text-editing subsystem supporting virtual parts, paste expansion, autocomplete, and persistence.

### A. Textarea Primitive and Virtual Extmarks
1. **Base Component**: Built on `TextareaRenderable` from `@opentui/core`.
2. **Dynamic Height (`maxHeight`)**:
   `maxHeight = createMemo(() => tuiConfig.prompt?.max_height ?? Math.max(6, Math.floor(dimensions().height / 3)))`.
3. **Extmarks System (`prompt-part`)**:
   - Registers extmark type: `input.extmarks.registerType("prompt-part")`.
   - Non-text parts (`@file.ts` file mentions, `@plan` agent mentions, pasted text) are tagged in the visual buffer as extmarks with distinct styles (`extmark.file`, `extmark.agent`, `extmark.paste`).
   - Bidirectional mapping maintained via `extmarkToPartIndex: Map<number, number>`.
   - `syncExtmarksWithPromptParts()` updates real start/end coordinates in the parts array as characters are typed or deleted.

### B. Pasted Text Expansion (`expandTrackedPastedText`)
- When long text is pasted into the terminal (>= 3 lines or > 150 characters), OpenCode avoids polluting the typing area.
- Textarea buffer receives a compact extmark placeholder: `[Pasted ~18 lines] `.
- Upon submission to the API, `expandTrackedPastedText` (in `src/prompt/part.ts`) reverses the intervals by descending index (`b.start - a.start`) and reconstructs the full raw text without shifting earlier offsets.

### C. Submission Pipeline and IME Support
- **Double Defer for IME**:
  On `onSubmit`, OpenCode executes `setTimeout(() => setTimeout(() => submit(), 0), 0)`. This two-tick wait ensures Asian keyboard composition engines (CJK) consolidate the text buffer before reading `input.plainText`.
- **Submission Routing**:
  1. Exit commands (`exit`, `quit`, `:q`): triggers teardown.
  2. Shell mode (`!` at buffer start): dispatches `session.shell()`.
  3. Slash commands (`/command`): parses arguments and calls `session.command()`.
  4. Standard prompt: calls `session.prompt()` passing text merged with attached parts and files.
- **Draft Retention**: If user cancels input via `Ctrl+C`, drafts with 20 or more characters (`DRAFT_RETENTION_MIN_CHARS = 20`) are saved to history to prevent accidental data loss.

### D. Autocomplete System (`autocomplete.tsx`)
Opens upward above the input box (`top = anchor.y - height`):
1. **Triggers**:
   - `@`: Mentions of files, agents, referenced repositories, and MCP resources.
   - `/`: Slash commands registered in keymap and server.
   - `#`: File line range suffix (regex `/^(\d+)(?:-(\d*))?$/`, e.g., `@src/main.rs#15-30`).
2. **Fuzzy Ranking and Frecency**:
   - Local files queried in backend via `fff` indexer (which applies recency and path bonuses).
   - Commands and agents filtered via `fuzzysort.go` with frecency multiplier:
     $$\text{Final Score} = \text{score} \times (1 + \text{frecencyScore})$$
3. **Frecency Formula (`src/prompt/frecency.tsx`)**:
   Stores up to 1,000 entries in `frecency.jsonl` using daily decay:
   $$\text{Frecency} = \frac{\text{frequency}}{1 + \frac{\text{Date.now}() - \text{lastAccess}}{86400000}}$$

### E. History and Stash
- **History (`history.tsx`)**: Persisted in `prompt-history.jsonl` (max 50 entries). Arrow `Up`/`Down` navigation. `Up` moves cursor to start of first visual line before loading previous command.
- **Stash (`stash.tsx` / `DialogStash`)**: Allows stashing drafts with `<leader>s` and popping with `<leader>S`, displaying saved drafts with two-step deletion confirmation (`ctrl+d`).

### F. External Editor Integration ($EDITOR and Zed)
- **Standard External Editor (`src/editor.ts`)**:
  - Resolves `$VISUAL` or `$EDITOR`.
  - Generates temporary file `os.tmpdir()/${Date.now()}.md`.
  - Suspends renderer (`renderer.suspend()`), clears video buffer, and spawns child process with `stdio: inherit`.
  - On exit, deletes temporary file, resumes renderer (`renderer.resume()`), and remaps parts and extmarks.
- **Native Zed Integration (`src/editor-zed.ts`)**:
  - Detects if running inside Zed terminal (`ZED_TERM=true` or `TERM_PROGRAM=zed`).
  - Reads Zed SQLite database directly at `~/.local/share/zed/db/0-stable/db.sqlite` via `bun:sqlite` (`readonly: true`).
  - Identifies active file and current selections in `editor_selections` table.
  - Converts UTF-8 byte offsets to JavaScript character positions.
  - Displays selection in prompt footer (e.g., `main.rs#10-25`) and injects selected code snippet as message context.

---

## 5. Modal Dialogs, Keymaps, Themes, and Diff Viewer

### A. The Dialog Subsystem (`src/ui/dialog.tsx`)
1. **Stack Management**:
   - `stack: { element: JSX.Element; onClose?: () => void }[]`.
   - Standard modal sizes: `medium` (60 cols), `large` (88 cols), `xlarge` (116 cols).
   - Positioned with `paddingTop = dimensions().height / 4`.
2. **Backdrop and Focus Trapping**:
   - Fullscreen overlay with `zIndex: 3000` and translucent `RGBA.fromInts(0, 0, 0, 150)`.
   - Click outside closes unless text selection in progress.
   - Pushes `"modal"` keybinding mode via `modeStack.push("modal")`, disabling background shortcuts.
   - Restores focus (`refocus()`) on close.
   - `Escape` and `Ctrl+C` pop dialog immediately.
3. **Generic `DialogSelect<T>` Component**:
   - Foundation for selection dialogs with fuzzy search via `fuzzysort`, category grouping, section collapse, and keyboard navigation (`up`/`down`, `pageup`/`pagedown`, `home`/`end`, `return`).

### B. Native Dialog Catalog

| Modal | Component | Technical Highlights |
| :--- | :--- | :--- |
| **Command Palette** | `command-palette.tsx` | Lists commands registered in keymap via `getCommandEntries`, prioritizing suggested commands. Triggered by `Ctrl+P`. |
| **Model Selector** | `dialog-model.tsx` | Groups models into *Favorites*, *Recents*, and *Providers*. Allows favoriting with `Ctrl+F` and configuring providers with `Ctrl+A`. |
| **Session List** | `dialog-session-list.tsx` | Conversation list with 150ms debounce search, session pin (`Ctrl+F`), rename (`Ctrl+R`), and two-step delete (`Ctrl+D`). |
| **MCP Manager** | `dialog-mcp.tsx` | Visual status of MCP servers (`✓ Enabled`, `○ Disabled`, `⋯ Loading`). Server toggling via `Space`. |
| **Workspaces / Worktrees** | `dialog-workspace-*.tsx` | Worktree management with session migration (*warp*), VCS conflict checks, and modified file inspection prior to switching. |
| **Theme Selector** | `dialog-theme-list.tsx` | Live preview: updates theme in real time as user browses list; restores initial theme on `Escape`. |
| **Provider Connect** | `dialog-provider.tsx` | Provider authentication wizard supporting automatic OAuth, manual code flows, and direct API keys. |

### C. Keymap System and Keyboard Modes (`src/keymap.tsx`)
Multi-layered state machine with timed Leader Key:
1. **Operational Modes**:
   - `base` (`OPENCODE_BASE_MODE`): Default application navigation mode.
   - `modal`: Active when a dialog is open.
   - `input`: Active when focused in a textarea, enabling text editing keybindings.
2. **Timed Leader Key (`registerTimedLeader`)**:
   - Default leader: `Ctrl+X`.
   - Configurable timeout (`config.leader_timeout`). Cancels sequence if subsequent key is not pressed within interval.
3. **Global and Base Keybindings**:
   - `session.list`: `<leader>l`
   - `session.new`: `<leader>n`
   - `session.quick_switch.1..9`: `<leader>1` through `<leader>9` (instant session switching)
   - `command.palette.show`: `Ctrl+P`
   - `model.list`: `<leader>m`
   - `model.cycle_recent`: `F2` (reverse: `Shift+F2`)
   - `agent.list`: `<leader>a`
   - `agent.cycle`: `Tab` (reverse: `Shift+Tab`)
   - `session.timeline`: `<leader>g`
   - `session.export`: `<leader>x`
   - `session.compact`: `<leader>c`
   - `session.sidebar.toggle`: `<leader>b`

### D. Theming and 33 Native Themes
- **Semantic Color Tokens**: `Theme` interface exposes 40+ structured RGBA tokens (`primary`, `accent`, `background`, `backgroundPanel`, `border`, `diffAddedBg`, `syntax*`, etc.).
- **33 JSON Themes Catalog in `src/theme/assets/`**:
  `aura`, `ayu`, `carbonfox`, `catppuccin`, `catppuccin-frappe`, `catppuccin-macchiato`, `cobalt2`, `cursor`, `dracula`, `everforest`, `flexoki`, `github`, `gruvbox`, `kanagawa`, `lucent-orng`, `material`, `matrix`, `mercury`, `monokai`, `nightowl`, `nord`, `one-dark`, `opencode`, `orng`, `osaka-jade`, `palenight`, `rosepine`, `solarized`, `synthwave84`, `tokyonight`, `vercel`, `vesper`, `zenburn`.
- **TUI Syntax Highlighting Engine (Tree-sitter WASM)**:
  - Unlike web/desktop interfaces using **Shiki** (`@shikijs/stream`), OpenCode's terminal TUI executes high-performance syntax highlighting directly into the terminal buffer via **OpenTUI integrated with WebAssembly (WASM)**.
  - `packages/tui/src/parsers-config.ts` configures 34 compiled `.wasm` grammars (Rust, Python, Go, TypeScript, C++, Bash, etc.) and compiles syntax query files (`highlights.scm`, `locals.scm`) from the Neovim/Tree-sitter ecosystem.
  - Native Markdown support and code block rendering with incremental streaming without full terminal redraw.

### E. Embedded Terminal and Secure PTY Connection
- **PTY Terminal Rendering**: `TerminalView` components interact with backend daemon via dedicated WebSocket connections.
- **Authenticated Ticket Handshake**: Calls `POST /api/pty/:ptyID/connect-token`, passes ticket via `?ticket=`, validated by server via `x-opencode-ticket` header.

### F. Diff Viewer (`DiffViewer`)
Located in `src/feature-plugins/system/diff-viewer.tsx`:
1. **Diff Modes**:
   - `"git"`: Working tree diff against `HEAD` with 12 lines of context.
   - `"branch"`: Compares current branch against repository default branch.
   - `"last-turn"`: Changes generated specifically in the assistant's last turn.
2. **Intelligent File Tree (`diff-viewer-file-tree.tsx`)**:
   - Automatically collapses single-child directory chains (e.g., `src/components/ui/` into a single node).
   - Displays Git status (`A`, `D`, `M`) and supports marking files as reviewed via `m` (dimming colors to indicate progress).
3. **Hunk Navigation**:
   - Jump between diff hunks via `]` (`next_hunk`) and `[` (`previous_hunk`), calculating visual coordinate of `@@` lines and scrolling.
   - Jump between files with `n` (`next_file`) and `p` (`previous_file`).
   - Switch focus between tree and patches via `Tab`.

---

## 6. Attention System, Audio, and Framebuffer Animations

1. **Native Audio Engine (`src/audio.ts`)**:
   - Wraps `@opentui/core` audio subsystem.
   - Loads MP3 files into memory via `node:fs/promises.readFile` and caches them.
   - Embedded soundpack (`bip-bop-01.mp3`, `bip-bop-03.mp3`, `staplebops-06.mp3`, `nope-03.mp3`, `yup-01.mp3`).
2. **Focus-Based Notifications (`src/attention.ts`)**:
   - Monitors terminal focus/blur (`renderer.on("focus")`, `on("blur")`).
   - Triggers sounds and desktop notifications via OSC 9 / OSC 777 escape sequences when questions or permissions require attention while terminal is backgrounded.
3. **30 FPS Framebuffer Animation (`BgPulse`)**:
   - `GoUpsellArtRenderable` component inheriting from `FrameBufferRenderable`.
   - Renders attention pulse rings and breathing effects directly to framebuffer at 30 FPS using half-block characters (`▀`, `█`) with RGB channel interpolation.

---

## 7. Direct Comparison: OpenCode TUI vs Agy Bubble Tea UI

| Technical Dimension | Antigravity CLI (`agy` - Bubble Tea) | OpenCode TUI (SolidJS + OpenTUI) |
| :--- | :--- | :--- |
| **Interface Paradigm** | Elm Architecture (TEA) with procedural Model / Update / View | Fine-grained Signal-based Reactivity with declarative JSX |
| **Layout Engine** | Manual procedural Flexbox via Lip Gloss v2 | Native terminal Flexbox via `<box>` and `<scrollbox>` |
| **Component Tree** | 48 isolated hierarchical Bubble Tea models | Reactive tree with 28 Context Providers and plugin slots |
| **Input Editor** | Custom `EditArea` with UAX #29 in Go | `TextareaRenderable` with virtual Extmarks and placeholders |
| **Paste Handling** | Standard linear buffer | Extmark placeholder `[Pasted ~X lines]` with reverse expansion |
| **Autocomplete** | Simple `@` and `/` mention queue | Upward popup, `#` line suffix, and daily Frecency decay |
| **Editor Integration** | No external integration | `$VISUAL` / `$EDITOR` with renderer suspension and Zed SQLite integration |
| **Viewport Strategy** | Strict toggling: `AltScreen` vs `Inline` | Permanent `AltScreen` with virtual canvas and scrollbox |
| **Multi-Session Navigation** | Single session per binary invocation | Quick switch slots 1-9 (`<leader>1..9`) and timeline branching |
| **Subagents in UI** | Linear rows without tree controls | Active tool card and `SubagentFooter` (`(X of Y)`, tokens, cost) |
| **Diff Viewer** | Inline formatted text diff | Full viewer with collapsible file tree, split/unified, and `[` / `]` jumps |
| **Sensory Notifications** | Simple terminal bell (`\a`) | Native MP3 audio engine + OSC 9/777 notifications + Framebuffer animation |

---

## 8. Architectural Guidelines for Frontal in Rust (Ratatui + Crossterm)

Reverse engineering the OpenCode TUI establishes ideal patterns for reproducing this experience in Frontal using Rust:

1. **Layout and Viewport**:
   - Utilize `ratatui::layout::Layout` in flexible mode to reproduce responsive partitioning (fluid conversation + collapsible 42-column sidebar).
   - Implement history with bounded virtual buffer, anchoring scroll to bottom during token streaming (`sticky scroll`).
2. **Multiline Editor and Extmarks**:
   - Use the `tui-textarea` crate extended with inline style support (style spans to simulate extmarks for `@` mentions and pasted text tokens).
   - Adopt reverse placeholder expansion to avoid rendering freezes on massive pastes.
3. **Modal and Focus State Machine**:
   - Create an explicit `DialogStack` in Frontal's global state, with dimmed overlay (`░` characters or attenuated colors with alpha blending) and unconditional `Escape` capture.
4. **Floating Autocomplete**:
   - Render suggestion popup floating immediately above the input box via `ratatui::widgets::Clear` and calculated area `Rect { y: prompt_y - height, height, .. }`.
5. **Multi-Session Navigation**:
   - Implement tabs and quick shortcuts `Alt+1` through `Alt+9` in Frontal, enabling parallel monitoring of multiple `agy` agents.
