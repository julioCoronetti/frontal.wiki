# Frontal Architectural Planning, Stack, and Roadmap

Official technical specification document for the architecture, Rust crate ecosystem, capability domains, and continuous card-driven workflow of **Frontal**, consolidated after exhaustive reverse engineering of the **Antigravity CLI (`agy`)** and **OpenCode**.

---

## 1. Overview and Engineering Goals

Frontal is a high-performance terminal user interface (TUI) harness written in **Rust**, designed to decouple the visual interface from agentic model execution, consuming the `stream-json` protocol emitted via pipes (`stdin`/`stdout`) by the Antigravity CLI (`agy`) and compatible engines.

### Strategic Goals
- **Zero Latency and Stable 60 FPS**: Eliminate interface freezes, scrollback breakage, and framerate drops during massive token streaming.
- **Process Isolation**: Strict decoupling between AI engine lifecycle (subprocess) and terminal rendering layer.
- **Superior Visual Ergonomics**: Blend the terminal solidity of `agy` with the rich presentation of OpenCode (dedicated tool cards, collapsible thought blocks, context pills, and multiple responsive panels).
- **Minimal Resource Consumption**: Single compiled Rust binary with zero external runtime dependencies (no V8, Bun, Python, or Node).

---

## 2. Official Technology Stack (Rust)

The crate selection was rigorously evaluated to ensure compilation speed, stability, and adherence to the demands of a continuous-streaming terminal harness.

### A. Official Crates Table

| Architectural Layer | Crate / Library | Version / Configuration | Technical Role and Rationale |
| :--- | :--- | :--- | :--- |
| **Presentation & TUI** | `ratatui` | `latest` (base features) | Immediate-mode rendering engine with double-buffering and deterministic `Rect` layout. |
| **Terminal Backend** | `crossterm` | `latest` (`event-stream`) | Raw mode manipulation, TrueColor (24-bit) support, Kitty Keyboard Protocol, and microsecond cell diffing. |
| **Async Runtime & IPC** | `tokio` | `1.x` (`full`) | Async runtime for subprocess orchestration (`tokio::process`), IPC channels (`mpsc`, `broadcast`), and timers. |
| **Pipe Reading** | `tokio-util` | `0.7.x` (`codec`) | Continuous decoding via `LinesCodec::new_with_max_length(16 * 1024 * 1024)` preventing buffer overflow and unbounded allocation. |
| **Serialization** | `serde`, `serde_json` | `1.x` (`derive`) | Typed deserialization of `stream-json` payloads and protocol state machine modeling. |
| **Prompt Editor** | `ropey` + Token Registry | `1.x` (custom buffer) | B-Tree text buffer (Rope) for fast editing, atomic mentions (`@`, `/`), and long paste collapse. |
| **Markdown Parsing** | `pulldown-cmark` | `0.12.x` (stream parser) | High-performance CommonMark event parser for modular message tree assembly (`MessageBlock`). |
| **Syntax Highlighting** | `syntect` | `5.x` (`default-fancy`) | Incremental per-line syntax highlighting (`HighlightLines`) with 150+ embedded grammars without C library compilation. |
| **Local Persistence** | `rusqlite` | `0.32.x` (`bundled`) | Embedded SQLite configured in WAL mode for command history, session metadata, and local cache. |
| **Clipboard** | `arboard` + OSC 52 | `3.x` | Native OS clipboard access with OSC 52 escape sequences for remote environments (SSH). |
| **Virtual Terminal (PTY)** | `portable-pty` | `0.8.x` (future scope) | Optional future extension if an interactive embedded terminal emulator is integrated (outside active scope). |

---

### B. Critical Tooling Decisions (Post-Audit)

1. **Replacement of `tui-textarea` with `ropey` + Custom Token Registry**:
   - *Limitation of `tui-textarea`*: Based on simple `Vec<String>` with styling limited to regex. Lacks native representation of **atomic semantic tokens** (context pills `@file`, line references `main.rs#10-25`, or `/cmd` commands navigated and deleted as a single character).
   - *Limitation on Long Pastes*: Bulky insertions (> 5 lines) in `tui-textarea` distort the terminal layout. Retaining hundreds of pasted lines in the buffer while hiding them visually would cause divergence between Rope character/line indices and actual cursor position.
   - *Adopted Solution*: Dedicated `PromptEditor` struct utilizing `ropey` paired with an extmark table. Long pasted text (> 5 lines) is stored in a `HashMap<PasteId, String>` outside the `Rope`, inserting only the visual atomic token `[Pasted #id: ~N lines]` into the buffer. Raw payload is transparently re-expanded only when assembling the JSON message sent to `agy`'s `stdin`.

2. **Replacement of `ratatui-markdown` with Direct `pulldown-cmark` Integration**:
   - *Limitation of off-the-shelf crates*: `ratatui-markdown` and similar crates generate a monolithic static `ratatui::text::Text` structure. They recalculate the entire document on every change and lack support for:
     - Incremental streaming of delta tokens.
     - Collapsible internal reasoning blocks (*thought blocks*).
     - Dynamic tool invocation cards with visual status (`running`, `completed`, `error`).
   - *Adopted Solution*: Direct consumption of `pulldown-cmark` SAX events producing an internal tree of typed blocks (`enum MessageBlock { Text, Code, ToolCall, Thought }`), rendered and cached individually.

