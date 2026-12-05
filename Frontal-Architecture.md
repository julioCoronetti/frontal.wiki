# Frontal Architecture (`0.22.0`)

Technical specification of the **Frontal** Rust harness, covering system topology, multi-engine multiplexing, subsystem layers, visual theming, and verification gates.

---

## 1. System Topology & Dataflow

```
+---------------------------------------------------------------------------------------+
| TUI FRONT-END (Rust / Ratatui / Crossterm — 60 FPS Non-Blocking Loop)                 |
|                                                                                       |
|   +-------------------+       +--------------------+       +----------------------+   |
|   |  PromptEditor     |       |  RenderCache (L2)  |       |  ModalStack          |   |
|   |  (Ropey + Extmark)|       |  (MessageBlock AST)|       |  (Select/Model/Quota)|   |
|   +---------+---------+       +---------+----------+       +----------+-----------+   |
|             |                           |                             |               |
|             v                           v                             v               |
|   +-------------------------------------------------------------------------------+   |
|   | App -> TabState (O(1) Tab Index & Viewport Sticky-Scroll State Machine)     |   |
|   +-------------------------------------+-----------------------------------------+   |
|                                         | tokio::sync::mpsc (SessionEnvelope)         |
|                                         v                                             |
|   +-------------------------------------------------------------------------------+   |
|   | SessionManager & FrontalEngine (Process Group Isolation & Stream Dispatch)    |   |
|   +-------------------------------------+-----------------------------------------+   |
+-----------------------------------------|---------------------------------------------+
                                          | POSIX Pipes (stdin / stdout / stderr)
        +---------------------------------+---------------------------------+
        v                                                                   v
+-------------------------+                                     +-----------------------+
| AcpEngine               |                                     | OpenCodeEngine        |
| (agy acp --stdio RPC)   |                                     | (opencode run --json) |
+-------------------------+                                     +-----------------------+
```

---

## 2. Multi-Engine Multiplexing & Protocol Translation

All engines implement the `FrontalEngine` dispatch contract in `src/infra/session/` and emit canonical `StreamEvent` envelopes (`Init`, `StepUpdate`, `Result`, `Error`, `Unknown`) into `TabState::apply_stream_event`, keeping UI rendering decoupled from engine specifics.

### 2.1 Engine Matrix

| Engine | Module | Process Model | Wire Protocol & Media Handling |
| :--- | :--- | :--- | :--- |
| **`AcpEngine`** | `src/infra/engine/acp/` | Persistent `agy acp --stdio` process | JSON-RPC 2.0 (`src/core/protocol/acp.rs`) with non-blocking `stdin` writer, async permission auto-approval, and RFC 4648 Base64 `ImageContentBlock` payloads. |
| **`OpenCodeEngine`** | `src/infra/engine/opencode.rs` | Lazy-spawned per-turn ephemeral supervisor | `opencode run --format json --thinking` (`--auto` in `auto` mode, `--agent plan` in `plan` mode) with `--file` media flags; `OpenCodeStreamParser` (`src/core/protocol/opencode.rs`) maps `step_start`, `text`, `reasoning`, `tool_use` (64-bit FNV-1a `callID` hash), and `step_finish` (step usage summed at engine level into terminal `StreamEvent::Result`). Clean exit (`0`) ends the turn without emitting `ProcessExited`. |
| **`FixtureReplayEngine`** | `src/infra/transport/replay.rs` | In-process replay | Deterministic `.ndjson` event replay via `AgyStreamParser` / `OpenCodeStreamParser` for hermetic integration tests. |

### 2.2 Cross-Engine Isolation & Model Discovery

- **Backend Selection (`BackendKind` & `BackendDescriptor`)**: `Agy` is the default (`src/core/backend.rs`, re-exported by `src/core/config.rs`). Backend-specific I/O, session compatibility, engine spawning, external history hydration, and usage fetching are isolated behind `BackendAdapter` and `BackendRegistry` (`src/infra/backends/{mod.rs,agy.rs,opencode.rs}`). Switching backend on an active tab clears incompatible `conversation_id` values (`UUID` for Agy vs `ses_*` for OpenCode).
- **Dynamic Model Discovery**: Both `agy models` (`src/infra/transport/mod.rs`) and `opencode models` (`src/infra/transport/opencode.rs`) run asynchronously off the UI thread (`10s` timeout) via `BackendRegistry::spawn_model_discovery`, pushing live updates into any open `/model` modal and selectively retrying only undiscovered backends when `/model` opens.
- **Effort Mapping**: Agy passes `--effort` (`Low`/`Medium`/`High`/`Max`), whereas OpenCode encodes reasoning effort as the `#variant` suffix on `--model` (`Low -> low`, `Medium -> high`, `High -> max`).

---

## 3. Repository Layers & Subsystems

