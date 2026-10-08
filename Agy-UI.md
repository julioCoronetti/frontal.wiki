# Technical Dossier: Reverse Engineering the Antigravity CLI (`agy`) UI Subsystem

**Binary Target**: `/home/julio_regino/.local/bin/agy` (ELF 64-bit LSB PIE, Go 1.28-20260921-RC02 CL 985595000)  
**Target Root Packages**: `google3/third_party/jetski/cli/*`

---

## 1. Complete Architecture of Bubble Tea UI Models

The TUI architecture of `agy` is built on a hierarchically composed Elm/Bubble Tea architecture (`tea.Model`), where the top-level orchestrator is `RootModel`. Almost all modal models embed `baseModel`, which unifies layout, store access, keybinding dispatch, and lifecycle state.

### 1.1 Model Inventory & Method Table

| Model Struct | Package Path | Lifecycle Methods | Total Methods | Architectural Role |
| :--- | :--- | :--- | :--- | :--- |
| `RootModel` | `model/model` | `Init`, `Update`, `View` | 22 | Top-level application coordinator; switches active modals, handles exit state, global viewport strategy, and status bar rendering. |
| `ConversationModel` | `model/model` | `Init`, `Update`, `View` | 58 | Primary viewport for chat/agent turns; renders messages, execution steps, tool cards, thinking bubbles, and status indicators. |
| `PromptModel` | `model/model` | `Init`, `Update`, `View` | 51 | Input bar container; wraps `EditArea`, hosts suggestions dropdowns (`@` and `/`), ghost completion, and history navigation. |
| `EditArea` | `editing/editing` | `Update`, `View` | 77 | Low-level text input editor with grapheme-aware cursor, word operations, kill ring, undo/redo tree, and embedded Vim modal engine. |
| `SelectorModel` | `model/model` | `Init`, `Update`, `View` | 26 | Modal popup for selecting options, models, and reasoning effort levels with gauge visualizer. |
| `DiffModel` | `model/model` | `Init`, `Update`, `View` | 57 | VCS diff viewer (git, hg, jj, repo); dual-column or file tree view with turn-based comparison and approval shortcuts. |
| `AskQuestionModel` | `model/model` | `Init`, `Update`, `View` | 17 | Interactive question-answering modal supporting single-select, multi-select, and write-in text responses. |
| `ToolConfirmationModel` | `model/model` | `Init`, `Update`, `View` | 40 | Security modal for confirming tool calls, viewing inline diffs for proposed file edits, and amending commands. |
| `ArtifactDetailModel` | `model/model` | `Init`, `Update`, `View` | 56 | Fullscreen viewer for generated artifacts (markdown, code, SVG/Mermaid/LaTeX, images) with horizontal scroll and outline navigation. |
| `ArtifactViewModel` | `model/model` | `Init`, `Update`, `View` | 33 | Artifact review dashboard; list of session artifacts with accept/reject checkboxes and diff previews. |
| `ConversationPickerModel`| `model/model` | `Init`, `Update`, `View` | 62 | Workspace session browser; groups conversations by project, provides live text filtering, and allows session restoration. |
| `SettingsModel` | `model/model` | `Init`, `Update`, `View` | 23 | In-TUI settings configuration editor; toggle and value cycling for themes, models, permissions, and vim modes. |
| `SettingsErrorModel` | `model/model` | `Init`, `Update`, `View` | 14 | Error modal surfacing schema validation or file system access issues when reading `settings.json`. |
| `SkillsModel` | `model/model` | `Init`, `Update`, `View` | 25 | Skill manager and browser; displays project and global skills with detail inspector. |
| `PluginsModel` | `model/model` | `Init`, `Update`, `View` | 37 | Plugin marketplace and installed plugin manager; multi-step configuration forms and toggle control. |
| `TasksModel` | `model/model` | `Init`, `Update`, `View` | 18 | Background task manager list; displays active bash/subagent background tasks. |
| `TaskDetailModel` | `model/model` | `Init`, `Update`, `View` | 15 | Real-time terminal output inspector for background tasks. |
| `AgentsModel` | `model/model` | `Init`, `Update`, `View` | 20 | Subagent profile selector and orchestrator. |
| `SubagentDetailModel` | `model/model` | `Init`, `Update`, `View` | 18 | Dedicated monitor for child subagents, approval gates, and communication transcript inspection. |
| `MCPModel` | `model/model` | `Init`, `Update`, `View` | 22 | Model Context Protocol (MCP) server dashboard; monitors status, toggles servers, and restarts connections. |
| `McpAuthModel` | `model/model` | `Init`, `Update`, `View` | 10 | Authentication flow modal for OAuth2-enabled MCP servers. |
| `HooksModel` | `model/model` | `Init`, `Update`, `View` | 36 | Configuration editor for event hooks (`session_start`, `pre_tool_call`, `post_tool_call`). |
| `PermissionsModel` | `model/model` | `Init`, `Update`, `View` | 27 | Permission rule management panel with tabbed views (Command, File, Network, Tool permissions). |
| `UsageModel` | `model/model` | `Init`, `Update`, `View` | 17 | Token usage, quota consumption, and AI credits breakdown viewer. |
| `CreditsModel` | `model/model` | `Init`, `Update`, `View` | 16 | Account balance and billing modal with external redirect links. |
| `EffortSelectorModel` | `model/model` | `Init`, `Update`, `View` | 17 | Gauge selector for AI model thinking/effort level with rainbow animation. |
| `ContextModel` | `model/model` | `Init`, `Update`, `View` | 19 | Context inspector; summarizes token budgets, pinned files, and context items. |
| `CodeSearchModel` | `model/model` | `Init`, `Update`, `View` | 20 | Modal workspace code search engine with live streaming results. |
| `LiveCodeSearchModel` | `model/model` | `Update`, `View` | 18 | Inline incremental search component embedded within `PromptModel` for `@` file queries. |
| `InFileSearchModel` | `model/model` | `Update`, `View` | 7 | In-buffer incremental text search widget for searching conversation history. |
| `ActiveItemsModel` | `model/model` | `Update`, `View` | 17 | Horizontal pill chip renderer for active `@` context attachments above the input line. |
| `AtSuggestionModel` | `model/model` | `Init`, `Update`, `View` | 13 | Floating autocomplete dropdown for `@` mentions (files, subagents, MCP resources). |
| `ArgSuggestionModel` | `model/model` | `Init`, `Update`, `View` | 14 | Autocomplete dropdown for slash command arguments and flags. |
| `SuggestionModel` | `model/model` | `Init`, `Update`, `View` | 16 | Autocomplete dropdown for slash commands (`/`). |
| `CommentInputModel` | `model/model` | `Update`, `View` | 5 | Inline comment text area embedded inside diff viewers and artifact reviews. |
| `AudioModel` | `model/model` | `Init`, `Update` | 18 | Background audio recording and streaming manager for speech-to-text dictation. |
| `AuthModel` | `model/model` | `Init`, `Update`, `View` | 18 | Login and credential selection modal (OAuth, API Key, GCP WIF). |
| `GcpSetupModel` | `model/model` | `Update`, `View` | 20 | Google Cloud Project setup and license self-assignment modal. |
| `BugReportModel` | `model/model` | `Init`, `Update`, `View` | 10 | Interactive form for capturing bug descriptions and exporting bundles. |
| `FeedbackModel` | `model/model` | `Init`, `Update`, `View` | 11 | Direct feedback submission modal. |
| `ProactiveFeedbackModel`| `model/model` | `Init`, `Update`, `View` | 10 | Autonomous feedback prompt triggered on specific interaction milestones. |
| `HelpModel` | `model/model` | `Init`, `Update`, `View` | 20 | Tabbed manual viewer (General, Shortcuts, Commands, Vim modes). |
| `ChangelogModel` | `model/model` | `Init`, `Update`, `View` | 13 | Version release notes viewer. |
| `RewindModel` | `model/model` | `Init`, `Update`, `View` | 16 | Conversation turn checkpoint browser and rollback selector. |
| `WorkspaceTrustModel` | `model/model` | `Init`, `Update`, `View` | 10 | First-run security prompt for granting filesystem trust to workspace directories. |
| `OnboardingModel` | `onboarding` | `Init`, `Update`, `View` | 10 | First-time user setup wizard (theme choice, security notice, telemetry opt-in). |
| `DefaultModel` | `model/model` | `Init`, `Update`, `View` | 11 | Fallback model container. |
| `InputModel` | `model/model` | `Init`, `Update`, `View` | 18 | Composite wrapper integrating `PromptModel`, `AudioModel`, and dictation states. |

