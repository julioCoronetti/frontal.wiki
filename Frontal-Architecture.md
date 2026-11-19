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
|   |  (Ropey + Extmark)|       |  (MessageBlock AST)|       |  (Commands, Model, ..)|   |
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

### 2.1 Core Domain (`src/core/`)
- **`stream-json` & ACP Protocols (`protocol/`):** Full typed modeling with `serde` for NDJSON events (`init`, `step_update`, `result`, `error`), structured `PromptPayload` (`text` + `media: Vec<MediaItem>`), and JSON-RPC 2.0 ACP wire types (`protocol/acp.rs`) with RFC 4648 Base64 encoding for native `ImageContentBlock` payloads.
- **Security Guardian (`security/`):** Deterministic containment matrix (`DangerAssessment`, `RiskCategory`) partitioned into `mod.rs`, `shell.rs`, and `sql.rs`. Intercepts destructive shell commands (`rm -rf`, `git reset --hard`, `git clean -fd`, `dd`) and SQL statements (`DROP DATABASE`, `TRUNCATE TABLE`), suspending the stream in `suspended_events` until explicit operator confirmation via `DangerConfirmationModal`.
- **User Configuration (`config.rs`):** Persistent configuration loading from `~/.frontal/config.toml` for model, mode, and effort.

### 2.2 Infrastructure & IPC (`src/infra/`)
- **Process Orchestration (`engine/` & `transport/`):**
  - Line decoding via `LinesCodec::new_with_max_length(16 * 1024 * 1024)`, preventing buffer saturation on large payloads.
  - Process group leadership via `process_group(0)` and parent death signaling via `PR_SET_PDEATHSIG(libc::SIGTERM)` on Tokio worker threads with anti-race `getppid()` validation.
  - Ordered teardown escalation (`SIGINT` -> `SIGTERM` -> `SIGKILL`).
  - Engine implementations: `AcpEngine` (`agy acp --stdio` bidirectional JSON-RPC 2.0 with non-blocking stdin writer and auto permission/multimodal image handling), `AgyEngine` (`stream-json`), `OpenCodeEngine`, and `FixtureReplayEngine` (deterministic test replays).
- **Session Multiplexing (`session.rs`):** Session registry and routing via `SessionManager` and `SessionId`.
- **System Clipboard Driver (`clipboard.rs`):** Native text and RGBA image clipboard integration via `arboard` with zero-dependency PNG encoding into `~/.frontal/cache/media/`, thread-isolated fallback, and OSC 52 escape sequences.
- **Persistence & History (`history/`):** Embedded SQLite in WAL mode with dedicated background worker (`worker.rs`), partitioned session store (`sessions.rs`), external Agy/OpenCode synchronization (`sync.rs`), RAII `Drop` and shutdown flush (`PromptHistory`), unified `sessions` index (`backend` and monotonic `TitleSource`), non-blocking external `conversation_summaries.db` and `opencode.db` (`session_v2` / `session_message`) caches with `custom_title` preservation, JSONL transcript parser (`TranscriptBlock`), and per-conversation message/telemetry storage (`messages.rs`, `telemetry.rs`) for cross-engine resume.

### 2.3 Two-Level Render Cache and Markdown (`src/ui/cache/` & `src/ui/markdown/`)
- **Level 1 (Semantic / Immutable):** Finalized messages generate `MessageBlock` nodes (User, Assistant, Thought, Tool, Error) with incremental `pulldown-cmark` parsing (`src/ui/markdown/` including shared word-wrapping in `wrap.rs` for tables and indentation-preserving code blocks) and syntax highlighted incrementally via `syntect` with checkpoints saved per line. Defensive `clamp_tool_output` bounds tool outputs to 100 head + 50 tail lines and 2,048 UTF-8 chars per line using $O(1)$ streaming memory.
- **Level 2 (Visual / Viewport-Dependent):** `CachedBlockLines` cache indexed by `(width, revision)`. During rendering, complexity is $O(1)$, recalculating line wraps only upon resizing or collapse toggling. User blocks (`user_format.rs`) highlight inline `[Image N]` markers in `ACCENT_HIGHLIGHT` without mid-token wrapping and render `[file] <source>` attachment footers as `ACCENT_RUBY` ` file ` badges with `TEXT_MUTED` labels (`clipboard` or filename).
- **Intelligent Sticky Scroll (`src/ui/viewport.rs`):** Viewport automatically anchored to the bottom during continuous token streaming, unanchoring upon operator manual scroll, and re-anchoring when returning to the bottom.