### 3.1 Core Domain (`src/core/`)
- **`protocol/`**: Canonical `StreamEvent`, `EngineEvent`, `PromptPayload` (`text` + `media: Vec<MediaItem>`), `AgyStreamParser`, `OpenCodeStreamParser`, and ACP JSON-RPC 2.0 wire types.
- **`security/`**: Deterministic `DangerAssessment` containment matrix (`shell.rs`, `sql.rs`) intercepting destructive shell (`rm -rf`, `git reset --hard`, `git clean -fd`, `dd`) and SQL (`DROP`, `TRUNCATE`) tool calls, suspending stream processing in `suspended_events` until operator approval via `DangerConfirmationModal`.
- **`usage/`**: Pure quota, subscription plan, and OpenCode stats domain types and parsers (`mod.rs`, `parse.rs`, `opencode_parse.rs`).
- **`backend.rs`, `model_spec.rs`, `model_catalog.rs`, `config.rs`**: Pure domain descriptors (`BackendKind`, `BackendDescriptor`, `ModelIdFormat`, `SessionKey`), context window resolution (`init`/`step_update`/`result` telemetry -> `[context_windows]` overrides -> provider heuristics), semaphore thresholds, mergeable catalog lookups, and `UserConfig` schema without direct filesystem or SQLite I/O.

### 3.2 Infrastructure & Persistence (`src/infra/`)
- **`backends/`**: Closed enum-dispatched `BackendRegistry` over `BackendAdapter` (`mod.rs`, `agy.rs`, `opencode.rs`) isolating engine spawn, model discovery & catalog loading, session-ID compatibility, external history loading/hydration/renaming/deletion (`ExternalStoragePaths`), and usage cache/stats dispatch per backend.
- **`config_store.rs`, `model_catalog.rs`, `fs_search.rs`**: Persistent `~/.frontal/config.toml` load/save store, external model catalog discovery, and background workspace file indexing (`tokio::sync::watch`).
- **`usage/`**: Instantiated `UsageService` (`mod.rs`, `cli.rs`, `fetch.rs`, `opencode_api.rs`, `stats.rs`) managing Agy OAuth quota fetches, OpenCode Go API calls, OpenCode stats CLI subprocesses, and instance-scoped TTL caches without global mutable state.
- **`engine/` & `transport/`**: `LinesCodec::new_with_max_length(16 * 1024 * 1024)`, dedicated process groups (`setpgid(0, 0)`), `PR_SET_PDEATHSIG(libc::SIGTERM)` with `getppid()` anti-race guard, dedicated OS PGID reaper thread, and ordered `killpg` escalation (`SIGINT` -> `SIGTERM` -> `SIGKILL`).
- **`clipboard/`**: `arboard` text and RGBA image capture with zero-dependency Fixed-Huffman LZ77 DEFLATE PNG encoding (`image_codec.rs`, `deflate.rs`), pure-Rust SHA-256 deduplication and mtime-renewed LRU quota eviction (`media_cache.rs`, `128 MiB` / `256` files) into `~/.frontal/cache/media/`, bounded platform fallbacks, and OSC 52 escape output.
- **`history/`**: SQLite WAL store driven by a dedicated background worker (`worker.rs`) with centralized read-only opener (`sqlite.rs`), versioned migrations (`migrations.rs`), hydration API (`api.rs`, `hydrate.rs`), RAII `Drop` flush, unified `sessions` index (`backend`, monotonic `TitleSource`, `deleted_sessions` tombstones), external read-only sync against Agy (`transcript.jsonl`, `conversation_summaries.db`) and OpenCode (`opencode.db` `session_v2`/`session_message`), and per-turn `messages`/`telemetry` storage.

### 3.3 Terminal Interface (`src/ui/`)
- **`cache/` & `markdown/`**: L1 immutable `MessageBlock` AST + active-width-only L2 `(width, revision)` visual line cache with `cumulative_lines` $O(\log B)$ prefix-sum lookup, structured L1 clipboard extraction (`LineExtractMeta`), $O(1)$ `unconsolidated_count`, incremental `streaming.rs` prefix freezing across safe `\n\n` boundaries (with full re-parse on consolidation for reference links), `syntect` line checkpoints capped at `512` and evicted on consolidation, $O(1)$-memory `clamp_tool_output` (100 head + 50 tail lines, 2,048 UTF-8 chars/line), and `user_format.rs` media attachment badges (`[Image N]` / ` file `).
- **`editor/` & `autocomplete.rs`, `commands_registry.rs`**: `ropey` B-Tree buffer with `(rope_revision, width)` `RefCell` layout caching, copy-on-write `Arc<HashMap<PasteId, Arc<str>>>` undo snapshots, atomic `@file`, `/command`, and `[Image #N]` extmarks, collapsed bulky pastes (`> 5` lines), background file search, and unified `CommandRegistry` driving slash autocomplete, `/commands`, `/help`, `allows_args` validation, and command dispatch.
- **`tab.rs`, `viewport.rs`, `app/`**: $O(1)$ `TabState` indexing (`Alt+1..9`, `Ctrl+T`, `Ctrl+W`), pre-attach envelope buffering (`pending_envelopes`) in `SessionManager` preventing startup `Init` races, `VecDeque`-bounded `suspended_events` (`MAX_SUSPENDED_EVENTS = 512`), `OpToken`-guarded background respawn/clipboard tasks with in-flight prompt queueing, queued terminal escape writes synchronized with `Terminal::draw`, cursor suppression while any modal is open, double-`Esc` interruption (`1500 ms` arm window, `BlockKind::Interrupted`), centered Hero welcome state (`35×4` wordmark + `6×6` Atlas Gem, `< 50×16` fallback), responsive Context Sidebar ($\ge 100$ cols, `Ctrl+B` toggle) and narrow-screen footer gauge displaying usable context window (`spec.usable()`), red `Run /compact` warning at $\ge 75\%$, and live ACP `usage_update.used` refresh, plus viewport-aligned synthetic footer/spinner coordinates with L1 clipboard extraction.
- **`modal/`**: `ModalStack` with backdrop dimming, generic `DialogSelect<T>` with search and mouse support, `/model` unified provider/model selector with live discovery refresh and effort slider, `/mode` backend-aware execution mode selector (`auto`, `plan`, `accept-edits` on Agy; `auto`, `plan` on OpenCode) with `ACCENT_RUBY` non-default badge and permission gating, `/resume` with `[Agy]`/`[OpenCode]` badges, live `history.subscribe()` refresh, pre-spawn hydration, and two-step deletion, and `/quota` (`UsageModal`) backed by `infra/usage/UsageService` (`agy -p "/usage"` `12s` CLI path accepting `!groups.is_empty()`, non-fabricated HTTP fallback, explicit `UsageState::Unavailable` offline state, and UI-owned `RefCell` state fed via `mpsc::try_recv`).