### 1.2 Core Supporting Components (Embedded / Non-Modal)

- `baseModel` (`model/model`): Embedded struct on all modals providing `Store`, `Layout`, `SetLayout`, `Keybindings`, `ActionFromMsg`, `UIPhase`, `HasArtifacts`, and `resolveKeyHint`.
- `DetailView` (`layout/layout`): Scrollable chrome frame providing `Enter`, `Exit`, `MaxScroll`, `ClampScroll`, `ScrollUp`, `ScrollDown`, `ScrollIndicator`, and `VisibleRange`.
- `StatusLineModel` (`model/model`): Renders bottom status bar, model badges, reasoning effort level, tokens, and active shortcuts.
- `btwModel` (`model/model`): Renders informational contextual hint cards above the input area.
- `mouseState` (`model/model`): Manages mouse wheel scrolling, cursor positioning, and scrollbar drag.
- `selectionState` (`model/model`): Handles terminal click-and-drag text selection and auto-scrolling when dragging past viewport boundaries.
- `scrollDebouncer` (`model/model`): Rate-limits rapid scroll rendering to avoid terminal flickering.

---

## 2. Keybinding Architecture & Action Mapping

Key dispatching is centralized in `google3/third_party/jetski/cli/keybindings/keybindings.Manager`.

### 2.1 Scope Architecture

