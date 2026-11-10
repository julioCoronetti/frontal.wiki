# Frontal Architecture and Engineering (Rust Harness)

Official technical specification and implemented architecture document for **Frontal**, the decoupled, high-performance Rust TUI for engines compatible with the `stream-json` protocol.

---

## 1. Overview and Topology

Frontal was built upon reverse-engineering insights from the Antigravity CLI (`agy`) and `OpenCode`, ensuring **zero latency**, **60 FPS stability**, and **strict process isolation**.

```
+---------------------------------------------------------------------------------------+
| TUI FRONT-END (Rust / Ratatui / Crossterm)                                            |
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
|   | SessionManager (Session Multiplexing & Subprocess Lifecycle)                  |   |
|   +-------------------------------------+-----------------------------------------+   |
+-----------------------------------------|---------------------------------------------+
                                          | POSIX Pipes (stdin / stdout / stderr)
                                          v
+---------------------------------------------------------------------------------------+
| UNDERLYING BACKEND ENGINE (Antigravity CLI `agy` or Compatible `stream-json` Engines) |
+---------------------------------------------------------------------------------------+
```

---

## 2. System Layers

### 2.1 Protocol and Transport (`protocol.rs` & `transport.rs`)
- **`stream-json` Protocol:** Full typed modeling with `serde` for NDJSON events (`init`, `step_update`, `result`, `error`).
- **Resilience:** Line decoding via `LinesCodec::new_with_max_length(16 * 1024 * 1024)`, preventing buffer saturation or unbounded allocations on large payloads.
- **POSIX Isolation:**
  - Process group leadership with `process_group(0)`.
  - Parent death signaling via `PR_SET_PDEATHSIG` on the Tokio main thread with an anti-race `getppid()` check.
  - Clean interrupt dispatch via `killpg(pgid, SIGINT)`.
  - Global panic hook (`std::panic::set_hook`) for terminal restoration and cascading termination of children.
- **Dual Implementations:** `SubprocessEngine` (real execution of the native binary) and `FixtureReplayEngine` (deterministic replay of recorded streams for the test suite).

### 2.2 Two-Level Render Cache and Markdown (`ui/cache/` & `ui/markdown/`)
- **Level 1 (Semantic / Immutable):** Finalized messages generate `MessageBlock` nodes (User, Assistant, Thought, Tool, Error) with incremental `pulldown-cmark` parsing (`ui/markdown/`) and syntax highlighted incrementally via `syntect` with checkpoints saved per line.
- **Level 2 (Visual / Viewport-Dependent):** `CachedBlockLines` cache indexed by `(width, revision)`. During rendering, complexity is $O(1)$, recalculating line wraps only upon resizing or collapse toggling.
- **Intelligent Sticky Scroll (`ui/viewport.rs`):** Viewport automatically anchored to the bottom during continuous token streaming, unanchoring upon operator manual scroll, and re-anchoring when returning to the bottom.

### 2.3 Prompt Editor and Extmarks (`ui/editor/`)
- **Rope-Based Buffer (`ropey`):** Fast editing without freezing on large documents, providing $O(1)$ complexity without unnecessary allocations.
- **Atomic Semantic Tokens:** `@file` mention and `/command` pills navigated and deleted atomically without cursor mismatch.
- **Long Paste Pills:** Pastes with more than 5 lines are replaced in the visual interface with `[Pasted #id: ~N lines]`, keeping full content out of the visual buffer, re-expanded only upon sending JSON to the engine.
- **Concurrent Persistence (`ui/history.rs`):** Embedded SQLite in WAL mode with deterministic flushing for command history.

### 2.4 Multi-Session and Tabs (`ui/tab.rs` & `ui/app/`)
- **Fast Navigation:** Direct switching between active tabs via `Alt + 1` to `Alt + 9`.
- **Lifecycle:** Creation of new sessions with `Ctrl + T` and closure with `Ctrl + W`.
- **Background Isolation:** Background tabs accumulate deltas and events without computing Level 2 visual layout, preserving the terminal 60 FPS budget. Sensory notifications (OSC 9 / OSC 777 / Bell) fire upon turn completion in the background.