### 2.4 Prompt Editor and Extmarks (`src/ui/editor/`)
- **Rope-Based Buffer (`ropey`):** Fast editing without freezing on large documents, providing $O(1)$ complexity without unnecessary allocations.
- **Atomic Semantic & Media Tokens:** `@file` mention, `/command`, and `[Image #N]` (`ExtmarkKind::Media` from `Ctrl+V` or drag-and-drop image paths) pills navigated and deleted atomically without cursor mismatch.
- **Long Paste Pills:** Pastes with more than 5 lines are replaced in the visual interface with `[Pasted #id: ~N lines]`, keeping full content out of the visual buffer, re-expanded only upon sending JSON to the engine.

### 2.5 Multi-Session Single Source of Truth (`src/ui/tab.rs` & `src/ui/app/`)
- **$O(1)$ Switching Without Swaps:** Every session encapsulates its state in `TabState`. `App` references the active tab via $O(1)$ indexing and a `Deref`/`DerefMut` bridge without memory swaps (`std::mem::swap`).
- **Unified Stream Pipeline:** Stream events are processed uniformly across active and background tabs via `TabState::apply_stream_event`.
- **Fast Navigation & Lifecycle:** Tab switching via `Alt + 1..9`, creation via `Ctrl + T`, and closure via `Ctrl + W`.
- **Background Isolation:** Background tabs accumulate deltas without computing Level 2 visual layout, preserving the 60 FPS budget. Sensory notifications (OSC 9 / OSC 777 / Bell) fire upon turn completion in the background.

### 2.6 Modal Dialogs & Safety Guardian (`src/ui/modal/`)
- **Modal Stack (`ModalStack`):** Priority and exclusive key capture with protected focus and backdrop dimming overlay.
- **Generic Component `DialogSelect<T>` (`src/ui/modal/select/`):** Unified component partitioned into `mod.rs` and `render.rs` for selection dialogs with multi-term search, category grouping, persistent scroll offset, two-step confirmation for deletable items (`Delete` / `Ctrl+D`), and mouse interaction support.
- **Model and Effort Selector (`src/ui/modal/model_effort/`):** Partitioned into `mod.rs` (state, search, and effort navigation) and `render.rs` (visual slider and catalog display).
- **Commands Modal (`Ctrl + P`):** Instant access to all harness routines and actions implemented on top of `DialogSelect`.
- **Session Resume Selector (`/resume`):** Unified conversation resumption dialog querying SQLite WAL and external Agy/OpenCode stores with UUID deduplication, instant search (including engine badges `[Agy]` / `[OpenCode]`), mouse support, explicit `backend` index lookup before prefix fallback, automatic provisional-to-semantic tab title upgrades preserving `/rename`, pre-spawn model/effort/telemetry hydration (`hydrate_session_blocking`, `transcript::load_usage`, `opencode::load_usage`, `opencode::query_opencode_model`) with backend compatibility guards and isolated `user_config`, history hydration from Agy `transcript.jsonl`, OpenCode `opencode.db` (`session_message`), or the Frontal message store, and two-step confirmed session deletion (`Delete` / `Ctrl+D`) backed by persisted `deleted_sessions` tombstones and asynchronous `opencode session delete <id>` cleanup for `ses_*` sessions.
- **Model Quota Panel (`/quota` via `src/ui/modal/usage/`):** Real-time inspection of weekly and windowed model quota limits with isolated bounded subprocess extraction (`cli.rs`, `fetch.rs`), proportional fill bar, 60-second TTL cache, asynchronous OpenCode Go credential/window fetching (`opencode_api.rs`), and an OpenCode-specific `Global Usage & Tool Stats` subpage (`stats.rs`) querying `opencode stats --json --models --tools --cost` asynchronously with `g` / `Tab` / `Esc` navigation.