The manager evaluates actions within three discrete hierarchical scopes:
1. `ScopeDefault` (`0` / Global): Active across all models unless intercepted by local inputs.
2. `ScopeVimInsert` (`1` / Insert/Modal): Active when typing in the prompt area or within modal forms.
3. `ScopeVimNormal` (`2` / Normal): Active when Vim mode is enabled and `EditArea` is in Normal/Command mode.

### 2.2 Canonical Key Normalization

Keys received via Bubble Tea (`tea.KeyMsg`) are canonicalized before lookup via `NormalizeKeyPressMsg`:
- `ctrl+[` is mapped to `esc`.
- `return` and `ctrl+m` are normalized to `enter`.
- `backtab` is normalized to `shift+tab`.
- `ctrl+h` is mapped to `backspace`.
- `ctrl+j` is recognized as `ctrl+enter` or newline depending on modal context.
- Single printable runes are mapped directly without modifier prefix.

### 2.3 Comprehensive Key-to-Action Mapping

#### Global / Default Scope (`ScopeDefault`)

| Key Combination | Canonical Action | Description |
| :--- | :--- | :--- |
| `ctrl+c` | `KeyInterrupt` | Cancels active streaming, stops agent loop, or clears current prompt. |
| `esc` | `KeyEscape` | Dismisses active modal, closes dropdowns, or returns to conversation view. |
| `ctrl+d` | `KeyExit` | Exits the CLI when the prompt is empty. |
| `up`, `k` (modal) | `KeyUp` | Moves selection or scrolls view up by 1 line. |
| `down`, `j` (modal) | `KeyDown` | Moves selection or scrolls view down by 1 line. |
| `left`, `h` (modal) | `KeyLeft` | Moves cursor left or cycles tabs/columns left. |
| `right`, `l` (modal) | `KeyRight` | Moves cursor right or cycles tabs/columns right. |
| `pgup`, `ctrl+u`, `ctrl+b`| `KeyPageUp` | Scrolls viewport up by full page. |
| `pgdn`, `ctrl+d`, `ctrl+f`| `KeyPageDown` | Scrolls viewport down by full page. |
| `shift+up` | `KeyHalfPageUp` | Scrolls message list or modal detail up by half page. |
| `shift+down` | `KeyHalfPageDown` | Scrolls message list or modal detail down by half page. |
| `home`, `g` (modal) | `KeyGoToTop` | Jumps to the top of the conversation or list. |
| `end`, `G` (modal) | `KeyGoToBottom` | Jumps to the latest message or bottom of the list. |
| `tab` | `KeyNextMatch` / `KeyTab`| Focus next pane or autocomplete suggestion. |
| `shift+tab` / `backtab` | `KeyPrevMatch` | Focus previous pane or reverse autocomplete suggestion. |
| `space` | `KeyToggleCheckbox` | Toggles item checkbox in lists, review panels, or multi-select modals. |
| `ctrl+o` | `KeyToggleCollapse` | Collapses or expands active tool execution group or step block. |
| `ctrl+r` | `KeyReviewArtifact` | Opens the artifact review modal. |
| `ctrl+g` | `KeyViewDiff` | Opens the VCS diff inspection modal. |
| `ctrl+t` | `KeyToggleTrajectory` | Toggles trajectory execution display mode. |
| `ctrl+s` | `KeySubmitAlternate` | Submits prompt using alternate configured model or bypass mode. |
| `ctrl+v` | `KeyToggleDictation` | Starts/stops microphone audio streaming dictation. |
| `ctrl+e` | `KeyOpenEditor` | Opens system `$EDITOR` to compose multiline prompt externally. |
| `ctrl+/` | `KeyToggleSearch` | Opens in-file / in-conversation text search bar. |
| `ctrl+k` | `KeyKillSubagent` | Terminates active child subagent. |