---

## 4. Visual Theme (Atlas Crimson)

| Element | Constant | Value | Role |
| :--- | :--- | :--- | :--- |
| User Container | `BG_USER_CONTAINER` | `Rgb(24, 15, 28)` (`#180F1C`) | Operator prompt container background. |
| Context Sidebar | `BG_SIDEBAR` | `Rgb(34, 18, 24)` (`#221218`) | Context sidebar panel background. |
| Primary Accent | `ACCENT_PRIMARY` | `Rgb(177, 12, 41)` (`#B10C29`) | Logo, active borders, primary selection. |
| Highlight Accent | `ACCENT_HIGHLIGHT` | `Rgb(255, 59, 80)` (`#FF3B50`) | Active spinner, cursors, inline media markers. |
| Ruby Accent | `ACCENT_RUBY` | `Rgb(134, 16, 44)` (`#86102C`) | Badges, media extmarks, dialog selection. |
| Subtle Borders | `BORDER_SUBTLE` | `Rgb(96, 18, 40)` (`#601228`) | Modal frames, inputs, dividers. |
| Primary Text | `TEXT_PRIMARY` | `Rgb(255, 255, 255)` (`#FFFFFF`) | Primary messages and titles. |
| Muted Text | `TEXT_MUTED` | `Rgb(140, 125, 136)` (`#8C7D88`) | Metadata, shortcuts, collapsed blocks. |
| Active Tab Surface | `TAB_ACTIVE_BG` | `Rgb(38, 22, 30)` (`#26161E`) | Active tab pill background. |
| Active Tab Marker | `TAB_ACTIVE_DOT` | `Rgb(177, 12, 41)` (`#B10C29`) | Active tab indicator constant. |
| Backdrop Background | `BACKDROP_BG` | `Color::Reset` | Modal dimming background (terminal default). |
| Backdrop Text | `BACKDROP_FG` | `Color::DarkGray` | Dimmed background text under modals. |
| Interrupt Hint | `TEXT_INTERRUPT_HINT` | `ACCENT_HIGHLIGHT` (`#FF3B50`) | Double-`Esc` active-turn confirmation hint. |

---

## 5. Test Coverage & Quality Gates

Frontal (`0.22.0`) enforces zero comments in `.rs` files, a 500-line ceiling per `.rs` file, `cargo fmt --check`, `cargo clippy --all-targets -- -D warnings`, and an 8-domain hermetic test suite compiled as a single integration binary (`tests/suite.rs`):

| Test Domain | Verification Scope |
| :--- | :--- |
| `tests/domains/architecture/` | 500-line ceiling, zero comments, layer boundary ratchet, scanner matrix, metadata sync. |
| `tests/domains/protocol_and_cli.rs` | `stream-json` & OpenCode NDJSON decoding, 16 MB framing, CLI flags. |
| `tests/domains/engine_and_session/` | `AcpEngine`, `OpenCodeEngine`, POSIX `setpgid`/`killpg`, replay, multimodal payloads. |
| `tests/domains/cache_and_markdown/` | RenderCache L1/L2 $O(1)$, Markdown streaming, `syntect`, tool cards & table wrap. |
| `tests/domains/viewport_and_clipboard.rs` | Sticky scroll, prefix-stripped selection, UTF-8 wrap, OSC 52, notifications. |
| `tests/domains/editor_and_history/` | `ropey` editor, atomic extmarks, paste pills, PNG clipboard media, SQLite WAL. |
| `tests/domains/tabs_and_modals/` | Tab lifecycle, background streaming, `DialogSelect`, `/model`, `/quota`, `/resume` deletion. |
| `tests/domains/tui_integration/` | Hero welcome layout, visual input wrap, double-`Esc`, Context Sidebar, adversarial sizes. |