### 2.7 Visual Layout, Welcome State, and Context Sidebar (`src/ui/app/render/`)
- **Decomposed Render Pipeline:** Partitioned into `mod.rs` (layout split and coordinator), `chrome.rs` (OpenCode-style tab bar with `HitRegion` click targets, hover-only `×` close, `+` new tab, footer, directional popover), `input.rs` (width-aware visual input wrapping across Welcome and chat, `ACCENT_RUBY` media extmarks, and selection highlighting), `panes.rs` (chat viewport and context sidebar), and `welcome.rs` (centered Hero welcome state with backend badge, shortcut pills, and small-terminal fallback).
- **Centralized Hero Welcome State:** 4-row OpenCode-style half-block `Frontal` logo (`35×4`) with clean Atlas Crimson vertical gradient, contrast-lifted 6×6 truecolor half-block Atlas Gem replacing `"o"`, centered `PromptEditor` with `cwd` and `Ctrl+P: Commands` directly beneath it, bottom-right version footer, downward-anchored autocomplete popover, and graceful fallback on terminals `< 50` columns or `< 16` rows.
- **Double-`Esc` Turn Interruption (`TabState::esc_armed_at`):** Pressing `Esc` during an active turn (after closing popovers/clearing selections) arms a 1500 ms confirmation window (`esc again to interrupt` rendered in `TEXT_INTERRUPT_HINT` beside `Thinking...`, adapting gracefully on narrow terminals and expiring automatically on the 60 FPS ticker); a second `Esc` within the window aborts the active turn, consolidates partial output, appends a muted `Prompt interrupted` footer block (`BlockKind::Interrupted` in `TEXT_MUTED`), and clears queued prompts.
- **Responsive Context Sidebar & Narrow-Screen Footer Gauge:** Dynamic two-column layout activated on wide terminals ($\ge 100$ columns), displaying token count, semaphore indicator (`●` Green `< 50%`, Yellow `50%..75%`, Red `>= 75%`), usage percentage, and compaction threshold (`ModelSpec::semaphore`); when the sidebar is hidden (`width < 100` or toggled off via `Ctrl+B`), the footer renders a compact semaphore gauge (`● X% (used/threshold)`) beside `Ctrl+P: Commands`.
- **Floating Scroll Indicator:** Ephemeral `" ▼ Scroll to bottom "` button rendered with a clearing layer over the chat upon manual viewport unanchoring.
- **2-Column Autocomplete Popover:** Floating menu in two aligned columns (command + functional description) and a sliding scroll window for long lists (`> 8` items).
- **Faithful Clipboard Extraction:** Normalization and removal of decorative prefixes (`"   ▎ "`, `"   ! "`, `"     "`, `" ┃ "`, `"   "`, `"│ "`) by calculating visual offsets so terminal mouse selections copy raw text without border remnants.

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
| Active Tab Surface | `TAB_ACTIVE_BG` | `Rgb(38, 22, 30)` (`#26161E`) | Elevated dark crimson-charcoal background pill for active navigation tab. |
| Active Tab Marker | `TAB_ACTIVE_DOT` | `Rgb(177, 12, 41)` (`#B10C29`) | Crimson accent constant retained for active indicator compatibility. |
| Backdrop Dimming Background | `BACKDROP_BG` | `Color::Black` | Solid black background for modal dimming. |
| Backdrop Dimming Text | `BACKDROP_FG` | `Color::DarkGray` | Text attenuation under active modals. |
| Interrupt Confirmation Hint | `TEXT_INTERRUPT_HINT` | `ACCENT_HIGHLIGHT` (`#FF3B50`) | High-contrast warning hint (`esc again to interrupt`) beside `Thinking...` when double-`Esc` is armed. |

---

## 4. Test Coverage and Quality Gates

Frontal's automated test suite (version `0.20.0`) compiles into a single integration binary (`tests/suite.rs`) and is partitioned across 8 hermetic domains with 276 tests:

| Test Domain | Count | Validation Scope |
| :--- | :--- | :--- |
| `tests/domains/architecture.rs` | 4 tests | Architectural mechanical invariants (500-line ceiling, zero comments, adversarial matrix, and metadata synchronization). |
| `tests/domains/protocol_and_cli.rs` | 21 tests | `stream-json` protocol, NDJSON, 16MB buffer, CLI flags, and `--version` / `-V`. |
| `tests/domains/engine_and_session/` | 35 tests | `agy` subprocess, `agy acp --stdio` multimodal engine, POSIX `setpgid`/`killpg` isolation, replay, MPSC multiplexing, OpenCode per-turn engine, and multimodal payloads. |
| `tests/domains/cache_and_markdown/` | 30 tests | RenderCache L1/L2 $O(1)$, Markdown streaming, `syntect` highlighting, and tool cards with wrapped table cells. |
| `tests/domains/viewport_and_clipboard.rs` | 16 tests | Sticky scroll, clean selection, UTF-8 word-wrap, OSC 52, and sensory notifications. |
| `tests/domains/editor_and_history/` | 36 tests | `ropey` editor, atomic extmarks, paste pills, clipboard PNG media, autocomplete, and SQLite WAL. |
| `tests/domains/tabs_and_modals/` | 94 tests | Tab lifecycle, background streaming, modals, DialogSelect, backdrop dimming, context telemetry retention, OpenCode stats subpage, and two-step resume deletion. |
| `tests/domains/tui_integration/` | 40 tests | OpenCode layout, Atlas Crimson theme, Hero welcome state, visual input wrapping, double-`Esc` interruption, context sidebar, 2-column popover, and adversarial dimensions. |
| **Total** | **276 tests** | **100% passed, zero clippy warnings, zero comments in code.** |