#### Vim Insert Scope (`ScopeVimInsert` / Prompt Editing)

| Key Combination | Canonical Action | Description |
| :--- | :--- | :--- |
| `enter` | `KeySubmit` | Submits prompt to agent (if single-line or submitted via enter). |
| `ctrl+enter`, `ctrl+j` | `KeySubmit` | Explicit force-submission of prompt. |
| `shift+enter`, `alt+enter`| `KeyInsertNewline` | Inserts line break without submitting prompt. |
| `backspace` | `KeyDelete` | Deletes grapheme before cursor. |
| `delete` | `KeyDeleteForward` | Deletes grapheme under cursor. |
| `ctrl+w` | `KeyWordBackwardDelete`| Deletes previous word (whitespace/punctuation delimited). |
| `alt+d` | `KeyWordForwardDelete` | Deletes next word. |
| `ctrl+u` | `KeyLineBackwardDelete`| Kills text from cursor to start of line into KillRing. |
| `ctrl+k` | `KeyLineForwardDelete` | Kills text from cursor to end of line into KillRing. |
| `ctrl+y` | `KeyYank` | Yanks (pastes) topmost text from KillRing into buffer. |
| `ctrl+a` / `home` | `KeyLineStart` | Moves cursor to start of current wrapped line. |
| `ctrl+e` / `end` | `KeyLineEnd` | Moves cursor to end of current wrapped line. |
| `alt+f` / `alt+right` | `KeyWordForward` | Moves cursor forward one word. |
| `alt+b` / `alt+left` | `KeyWordBackward` | Moves cursor backward one word. |
| `esc` | `KeyNormalMode` | Transitions from Vim Insert mode to Vim Normal mode. |

#### Vim Normal Scope (`ScopeVimNormal` / Modal Navigation)