3. **Retaining `syntect` (Rejection of Tree-sitter in Rust)**:
   - *OpenCode Evaluation*: OpenCode uses Tree-sitter WASM because the Bun runtime runs WebAssembly modules without native C code compilation.
   - *Cost in Rust*: In Rust, native Tree-sitter grammars would require importing 30+ `tree-sitter-*` crates, each requiring C compilation via `cc` during build. This would dramatically inflate build times and compromise cross-platform portability.
   - *Advantage of `syntect`*: Bundles Sublime grammars into a fast serialized binary, processing syntax highlighting incrementally line-by-line with zero C compiler overhead.

---

## 3. Architectural Guidelines and Engineering Patterns

The cross-analysis between the simplicity of `agy` and the sophistication of `opencode` precisely defines Frontal's architectural boundaries.

```
+-------------------------------------------------------------------------------+
| FRONTAL ARCHITECTURAL FLOW (Rust Engine)                                      |
|                                                                               |
|   +-----------------------+                                                   |
|   |  agy Subprocess /     |                                                   |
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

### A. What We Must NOT Adopt from OpenCode (Anti-Patterns for Frontal)
1. **In-Memory HTTP/SSE Server**: OpenCode required an internal HTTP/SSE server to unify Web, Desktop, and TUI surfaces. Frontal is a terminal-focused harness and interacts with `agy` directly through process pipes. Adopting HTTP/SSE would introduce port conflict risks, serialization overhead, and unnecessary network attack surfaces.
2. **Shadow Git in the Terminal**: OpenCode runs Git Plumbing (`write-tree`, `alternates`) because it is the tool-executing engine itself. In Frontal, the underlying engine (`agy`) is already responsible for filesystem isolation and modification. Recreating Git snapshots in the harness would cause redundant concurrent I/O.
3. **Heavy CQRS and Event Sourcing**: Strict sequencing (`seq`) and heavy relational projection tables are unnecessary for a terminal harness. Frontal uses lightweight SQLite for metadata and history.

### B. What We Must Adopt from OpenCode and Agy
1. **Two-Level Render Cache (Render Memoization)**:
   - Never process Markdown or syntax highlighting inside the `terminal.draw()` closure.
   - **Level 1 (Semantic / Immutable):** Finalized messages are converted into an internal block AST (`Vec<MessageBlock>`), with `syntect` syntax tokens generated exactly once, independent of terminal width.
   - **Level 2 (Visual / Viewport-Dependent):** Visual cache `RenderedTurnCache { width: u16, revision: u64, visual_lines: Vec<Line<'static>> }`. Lines are wrapped and cached only for the current `width`. Recalculation is triggered only on resize events (`SIGWINCH` / `area.width != cached.width`) or collapsed state changes (when the user expands/collapses thoughts or tool blocks, incrementing `revision`).
   - Only the active streaming turn processes incremental deltas. This guarantees $O(1)$ draw cost and continuous 60 FPS, without repeated word-wrapping recomputations in the render loop.
2. **Intelligent Sticky Scroll**:
   - Viewport remains anchored to the last line during token streaming.
   - If the user uses the mouse wheel or navigation keys to scroll up into history, anchoring is immediately disengaged.
   - Scrolling back to the end of the conversation restores automatic anchoring.
3. **Intelligent Collapse of Bulky Pastes**:
   - Clipboard text insertions exceeding 5 lines are visually compacted into a `[Pasted #id: ~N lines]` pill, preserving the complete buffer in memory while preventing terminal distortion.
4. **Strict Subprocess Shielding and Cleanup**:
   - Process group leadership configuration (`setpgid(0, 0)` via `std::os::unix::process::CommandExt::process_group(0)`).
   - In the `pre_exec` hook of the `agy` subprocess, call `libc::prctl(libc::PR_SET_PDEATHSIG, libc::SIGTERM)`. To protect against boot race conditions, validate immediately: `if libc::getppid() != parent_pid { libc::_exit(1); }`.
   - Subprocess spawning must always occur on the harness's main orchestration thread (never inside ephemeral Tokio worker threads where `PR_SET_PDEATHSIG` would bind to a disposable TID).
   - Registration of a panic hook (`std::panic::set_hook`) in Frontal that restores the terminal (`disable_raw_mode`, `LeaveAlternateScreen`) and dispatches `killpg(pgid, SIGTERM)` before aborting the master process.

---

## 4. Consolidated Architectural Capabilities and Quality Criteria (v0.20.0, 276 tests)

Frontal's architecture is organized into modular capability domains, evolving in a continuous workflow driven by Project Board cards under strict invariance and quality criteria.

---

### 4.1 Foundation, Protocol, and Headless IPC
- [x] Cargo workspace configuration, linters (`clippy -- -D warnings`), formatting (`rustfmt`), and zero comments in code ([AGENTS.md](file:///home/julio_regino/workspace/Github/frontal/AGENTS.md)).
- [x] Internal event envelope multiplexed with `(SessionId, EngineEvent)` from the ground up.
- [x] Typed `serde` deserialization of the `stream-json` protocol (`init`, `step_update`, `result`, tool calls, and usage telemetry), with resilient handling of unknown fields.
- [x] `EngineTransport` transport abstraction with dual implementation: `SubprocessEngine` (native `agy` binary execution) and `FixtureReplayEngine` (deterministic replay of `.ndjson` streams for offline testing).
- [x] Asynchronous subprocess orchestration via `tokio::process`, line decoding via `LinesCodec::new_with_max_length(16 * 1024 * 1024)`, and continuous `stderr` draining in a dedicated task.
- [x] Robust POSIX isolation: process group leadership (`process_group(0)`), `PR_SET_PDEATHSIG` on the main thread, `getppid()` validation in `pre_exec`, and `EngineHandle::interrupt()` method dispatching `killpg(pgid, SIGINT)`.
- [x] Headless CLI driver (`cargo run -- --headless --prompt "..."` and `--replay-file <path>`) for end-to-end verification without TUI.

#### Consolidated Invariants — Foundation and IPC
- **Complete Typed Contract:** 100% of real `agy 1.4.7` events mapped without parse failures in unit tests.
- **Buffer Resilience:** Reading NDJSON payloads up to 16 MB without buffer overflow or backpressure lockups.
- **Zero Orphan Processes:** Tests verifying that normal exit, pipe error, `SIGINT`, or `kill -9` of Frontal immediately terminate all child subprocesses.
- **Verified Headless Driver:** Successful execution of a real turn against `agy` and a simulated turn via `.ndjson` fixture.

---

### 4.2 Core TUI, Conversation Viewport, and 2-Level Cache
- [x] Clean terminal initialization with `crossterm` and `ratatui`: raw mode, alternate screen, TrueColor, and `EnableBracketedPaste`.
- [x] Registration of `std::panic::set_hook` for guaranteed terminal restoration (`disable_raw_mode`, `LeaveAlternateScreen`) before aborting.
- [x] Event loop with decoupled async rendering at 60 FPS debounced.
- [x] Viewport with history and `Sticky Scroll` state machine (bottom auto-scroll, immediate unanchoring on manual scroll, and re-anchoring when returning to footer).
- [x] 2-level render cache: Level 1 (immutable semantic AST `MessageBlock`) and Level 2 (`RenderedTurnCache` indexed by `(width, revision)`).
- [x] Temporary `MinimalInputStub` widget implementation (~40 lines) for basic typing (`String`, `Backspace`, `Enter`), enabling TUI turn testing prior to the advanced editor.
- [x] Layout and render tests using `ratatui::backend::TestBackend` without requiring an interactive TTY.

#### Consolidated Invariants — Core TUI and Cache
- **$O(1)$ Rendering Invariant:** In a conversation with hundreds of messages, consolidated turns register zero layout recomputations on each new token in the active turn.
- **Deterministic Sticky Scroll:** Automated tests covering auto-scroll, unanchoring on `ScrollUp`, and re-anchoring on `ScrollDown`.
- **Clean Restoration:** Zero terminal corruption on panic or cancellation.

---

### 4.3 Markdown Streaming, Incremental Highlighting, and Tool Cards
- [x] Incremental Markdown pipeline over `pulldown-cmark`, tolerant of open code fences and unclosed tables during streaming.
- [x] Incremental syntax highlighting with `syntect` preserving `(ParseState, HighlightState)` checkpoints per completed line.
- [x] Dedicated visual cards for tool execution (`running`, `completed`, `error`) displaying parameters and outputs.
- [x] Collapsible internal reasoning blocks (*thought blocks*) with keyboard/mouse toggling invalidating only Level 2 cache for that message.

#### Consolidated Invariants — Streaming and Markdown
- **Streaming Stability:** Character-by-character fuzzing injection of complex Markdown and code with zero panics.
- **Frame Budget:** Stable 60 FPS rendering even during continuous code streaming exceeding 300 lines.
- **Operational Cards:** Correct display of tool start and completion states captured from the real protocol.

---

### 4.4 Prompt Editor with Semantic Tokens, Autocomplete, and Persistence
- [x] Multiline editing buffer over Rope tree (`ropey`).
- [x] Floating layer / popover overlay base primitive with prioritized key capture (`Up`, `Down`, `Tab`, `Esc`, `Enter`), reusable across the modal ecosystem.
- [x] Extmark table for atomic semantic mentions (`@file`, `/cmd`) with atomic deletion and navigation.
- [x] Asynchronous file search for `@` executed in background without blocking the TUI render loop.
- [x] Interception of bulky pastes (> 5 lines): payload stored in `HashMap<PasteId, String>` outside the `Rope`, retaining only the `[Pasted #id: ~N lines]` token in the buffer.
- [x] Navigable input history and local persistence via `rusqlite` (WAL mode), with schema already structured for session metadata.
- [x] Clipboard support via `arboard` and OSC 52 escape sequences for remote terminals.

#### Consolidated Invariants — Editor and Persistence
- **Token and Cursor Integrity:** Atomic token deletion and transparent expansion of long pastes in JSON payload without cursor divergence.
- **Zero Blocking in Autocomplete:** Smooth typing even in workspaces with over 10,000 files.
- **Safe Concurrent Persistence:** History read and write in SQLite WAL without contention on Tokio main thread.

---

### 4.5 Multi-Session Tabs, Modal Dialogs, and Advanced Ergonomics
- [x] Multi-session tab management (`Alt+1` to `Alt+9`) atop unified `SessionManager`.
- [x] Background tab isolation: inactive sessions accumulate AST without computing visual layout (Level 2).
- [x] Floating modal dialog stack atop overlay primitive with translucent backdrop and exclusive focus.
- [x] Model and parameter switching modal via **hot-respawn** (`--conversation <UUID>`).
- [x] Fast commands modal (`Ctrl+P`).
- [x] Integrated diff viewer based on tool deltas and on-demand inspection.
- [x] Sensory notifications (terminal bell and OSC 9 / OSC 777).

#### Consolidated Invariants — Multi-Session and Modals
- **Isolated Multi-Session:** 3 simultaneous streaming sessions without visual state leakage or FPS degradation.
- **Strict Modal Precedence:** Modals consume 100% of keyboard events without leaking to editor or viewport.
- **Rigorous Quality:** `cargo check`, `cargo clippy -- -D warnings`, `cargo fmt --check`, and `cargo test` 100% green, zero comments in code.

---

### 4.6 UI/UX Polish, Ergonomics, and OpenCode Visual Alignment (v0.7.1)
- [x] **Continuous Colored User Band:** Operator prompt block rendered with 100% width background fill (`BG_USER_CONTAINER`), separating user input from model output.
- [x] **Vertical Symmetry and Indentation:** Uniform 3-column indentation for assistant, reasoning (`thought`), tool, and error blocks, visually aligning text columns with user `" ┃ "` margin.
- [x] **Discreet Turn Summary:** Minimalist inline telemetry at the footer of each completed turn (`▣ <mode> · <model> · <duration> · <tok/s>`), powered by the `TurnMeta` contract.
- [x] **Single-Screen `/model` Modal with Slider:** Real-time search with automatic catalog normalization (`normalize_catalog`) and horizontal reasoning effort slider (`◀ ●──◎──● ▶`) controlled via `Left`/`Right`/`Tab`/`BackTab`.
- [x] **Clean Bipartite Footer:** Current working directory (`cwd_display`) on the left and priority shortcut (`Ctrl+P: Commands`) on the right, eliminating hash identifiers and redundant shortcuts.
- [x] **Clipboard Extraction Fidelity:** Precise and ordered removal of visual prefixes (`"   ▎ "`, `"   ! "`, `"     "`, `" ┃ "`, `"   "`), guaranteeing clean text copy without box-drawing residue or trimmed characters.
- [x] **Atlas Crimson Visual Theme:** Obsidian palette with crimson and deep ruby accents, including *Backdrop Dimming Overlay* (`BACKDROP_BG`, `BACKDROP_FG`, `Modifier::DIM`).
- [x] **Centralized Welcome State & Context Sidebar:** Welcome panel with clean transition to chat and responsive sidebar displaying session metrics, context window, and tokens.
- [x] **2-Column Autocomplete Popover:** Aligned floating menu with 8-item sliding window for local commands and files.
- [x] **Generic Component `DialogSelect<T>` (Card #19):** Unified selection dialog with multi-term search, categories, and ergonomic navigation for `/resume` and `Ctrl+P`.
- [x] **Readline Shortcuts & Comfortable Editing:** Eradication of `MinimalInputStub`, native $O(1)$ editing on `ropey` with atomic extmarks, grouped undo (`Ctrl+Z`), and Readline-style navigation (`Ctrl+A`, `Ctrl+U`).
- [x] **Unified Test Suite:** 175 automated tests across 8 hermetic domains in `tests/suite.rs` covering layout, clipboard fidelity, latency < 2ms at 60 FPS, and resize resilience.

---

### 4.7 Containment Guardian for Destructive Commands and Modal Confirmation (Card #24 - v0.8.0)
- [x] **Deterministic Risk Matrix (`src/security.rs`):** Risk assessment (`DangerAssessment`, `RiskCategory`) covering recursive deletion (`rm -rf`, `rmdir`), destructive VCS (`git reset --hard`, `clean -fd`, `push -f`, `branch -D`), disk manipulation (`dd`, `mkfs`, `shred`), and destructive SQL (`DROP`, `TRUNCATE`), with support for Git global flags and database CLIs (`psql`, `sqlite3`, `mysql`).
- [x] **Zero False Positives:** Ignores safe read commands (`cat`, `ls`, `grep`, `echo`) and file read/write tool calls (`write_file`, `edit_file`).
- [x] **Confirmation Modal (`DangerConfirmationModal`):** Ruby-bordered dialog with content-based dynamic width (58–76 columns) and compact height (11–12 lines), with approval via `Enter` and blocking via `Esc` or `Ctrl+C`.
- [x] **Streaming Suspension:** Immediate interception in the async stream suspending incoming events in `suspended_events` until operator authorization.
- [x] **State Isolation:** Safe state synchronization and preservation during tab swapping cycle (`App` ↔ `TabState`).

---

### 4.8 Minimalist Visuals, Interactive Expansion, and Mouse Navigation in Modals (Card #25 - Done)
- [x] **Tool Sanitization and Auto-Collapse (`6d41ea6`, `9bc9ac5`):** Stripping of terminal control characters (`\r` and ANSI escapes), auto-collapsing upon execution completion, and interactive accordion toggle on left mouse click on the command line.
- [x] **Prompt Staging Queue and Turn Barrier (`b44ed35`, `9bc9ac5`):** Buffering in `queued_prompts` and `pending_engine_prompts` integrated into `std::mem::swap` cycle between `App` and `TabState`, blocking concurrent turns and dispatching automatically on completion.
- [x] **Unknown Slash Command Interception (`9bc9ac5`):** Interception at local TUI layer for unmapped commands starting with `/`, displaying an immediate error block without leaking to the engine subprocess.
- [x] **Markdown Loose Lists (`src/ui/markdown/parse.rs`):** Buffering of pending list markers to prevent paragraph closure (`TagEnd::Paragraph`) from prematurely capturing list item spans, eliminating orphan markers on isolated lines (`d89a013`).
- [x] **Minimalist Styling of Thoughts and Tools (`src/ui/cache/format.rs`):** Replacement of noisy badges (`[DONE]`, `[RUNNING]`) with a discreet circular marker `●` (green for completed, yellow for running, red for error). Adoption of OpenCode pattern for reasoning (`+ Thought` / `- Thought`) with lateral border in `ACCENT_RUBY` (`│ `) and indented output (`8979869`).
- [x] **Margin and Noisy Tag Cleanup (`src/ui/app/render.rs`):** Removal of `[auto]` tags from prompt container title and turn footer (`▣`), aligning message stream and spinner to column 0 on the left.
- [x] **Modal Mouse Navigation and Selection (`src/ui/modal/select/` [formerly `select.rs`], `src/ui/modal/mod.rs`, `src/ui/app/events.rs`):** Mouse click and scroll support in generic `DialogSelect`, allowing direct selection and action triggering with left click while compensating visual offset of category headers (`[Current Sessions]` and `[Past Sessions]`) (`d80a9a3`).

---

### 4.9 Productivity Commands: /new, /quota, and /resume with Real Hydration (Card #22 - v0.9.0)
- [x] **`/new` Command:** Opening a clean new tab or reinitializing current empty tab without unnecessary persistence.
- [x] **`/quota` Command:** Model quota modal (`Gemini Models`, `Claude and GPT models`, `Gemini 4 Argon`), dual-limit (weekly and 5 hours), plan and account, extracted via one-shot async `agy` subprocess with POSIX isolation, 60s in-memory TTL cache, and design aligned with Frontal standards.
- [x] **`/resume` Command with Real History Hydration:**
  - Reading and hydrating `RenderCache` from `~/.gemini/antigravity-cli/brain/<uuid>/.system_generated/logs/transcript.jsonl` when resuming a session, eliminating empty viewport or persistent splash screen.
  - Preserving semantic session title (e.g., `"Eae"` in `conversation_summaries.db`), avoiding overwrite by raw UUID in `tab.title` and SQLite history.
  - Immutability of historical timestamp in session selector, preventing inappropriate update to "just now" before operator submits a new prompt.

---

### 4.10 Context Telemetry, Hardening, and Compaction (Cards #26 & #28 - v0.17.0; Card #41 - v0.18.0; Card #29 - Todo)
- [x] **Context Telemetry in Sidebar (Card #26):** `ModelSpec` resolution ordered as engine `init`/`step_update`/`result` metadata, then `[context_windows]` overrides in `~/.frontal/config.toml`, then provider-family heuristics, with an explicit open-window fallback that never fabricates percentages. The sidebar retains the last valid snapshot across submissions, streaming deltas, errors, and tab swaps, consolidating usage at `result`, and presents an OpenCode-style minimal panel starting below the top divider, separated from the prompt column by a fixed gap and aligned with the same right edge as the input, divider, and footer shortcut (Context, grouped token count, used percentage, explicit window-unknown fallback, dedicated panel background), which the operator can hide through `Ctrl+B` or the commands modal; trajectory and cache metrics remain tracked in tab state for later surfaces. Telemetry snapshots, resumed OpenCode usage, and per-turn footer metadata are persisted so `/resume` restores tokens, percentage, model, duration, and rate, and model identifiers are sanitized at config ingress, engine arguments, and labels.
- [x] **RenderCache Clamping, Async SQLite, and Semaphore Gauge (Card #28):** O(1)-memory `clamp_tool_output` (100 head + 50 tail lines, 2048-char per-line cap) applied in `upsert_tool_call` and `push_historical_tool_call`; synchronous external `conversation_summaries.db` lookups offloaded to `PromptHistory`'s background worker (`worker.rs`) with in-memory `agent_cache`, `custom_title` preservation across `/resume` and turn completions, and `500ms`/`5000ms` busy timeouts; compact semaphore context gauge (`ModelSpec::semaphore`: Green `< 50%`, Yellow `50%..75%`, Red `>= 75%`) shared across the sidebar and narrow-screen/hidden-sidebar footer (`● X% (used/threshold)`).
- [x] **Pre-Spawn `/resume` Model, Effort, and Transcript Telemetry Restoration (Card #41):** Symmetric `transcript::parse_transcript_telemetry` / `load_usage` extractor for `agy` `PLANNER_RESPONSE` entries (`model`, `input_tokens`, `output_tokens`, `cache_read_tokens`, deduplicated `step_index`, turns), `EngineConfig::split_model_effort`, unified `hydrate_session_blocking` executed prior to `create_subprocess_session`, backend-compatible model/effort inheritance that isolates global `user_config` on `/resume`, and stale local telemetry reconciliation against newer external `agy` / `opencode` runs.
- [ ] **Multi-Harness `/compact` Orchestration (Card #29):** Native `/compact` command with explicit per-backend semantics (two-phase disconnect + one-shot `agy --conversation <UUID> --print "/compact"` + hot-respawn for `BackendKind::Agy`; verified native compaction or explicit notice for `BackendKind::OpenCode`).

---

### 4.11 Multimodal Image Attachment & ACP Delivery (Card #20 - v0.14.0)
- [x] **Clipboard & Drag-and-Drop Capture:** Native `Ctrl+V` / `Alt+V` / empty bracketed-paste image capture via `arboard` and bounded platform fallbacks (`wl-paste`, `xclip`, `powershell.exe` + zero-dep 24/32bpp BMP decoder), zero-dep RGBA-to-PNG encoding with dimension/CRC deduplication into `~/.frontal/cache/media/`, and bracketed-paste image path detection (`.png`, `.jpg`, `.jpeg`, `.webp`, `.gif`, `.bmp`), all offloaded from the 60 FPS `tokio::select!` loop via `spawn_blocking`.
- [x] **Atomic Editor Extmarks & OpenCode-Style Chat Display:** Atomic `ExtmarkKind::Media` tokens (`[Image #N]`) styled in `ACCENT_RUBY` inside `PromptEditor`, preserved in chat transcripts as highlighted `[Image N]` markers with `[file] <clipboard|filename>` attachment footer lines rendered as `ACCENT_RUBY` ` file ` badges and `TEXT_MUTED` labels in `RenderCache` (`user_format.rs`).
- [x] **Structured Multimodal Engine Delivery (`AcpEngine` & `OpenCodeEngine`):** `PromptPayload` (`text` + `media: Vec<MediaItem>`) dispatched via `AcpEngine` (`agy acp --stdio` JSON-RPC 2.0 with RFC 4648 Base64 `ImageContentBlock` and async permission auto-approval) for `BackendKind::Agy` and repeatable `--file` flags for `BackendKind::OpenCode`.

### 4.12 Centralized Hero Welcome State (Card #21 - v0.15.0)
- [x] **Hero Layout & Atlas Gem Wordmark (`src/ui/app/render/welcome.rs`):** Vertically and horizontally centered Hero welcome layout keeping top tab bar and bottom-right version footer pinned, rendering a 4-row `Frontal` OpenCode-style half-block logo (`35×4`) with Atlas Crimson vertical gradient and a contrast-lifted `6×6` truecolor Atlas Gem in place of `"o"`.
- [x] **Under-Input Meta Bar & Directional Autocomplete:** `cwd_display` and `Ctrl+P: Commands` anchored directly beneath the centered `PromptEditor`, downward-anchored `AutocompletePopover` with dynamic `max_visible` clamping to terminal bounds, immediate transition to standard layout on first submit across `Agy` and `OpenCode`, and graceful compact fallback below `50×16`.

### 4.13 Double-Esc Turn Interruption & Command Cleanup (Card #40 - v0.16.0)
- [x] **Removal of `/interrupt` & `Ctrl+C` Turn Coupling:** Removed `/interrupt` from autocomplete, `/help`, and `CommandsModal`, and decoupled active-turn interruption from `Ctrl+C` (retaining selection copy, input clear, and double-`Ctrl+C` quit).
- [x] **Double-`Esc` State Machine & 60 FPS Expiry:** Per-tab `esc_armed_at` timestamp with `INTERRUPT_ARM_TIMEOUT` (`1500 ms`), strict `Esc` precedence (modals -> popover -> selections -> arm/confirm), automatic ticker expiration, `Thinking...  esc again to interrupt` hint in `TEXT_INTERRUPT_HINT` with narrow-width fallbacks, and a muted `Prompt interrupted` turn-footer block (`BlockKind::Interrupted` in `TEXT_MUTED`).

### 4.14 Unified Session Indexing, OpenCode Discovery/Hydration, and Title Provenance (Card #34 - v0.19.0)
- [x] **Unified `history.db` Index & Partitioned Store (`sessions.rs`, `sync.rs`, `worker.rs`):** Added explicit `backend` and monotonic `title_source` (`Default < Provisional < Semantic < Custom`) columns with migration backfill, single-worker deterministic SQLite warmup (`pinned_titles` + `known_models`), negative probe cache (`probed_empty`), and batched WAL upserts (`BEGIN IMMEDIATE`/`COMMIT`/`ROLLBACK`).
- [x] **External OpenCode Discovery & Message Hydration (`opencode.rs`, `src/ui/history.rs`):** Read-only discovery of top-level unarchived OpenCode `session_v2` rows (ms-to-sec timestamp normalization, `model`/`variant` effort parsing, placeholder title filtering) and full `session_message` multi-block hydration (`user`, `thought`, `tool`, `assistant` + `TurnMeta`).
- [x] **Monotonic Title Auto-Upgrade & Unified `/resume` (`TabState`, `resume.rs`, `stream.rs`, `tabs.rs`, `select/`):** Provisional first-prompt tab titles automatically upgrade when delayed semantic titles arrive from `Agy` or `OpenCode` while preserving `/rename` (`TitleSource::Custom`), and `/resume` displays unified `[Agy]` / `[OpenCode]` engine badges with badge-aware truncation/filtering and explicit backend/effort resolution on `respawn_active_session`.

### 4.15 OpenCode Global Stats Subpage, Two-Step `/resume` Deletion, and Wrap Consolidation (Card #35 - v0.20.0)
- [x] **OpenCode `/quota` Global Usage & Tool Stats (`stats.rs`, `opencode_api.rs`, `cli.rs`, `fetch.rs`):** Added asynchronous `Global Usage & Tool Stats` subpage (`opencode stats --json --models --tools --cost`) reachable via `g` / `Tab`, non-blocking background Go credential resolution (`OPENCODE_FETCH_STATE` + `OpenCodeFetchGuard`), unified POSIX-isolated `run_bounded_command` for bounded subprocess execution, finite percent guards, and waiter-queue coalescing (`QUOTA_FETCH_STATE` / `STATS_FETCH_STATE`).
- [x] **Two-Step `/resume` Deletion & Tombstones (`select/mod.rs`, `select/render.rs`, `sessions.rs`, `worker.rs`, `sync.rs`):** Partitioned `DialogSelect` into `select/mod.rs` and `select/render.rs` with two-step deletion (`Delete` / `Ctrl+D` -> `Confirm delete?`), open-tab protection preserving search queries, persisted `deleted_sessions` tombstones with unified `ext-` prefix normalization, non-blocking `PromptHistory::drop` DB-only flush, and asynchronous `opencode session delete` cleanup.
- [x] **Wrapping, Modal Layout, and Command Cleanup (`markdown/wrap.rs`, `markdown/render.rs`, `app/render/input.rs`, `commands/`):** Shared visual word-wrap helper across Markdown tables, indentation-preserving `CodeBlock` sections, wrapped `UsageModal` descriptions, and Welcome/chat `PromptEditor` input boxes; standardized modal header/`esc ` alignment; removed obsolete `/diff` viewer and `/sidebar` slash command while preserving `Ctrl+B` sidebar toggle.

---

## 5. Future Feature Specifications (RFCs & Extensibility)

### A. Process-Level Agent Routing for Subagents

#### 1. Diagnosis and Limitation of Current Mechanism (`agy`)
In the original Antigravity CLI, subagent spawning is locked to four abstract tiers:
- The `invoke_subagent` tool schema strictly validates the enum: `["inherit", "flash_lite", "flash", "pro"]`.
- The Go binary explicitly rejects any custom identifier with the internal error:
  `agent: model must be 'inherit', 'flash_lite', 'flash', or 'pro', got %q`.
- This prevents the operator or agent from selecting specific models available in the ecosystem (e.g., `claude-sonnet-5-5-high`, `gemini-3.8-flash-high`, or specific checkpoints listed by `agy models`).

#### 2. Solution Architecture in Frontal (Rust Harness)
Because the `agy` Go binary processes tool calls internally and rejects models outside `["inherit", "flash_lite", "flash", "pro"]` before any IPC reaches the harness, transparent interception of the internal `invoke_subagent` tool is not feasible. Frontal's solution employs two deterministic and decoupled paths:

1. **Direct Dispatch via Frontal Interface (UI & Prompt Triggers)**:
   - The operator or TUI shortcuts invoke subagents explicitly via prompt mentions (e.g., `@researcher <task>` or `/agent researcher <task>`).
   - Frontal (`SubprocessSupervisor`) spawns a child process via `tokio::process::Command` executing `agy --input-format stream-json --output-format stream-json --model <profile.model> --mode <profile.mode> --effort <profile.effort>`.
   - The NDJSON output from the subagent is routed to a background tab or task pane in Frontal, and its final result can be injected back into the main turn context.

2. **Local Frontal MCP Server (`frontal_delegate`)**:
   - Frontal exposes a lightweight local MCP server via stdio pipes, registered in `agy`'s configuration (`agy mcp add frontal stdio ...`).
   - This MCP exposes the tool `delegate_agent(role: string, prompt: string)`.
   - When the orchestrator LLM decides to delegate work, it invokes Frontal's MCP tool (instead of `agy`'s native `invoke_subagent`), enabling dynamic routing to profiles configured in `.frontal/agents.toml`.

3. **Declarative Agent Profiles (`.frontal/agents.toml`)**:
   Frontal will allow configuring agent profiles in the repository (`./.frontal/agents.toml`) or globally (`~/.frontal/agents.toml`):
   ```toml
   [agents.researcher]
   model = "gemini-3.8-flash-high"
   effort = "medium"
   mode = "plan"
   description = "Fast code exploration and reading"

   [agents.reviewer]
   model = "claude-sonnet-5-5-high"
   effort = "high"
   description = "Rigorous code review and adversarial tests"

   [agents.fast-linter]
   model = "gemini-3.8-flash-low"
   effort = "low"
   description = "Targeted lint and typing validation"
   ```

4. **Mandatory Engineering Safeguards**:
   - **Concurrency Control (`tokio::sync::Semaphore`)**: Each subprocess instance consumes memory (~50–150 MB). The harness will limit concurrent executions to a safe ceiling (e.g., 2 to 4 simultaneous subagents).
   - **Zombie Process Prevention**: Application of `PR_SET_PDEATHSIG` (Linux) and POSIX process groups (`setpgid`/`killpg`) to ensure Frontal termination immediately terminates all child subagents.
   - **State Isolation**: Each subagent will operate under a dedicated conversation ID to avoid concurrent write conflicts in SQLite (`conversation_summaries.db`). Parallel subagents must run in read-only mode (`--mode plan`), reserving file modifications for serialized turns.

---

### B. Consolidated UX, Rendering, and Visual Ergonomics Refinements

Based on empirical visual tests in the real terminal, the following 5 points were cataloged and consolidated in the interface:

#### 1. Processing / Thought Indicator in Output Scope (Inline Spinner / Status Card) [CONSOLIDATED]
- **Observed Problem:** During the interval between the operator submitting the prompt and the arrival of the first response token (or during model internal reasoning), `"Thinking..."` / `"Streaming..."` feedback was displayed only on the bottom status bar. The chat body remained static without immediate feedback in the operator's natural field of view.
- **Implemented Solution:** Inline animated spinner (`ACCENT_HIGHLIGHT`) and active turn indicator at the footer of the message stream integrated into `App::render`.

#### 2. Investigation of Reasoning Token (`thought`) Emission in `agy`'s `stream-json` [CONSOLIDATED WITH FALLBACK]
- **Observed Problem:** Even with `--effort high` and prompts requesting explicit reasoning, the native `agy` binary may omit `thought` deltas in the NDJSON protocol `step_update` event.
- **Implemented Solution:** Parser and RenderCache natively support collapsible reasoning blocks, maintaining graceful fallback display when the engine emits the consolidated response directly.

#### 3. Clean Markdown Rendering for Selection and Copying (Removal of Literal `#`, `##`, `###`) [CONSOLIDATED]
- **Observed Problem:** The Markdown renderer visually prefixed headings with `#`, `##`, and `###` markers. When selecting and copying text directly via the terminal emulator, these markers were copied along.
- **Implemented Solution:** Headings are styled visually with typographic weight and color (`BOLD`, accent color) and vertical padding, eliminating literal `#` markers from the render tree.

#### 4. Natural Viewport Anchoring and Alignment (Chat Too Low and Copy Breakage) [CONSOLIDATED]
- **Observed Problem:** The conversation stream stuck to the bottom of the screen even for short multi-line responses, distorting selection and scrolling.
- **Implemented Solution:** Adaptive viewport alignment: `Top-Aligned` when line count is smaller than visible height, activating bottom-anchored sticky scroll only when content exceeds screen height.

#### 5. Spacing and Visual Ergonomics (Breathing Room Between Chat, Status Bar, and Input) [CONSOLIDATED]
- **Observed Problem:** The last line of the conversation abutted directly against the status bar and input box without visual breathing room.
- **Implemented Solution:** Vertical margins and bipartite layout in Ratatui with breathing room and OpenCode ergonomic layout.

---

### C. Multi-Backend Support: OpenCode Integration and Strict Agy Isolation (Card #27 - Done)

#### 1. Overview and Motivation
- **Objective:** Allow Frontal to operate as a TUI harness for both Antigravity (`agy`) and OpenCode, enabling the use of multiple providers (Anthropic Claude, OpenAI, DeepSeek, etc.) and credentials already configured in the OpenCode environment.
- **Non-Negotiable Premise:** Keep the default `agy` backend 100% isolated, intact, and free of intermediate layers that introduce regressions or risk of detection/blocking by Google.
- **Card Status:** Done — consolidated on `main` (`v0.11.0`, verified with 232 tests across 8 hermetic domains).

#### 2. Delivered Capabilities
- **Decoupled Engine Abstraction (`FrontalEngine`):**
  - Independent `AgyEngine` and `OpenCodeEngine` modules sharing only `mpsc::Sender<SessionEnvelope>`, with `SessionEngine` retained as a compatibility alias.
- **On-Demand Spawning (*Lazy Spawning*):**
  - Per-turn OpenCode processes spawned only when a prompt is submitted, in their own process group with pgid registration cleared on reap.
- **Protocol Translation and Streaming:**
  - `OpenCodeStreamParser` translating NDJSON into canonical `StreamEvent`, with FNV-1a `callID` mapping and a single terminal event per turn.
- **Dynamic Model Selection (`/model`):**
  - Runtime catalog discovery via `opencode models` (no static list), a unified provider selector that includes Antigravity, and `provider/model#variant` effort mapping.
- **Resume Parity:**
  - Per-conversation message persistence in `history.db` with Agy transcript preference, backend derived from the conversation id, and title fallback.
- **Automated Upstream Governance:**
  - Still tracked as follow-up work (OpenCode release monitoring workflow).

#### 3. Architectural Requirements and Critical Mitigations (Advisor Guidelines)
- **Security and Deadlock-Free Permissions:**
  - Mandatory injection of pre-configured permissions into the OpenCode subprocess environment (`OPENCODE_PERMISSION`) to avoid interactive blocking in the Effect-TS backend.
  - Physical process freezing via `SIGSTOP`/`SIGCONT` for dangerous tools detected by the Security Guardian.
- **Subprocess Lifecycle Adaptation:**
  - Handling per-turn process semantics (avoiding `BrokenPipe` on `stdin`).
- **Monotonic Mapping in RenderCache:**
  - Internal translation table from `callID` (alphanumeric strings) to `step_index: u64` to prevent visual duplication of tool cards.
- **Strict Partitioning of Configuration and History:**
  - Key isolation in `config.toml`, disabling `strip_effort_suffix` for external models, and discriminator `backend` column in `history.db` to avoid polluting the Antigravity database.

---

## 6. Project Board #8 Snapshot (27 Done, 8 Todo)

Summary of the active backlog on [Project Board #8](https://github.com/users/julioCoronetti/projects/8) aligned with `v0.20.0` (`FrontalEngine` multi-harness architecture).

### Completed Milestones (`Done` — 27 Cards)
- `#1`, `#2`, `#5`, `#6`, `#7`, `#12`, `#13`, `#14`, `#15`, `#16`, `#17`, `#18`, `#19`, `#20`, `#21`, `#22`, `#24`, `#25`, `#26`, `#27`, `#28`, `#34`, `#35`, `#38`, `#39`, `#40`, `#41`.

### Active `Todo` Queue (8 Cards)

#### Session Sync, Telemetry & Sidebar Tools
1. **#36 (`priority:p2-medium`, `area:core`, `area:ui`):** Sidebar local operator tools (zero-LLM clickable quick actions and PGID-isolated `!<cmd>` mini-executor with optional context injection).
2. **#29 (`priority:p2-medium`, `area:core`, `area:ui`):** Multi-harness `/compact` orchestration (`AgyEngine` two-phase one-shot + hot-respawn vs explicit `OpenCodeEngine` semantics).

#### Editor, Search, Skills & Modal Workflows
3. **#37 (`priority:p2-medium`, `area:ui`):** Flexible prompt input box with visual word-wrap, dynamic responsive height, and volume-aware paste collapsing (`[Pasted ...]`).
4. **#30 (`priority:p2-medium`, `area:ui`):** Incremental in-tab search and highlight over L1/L2 `RenderCache` (`Ctrl+/`).
5. **#31 (`priority:p2-medium`, `area:core`, `area:ui`):** `@file#Lstart-Lend` context slice expansion on submission and `--file` attachment wiring in `build_opencode_args`.
6. **#32 (`priority:p2-medium`, `area:core`, `area:ui`):** Asynchronous local `SKILL.md` discovery and `/skills` modal expansion into `PromptEditor`.
7. **#23 (`priority:p2-medium`, `area:core`, `area:ui`):** `/mode` selector and dynamic switching (`auto`, `plan`, `accept-edits`) with explicit per-backend semantics for `AgyEngine` vs `OpenCodeEngine`.

#### Future Architecture RFC
8. **#33 (`priority:p3-low`, `area:core`, `documentation`):** Architectural RFC and controlled PoC for optional ACP transport (`opencode acp` and `agy acp --stdio`) in `.agents/docs/acp_architecture.md` without altering the default `AgyEngine` path.