### 2.5 Modal Dialogs & Security Guardian (`ui/modal/`, `security.rs` & `ui/diff.rs`)
- **Modal Stack (`ModalStack`):** Priority and exclusive key capture with protected focus.
- **Containment and Confirmation Guardian (`security.rs` & `ui/modal/danger.rs`):** Deterministic risk assessment matrix (`DangerAssessment`, `RiskCategory`) intercepting destructive invocations (`rm -rf`, `git reset --hard`, `git clean -fd`, `dd`, `DROP DATABASE`, etc.), suspending the event stream in `suspended_events` until explicit confirmation via `DangerConfirmationModal` (`Enter` approves, `Esc`/`Ctrl+C` blocks and aborts).
- **Backdrop Dimming Overlay:** Automatic visual dimming of the background (`BACKDROP_BG`, `BACKDROP_FG`, `Modifier::DIM`) with focus and attention directed to the active dialog.
- **Generic Component `DialogSelect<T>` (`ui/modal/select.rs`):** Unified component for selection dialogs (Card #19), featuring multi-term search (title, category, description, shortcut, badge), visual category grouping, persistent scroll offset, full ergonomic navigation (`Up`/`Down`, `Ctrl+N`/`Ctrl+P`, `Ctrl+J`/`Ctrl+K`, `PageUp`/`PageDown`, `Home`/`End`), and native mouse interaction support (click-to-select and scrolling with category header offset compensation via `last_area: Cell<Rect>`).
- **Model and Effort Selector (`ModelEffortModal`):** Single-screen interface with real-time incremental search, automatic catalog normalization (`normalize_catalog`) decoupling effort suffixes, and horizontal reasoning slider (`◀ ●──◎──● ▶`) controlled via `Left`/`Right`/`Tab`/`BackTab`.
- **Command Palette (`Ctrl + P`):** Instant access to all harness routines and actions implemented on top of `DialogSelect`.
- **Integrated Diff Viewer:** Code diff viewing and navigation with syntax highlighting for additions and removals.
- **Hot-Respawn Modal:** Rapid switching of models and parameters while preserving conversation UUID (`--conversation`).
- **Session Resume Selector (`/resume`):** Conversation resumption dialog based on `DialogSelect<ModalAction>` querying session history persisted in SQLite WAL with UUID deduplication, instant search, mouse click support, and transparent hot-respawn triggering.
- **Model Quota and Limit Panel (`/quota` via `ui/modal/usage/`):** Real-time inspection of weekly and windowed (5h) model quota limits (Gemini Flash/Pro, Claude/GPT, Gemini 4 Argon) with extraction in an isolated subprocess via `agy` CLI and POSIX process group, standardized proportional fill bar, local in-memory cache with 60-second TTL, and manual refresh support (`r`).

### 2.6 Symmetric OpenCode Aesthetics, Minimalist Visuals & Clipboard Integrity (`ui/theme.rs`, `ui/cache/` & `ui/viewport.rs`)
- **100% Continuous User Band:** Operator prompt block highlighted with full edge-to-edge background fill (`BG_USER_CONTAINER`).
- **Minimalist Thought and Tool Visuals (Card #25):** Collapsible reasoning blocks adopt the OpenCode `+ Thought` / `- Thought` pattern with continuous vertical gutter `│ ` in `ACCENT_RUBY`. Tools and commands replace bulky badges (`[DONE]`, `[RUNNING]`) with a minimalist circular marker `●` colored by status (green, yellow, red) and structured indentation.
- **Column 0 Alignment:** Removal of noisy `[auto]` identifiers from input title and turn footer (`▣`), aligning messages and spinner at terminal column zero.
- **Faithful Clipboard Extraction:** Normalization and removal of decorative prefixes (`"   ▎ "`, `"   ! "`, `"     "`, `" ┃ "`, `"   "`, `"│ "`) by calculating visual offsets so terminal mouse selections copy raw text without border remnants or lateral whitespace.

### 2.7 Welcome State, Context Sidebar, and 2-Column Popover (`ui/app/render.rs` & `ui/autocomplete.rs`)
- **Centralized Welcome State:** Frontal header display and quick shortcuts (`/help`, `/model`, `/diff`, `Ctrl+P`) before the first submission, smoothly transitioning into chat.
- **Responsive Context Sidebar:** Dynamic two-column layout activated on wide terminals ($\ge 100$ columns), displaying active session identifier, token count, context window usage percentage bar, and workspace path.
- **Floating Scroll Indicator:** Ephemeral `" ▼ Scroll to bottom "` button rendered with a clearing layer over the chat upon manual viewport unanchoring.
- **2-Column Autocomplete Popover:** Floating menu in two aligned columns (command + functional description) and a sliding scroll window for long lists (`> 8` items).

---

## 3. Color Matrix and Visual Style (Atlas Crimson)

| Visual Element | Constant | Color / Hex Value | Role in Interface |
| :--- | :--- | :--- | :--- |
| User Container | `BG_USER_CONTAINER` | `Rgb(24, 15, 28)` (`#180F1C`) | Obsidian background with burgundy tint for operator prompt container. |
| Primary Accent | `ACCENT_PRIMARY` | `Rgb(177, 12, 41)` (`#B10C29`) | Crimson red for `frontal` logo, active borders, and primary selection. |
| Highlight Accent | `ACCENT_HIGHLIGHT` | `Rgb(255, 59, 80)` (`#FF3B50`) | Electric blood red for active streaming spinner and cursors. |
| Ruby Accent | `ACCENT_RUBY` | `Rgb(134, 16, 44)` (`#86102C`) | Medium ruby for environment badges, pills, and dialog selections. |
| Subtle Borders | `BORDER_SUBTLE` | `Rgb(96, 18, 40)` (`#601228`) | Modal boxes, inputs, and dividers in deep wine. |
| Primary Text | `TEXT_PRIMARY` | `Rgb(255, 255, 255)` (`#FFFFFF`) | High-legibility messages and titles. |
| Muted Text | `TEXT_MUTED` | `Rgb(140, 125, 136)` (`#8C7D88`) | Metadata, shortcuts, collapsed thoughts, and timestamps. |
| Active Tab Marker | `TAB_ACTIVE_DOT` | `Rgb(177, 12, 41)` (`#B10C29`) | Crimson circular indicator synchronized with `ACCENT_PRIMARY` (`●`). |
| Backdrop Dimming Background | `BACKDROP_BG` | `Color::Black` | Solid black background for modal dimming. |
| Backdrop Dimming Text | `BACKDROP_FG` | `Color::DarkGray` | Text attenuation under active modals. |

---

## 4. Test Coverage and Quality Gates

Frontal's automated test suite (version `0.9.0`) compiles into a single integration binary (`tests/suite.rs`) and is partitioned across 8 hermetic domains with 150 passed tests:

| Test Domain | Count | Validation Scope |
| :--- | :--- | :--- |
| `tests/domains/architecture.rs` | 4 tests | Architectural mechanical invariants (500-line ceiling, zero comments, adversarial matrix, and metadata synchronization). |
| `tests/domains/protocol_and_cli.rs` | 13 tests | `stream-json` protocol, NDJSON, 16MB buffer, CLI flags, and `--version` / `-V`. |
| `tests/domains/engine_and_session.rs` | 10 tests | `agy` subprocess, POSIX `setpgid`/`killpg` isolation, replay, and MPSC multiplexing. |
| `tests/domains/cache_and_markdown.rs` | 16 tests | RenderCache L1/L2 $O(1)$, Markdown streaming, `syntect` highlighting, and tool cards. |
| `tests/domains/viewport_and_clipboard.rs` | 16 tests | Sticky scroll, clean selection, UTF-8 word-wrap, OSC 52, and sensory notifications. |
| `tests/domains/editor_and_history.rs` | 16 tests | `ropey` editor, atomic extmarks, paste pills, autocomplete, and SQLite WAL. |
| `tests/domains/tabs_and_modals/` | 55 tests | Tab lifecycle, background streaming, modals, diff viewer, DialogSelect, and backdrop dimming. |
| `tests/domains/tui_integration/` | 20 tests | OpenCode layout, Atlas Crimson theme, welcome state, context sidebar, 2-column popover, and adversarial dimensions. |
| **Total** | **150 tests** | **100% passed, zero clippy warnings, zero comments in code.** |