| Key / Sequence | Operation | Description |
| :--- | :--- | :--- |
| `h` / `j` / `k` / `l` | Motion | Left, Down, Up, Right cursor navigation. |
| `w` / `b` / `e` | Word Motion | Next word start, previous word start, word end. |
| `W` / `B` / `E` | Big Word Motion | Non-whitespace delimited word navigation. |
| `0` / `^` / `$` | Line Motion | First column, first non-blank rune, last column. |
| `i` / `I` | Mode Switch | Enter Insert mode at cursor / at first non-blank rune. |
| `a` / `A` | Mode Switch | Enter Insert mode after cursor / at line end. |
| `o` / `O` | Mode Switch | Insert empty line below / above and switch to Insert mode. |
| `x` | Deletion | Deletes character under cursor. |
| `d` + `{motion}` | Operator | Deletes range defined by motion into KillRing. |
| `c` + `{motion}` | Operator | Changes range defined by motion and switches to Insert mode. |
| `y` + `{motion}` | Operator | Yanks range defined by motion into KillRing. |
| `d d` / `c c` / `y y` | Linewise Operator| Deletes, changes, or yanks entire line. |
| `p` / `P` | Put / Paste | Pastes KillRing contents after / before cursor. |
| `u` / `ctrl+r` | History | Undo / Redo edit history buffer. |
| `v` / `V` | Visual Mode | Enter character-wise or line-wise Visual selection mode. |
| `i` + `w` / `a` + `w` | Text Object | Inside word / around word motion targets. |
| `i` + `"` / `i` + `'` / `i` + `` ` `` | Text Object | Inside quote delimiter text targets. |
| `i` + `(` / `i` + `[` / `i` + `{` | Text Object | Inside bracket pair text targets. |

---

## 3. EditArea & Prompt Input Model

The input engine is partitioned between `editing.EditArea` (low-level text buffer, cursor mathematics, kill ring, and undo history) and `model.PromptModel` (orchestration, autocomplete overlays, and submission).

### 3.1 Text Representation & Wrapping Pipeline
- **Buffer Storage**: Stored as a raw Go string with UTF-8 runes. Multi-byte Unicode characters and ANSI styling are stripped for layout measurement using `StripANSI`.
- **Grapheme & Cell Width Calculation**:
  - Grapheme boundaries are resolved via `grapheme.go` using Unicode Standard Annex #29.
  - Cell width is computed per grapheme via `cell_width.go` using `runewidth.RuneWidth` to prevent wide CJK characters and emoji offsets from desynchronizing the visual cursor.
- **Word Wrapping (`WordWrap` / `legacyWordWrap`)**:
  - Wraps input across line boundaries based on the current available prompt width (`promptLineWidth = terminalWidth - paddingLeft - promptGutterWidth`).
  - Tracks line breaking points in `wrappedLines` slice, storing `(startOffset, endOffset, visualRow)`.

### 3.2 Visual vs Flat Cursor Mathematics
- **Flat Offset**: A 0-indexed byte/rune offset within the full input string.
- **Visual Cursor (`VisualPosition`)**:
  - Maps `FlatCursorPos` into a 2D coordinate `(VisualRow, VisualCol)`.
  - When navigating up/down in multiline mode (`k`/`j` or Arrow Up/Down), `EditArea` preserves target visual column (`desiredCol`) across lines of varying lengths.
- **Hardware Cursor Synchronization**:
  - Outputs ANSI terminal cursor placement sequences via `HardwareCursorStyle`:
    - Block cursor (`\x1b[2 q`) in Normal mode.
    - Beam/bar cursor (`\x1b[5 q`) in Insert mode.
    - Underline cursor (`\x1b[4 q`) in Replace mode.

### 3.3 History Buffer Navigation
- Managed via `PromptModel.history`:
  - Stores committed prompt submissions persistently per workspace.
  - Arrow Up / Arrow Down navigates history entries when cursor is at the top/bottom line of the prompt.
  - Temporary edits in the current draft are preserved in an uncommitted scratch buffer when scrolling up into history, restored upon returning to index `-1`.

### 3.4 Autocomplete Trigger Logic (`@` and `/`)

#### Slash Commands (`/`)
- **Trigger**: Checked on every keystroke in `updateSuggestions`. Triggered when prompt begins with `/` (at index 0, or after leading whitespace).
- **Matching**: Matches against `commands.Registry` containing static commands (`/help`, `/diff`, `/compact`, `/clear`, `/rewind`) and dynamic commands (`/skill:<name>`, `/mcp:<name>`).
- **Ghost Completion**: If the input prefix matches a single command, `argGhostCompletion` renders remaining characters in muted gray (`ChromaStyle` dimmed), accepted via `Tab` or `Right Arrow`.

#### Context Mentions (`@`)
- **Trigger Detection (`parseAtQuery` / `lastAtMentionStart`)**:
  - Scans backward from cursor index to locate the preceding `@`.
  - Validates boundary: `@` must be preceded by whitespace or start of line (disqualifies email addresses like `user@domain.com`).
  - Extracts query substring between `@` and cursor position.
- **Query Resolution**:
  - Path vs Symbol check (`looksLikePath`): Determines if query references filesystem paths, files, or subagents.
  - Queries `LiveCodeSearchModel` or workspace file cache asynchronously via `runAtSearch`.
  - Mentions of subagents (`resolveSubagentMention`) match active subagent IDs and labels.
- **Injection & Atomic Ranges**:
  - When an item is selected from `AtSuggestionModel`, `replaceQueryAndSetCursor` inserts `@path/to/file` into the buffer.
  - Registered as an **atomic range** in `EditArea.SetAtomicRanges`: backspacing into an atomic token removes the entire token atomically rather than breaking the path reference.

---

## 4. Viewport & Scrolling Subsystem

Viewport virtualization is split across two core strategies governed by the `viewport.ViewportStrategy` interface:

```go
type ViewportStrategy interface {
    ShouldHandleWheel() bool
    ShouldHandlePageScroll() bool
    ScrollbarWidth() int
    IsAltScreen() bool
    OnResize(width, height int)
    OnContentUpdate(lineCount int)
    FirstViewportIdx() int
    FirstViewportLineOffset() int
    Reset()
    IsPendingClear() bool
}
```

### 4.1 `AltScreenStrategy` vs `InlineStrategy`

#### `AltScreenStrategy` (Full-Screen Alternate Buffer)
- Enabled when `settings.alternate_screen = true` or required by fullscreen modals (`DiffModel`, `ArtifactDetailModel`, `ConversationPickerModel`).
- Emits ANSI escape sequence `\x1b[?1049h` on initialization and `\x1b[?1049l` on exit.
- Controls the full terminal grid `(Cols x Rows)`. Lines outside the visible window are clipped.
- Maintains strict layout budgeting:
  $$\text{MessageListAvailableLines} = \text{Height} - \text{FrameOverhead} - \text{StatusLineHeight} - \text{PromptHeight}$$

#### `InlineStrategy` (Inline Scrollback Stream)
- Default operating mode for continuous shell integration.
- Renders directly to standard terminal scrollback without taking over the full terminal window.
- **Scrollback Flushing (`FlushToScrollback` / `CommitScrollback`)**:
  - Computes a split point (`computeSplitPoint`) between completed turn messages and currently streaming tokens.
  - When the height of rendered turns exceeds the viewport ceiling, completed lines are pushed to the native terminal scrollback using cursor up/down positioning and ANSI line erasures (`\x1b[2K`).
  - Emits `ForceClearScrollbackCmd` when requested to reset scroll boundaries.

### 4.2 Smooth Scrolling & Debouncing
- **Scroll Debouncer (`scrollDebouncer`)**:
  - Buffers high-frequency mouse wheel or keypress events (within 16ms intervals) using `Debounce(cmd)`.
  - Retains cached views (`CachedView` / `CacheView`) to prevent re-rendering ANSI escapes for static lines during rapid scrolling.
- **Line Height Ratchet (`liveHeightRatchet`)**:
  - Prevents erratic viewport jumping while streaming LLM tokens. If content expands downwards, visible top lines remain anchored.

### 4.3 Mouse Wheel & Selection Engine (`mouseState`)
- **Wheel Handling (`mouseState.HandleWheel`)**:
  - Translates `tea.MouseMsg` with `MouseWheelUp` / `MouseWheelDown` into vertical delta shifts.
  - Default scroll velocity is strictly **2 lines per notch** (`mov $0x2, %eax`).
- **Scrollbar Rendering (`RenderScrollbar`)**:
  - Allocates 1 column at the right terminal edge (`ScrollbarWidth = 1`).
  - Calculates thumb size and thumb offset using prefix sums of item line heights (`updatePrefixSums`):
    $$\text{ThumbHeight} = \max\left(1, \left\lfloor \frac{\text{VisibleLines}^2}{\text{TotalLines}} \right\rfloor\right)$$
- **Terminal Selection (`selectionState`)**:
  - When click-dragging over message text, mouse coordinates are converted to line/column character offsets via `absLineToPosition`.
  - Supports auto-scroll: if the mouse is dragged above or below the active viewport during selection, `maybeStartAutoScroll` triggers continuous scrolling ticks at 50ms intervals.

---

## 5. Theming & Styling System

The styling infrastructure uses **Lip Gloss v2** (`charm_land/lipgloss/v/v2`) and **Ultraviolet** (`uv`), backed by Chroma syntax highlighting.

### 5.1 Color Scheme Matrix

The CLI validates and resolves themes through `types.ColorScheme.Valid` and `theme.Resolve`:

| Color Scheme Name | Mode / Background | Primary Accent | Secondary Accent | Background Hex | Text Foreground |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `terminal` | Inherited / Auto | ANSI Blue (4) | ANSI Cyan (6) | Terminal Default | Terminal Default |
| `dark` | Dark | `#3B82F6` | `#10B981` | `#1E1E1E` / `#000000` | `#F3F4F6` |
| `light` | Light | `#2563EB` | `#059669` | `#FFFFFF` | `#111827` |
| `solarized dark` | Dark | `#268BD2` | `#2AA198` | `#002B36` | `#839496` |
| `solarized light`| Light | `#268BD2` | `#2AA198` | `#FDF6E3` | `#657B83` |
| `colorblind-friendly dark` | Dark | `#56B4E9` | `#E69F00` | `#1A1A1A` | `#F0F0F0` |
| `colorblind-friendly light`| Light | `#0072B2` | `#D55E00` | `#FFFFFF` | `#000000` |
| `tokyo night` | Dark | `#7AA2F7` | `#7DCFFF` | `#1A1B26` | `#C0CAF5` |

### 5.2 Light / Dark Mode Detection
- **Auto Detection Mechanism (`theme.Resolve` / `EffectiveBackground`)**:
  1. Checks terminal environment variables: `COLORFGBG` (e.g. `15;0` indicates dark background).
  2. Issues terminal query OSC 11 (`\x1b]11;?\x1b\\`) to read the exact RGB background from compliant terminal emulators (xterm, iTerm2, Kitty, Alacritty).
  3. Checks `AppleInterfaceStyle` on macOS or desktop portal themes on Linux (GNOME/KDE `color-scheme`).
  4. Falls back to `BackgroundDark` if detection is inconclusive.

### 5.3 ANSI & OSC 8 Hyperlink Management
- **OSC 8 Hyperlinks (`render/hyperlink.go`)**:
  - Wraps file paths and URLs with ANSI OSC 8 escape sequences:
    `\x1b]8;id={id};{url}\x1b\\{label}\x1b]8;;\x1b\\`
  - Normalized via `NormalizeHyperlinks` to strip escape artifacts in terminals lacking OSC 8 support (`TERM_PROGRAM` validation).
- **Chroma Highlighting**:
  - Dynamically binds code fences to language lexers via `getLexer` and renders through `HighlightCode`.

---

## 6. Modal Rendering, Layering & Lifecycle State

Modals in `agy` are not rendered as free-floating window managers; they operate via **deterministic UIPhase state routing** inside `RootModel`.

### 6.1 The 10-Flag `UIPhase` Bitmask

The CLI lifecycle state is governed by a 16-bit bitmask defined in `store/uiphase.go` and verified in `store.UIPhase.String`:

```go
const (
    UIPhaseIdle               UIPhase = 0
    UIPhaseMouseSelection     UIPhase = 1 << 0  // 0x0001
    UIPhaseEscToInterrupt     UIPhase = 1 << 1  // 0x0002
    UIPhaseEscToCancel        UIPhase = 1 << 2  // 0x0004
    UIPhasePendingInputs      UIPhase = 1 << 3  // 0x0008
    UIPhaseReviewAvailable    UIPhase = 1 << 4  // 0x0010
    UIPhaseExitPressed        UIPhase = 1 << 5  // 0x0020
    UIPhaseBackgroundCommand  UIPhase = 1 << 6  // 0x0040
    UIPhaseShellMode          UIPhase = 1 << 7  // 0x0080
    UIPhaseSearchMode         UIPhase = 1 << 8  // 0x0100
    UIPhaseShortcutHint       UIPhase = 1 << 9  // 0x0200
)
```

### 6.2 Modal Layering & Layout Overlays

When a modal opens, `RootModel.handleActiveModelTransition` assigns the modal instance to `RootModel.activeModel`:

1. **Security / Confirmation Modals (`ToolConfirmationModel`)**:
   - Overlays directly above `ConversationModel`.
   - **Inline Preview Mode**: Renders within the conversation flow with a compact summary of the tool command/edit.
   - **Expanded Diff Mode (`IsExpandedView`)**: Transitions immediately to alternate screen (`AltScreenStrategy`), displaying split before/after diffs with comment input support (`initEditDiff`).
2. **Interactive Choice Dialogs (`AskQuestionModel`)**:
   - Rendered with an outer Lip Gloss bordered box centered horizontally.
   - Calculates layout budget: available rows are allocated to question title, selectable option list, and an embedded `CommentInputModel` if a write-in response is active.
   - Blocks conversation progression until `advanceOrSubmit` emits a response message.
3. **Selection Modals (`SelectorModel`, `ConversationPickerModel`)**:
   - Takes full available column width with a search bar header (`renderSearchBar`), item list with scroll indicator, and bottom keyboard hint bar (`renderEffortBar` / `renderTabBar`).
   - For `SelectorModel`, effort level changes trigger `StartMaxEffortAnim` with smooth color interpolations.
4. **VCS Diff View (`DiffModel`)**:
   - Swaps the active viewport into full-screen alternate buffer.
   - Divides layout into dual columns:
     - Left column (`viewFileList`): Modified file paths with addition/deletion counters (`+N/-M`).
     - Right column (`viewFileDetail`): Unified diff view with syntax highlighting and comment annotations.
   - Esc exits the modal and returns immediately to `ConversationModel` without state loss.

### 6.3 Focus & Key Routing Delegation

When `RootModel.Update` receives a `tea.KeyMsg`:
```go
if r.activeModel != nil {
    // 1. Modal takes priority over key event
    newModel, cmd := r.activeModel.Update(msg)
    r.activeModel = newModel
    return r, cmd
}
// 2. Fall back to conversation & prompt routing
```
All key events are routed exclusively to `activeModel` until the modal emits a dismissal command (`attemptDismiss`, `ExitCmd`, or `Esc`), at which point `r.activeModel` is cleared to `nil` and focus reverts smoothly to `PromptModel` or `ConversationModel`.

---
*Dossiê técnico gerado com base em engenharia reversa estrita dos símbolos e rotinas ELF de `/home/julio_regino/.local/bin/agy`.*
