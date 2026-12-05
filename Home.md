# Frontal

**Frontal** (`0.22.0`) is an asynchronous, decoupled Terminal User Interface (TUI) harness written in **Rust** for driving agentic CLI engines at a stable **60 FPS** with zero external runtime dependencies.

## 1. Purpose & Multi-Engine Scope

Frontal separates terminal presentation from AI engine execution by communicating with child CLI processes over structured pipes (`stdin`/`stdout`), keeping the UI responsive under heavy token streaming and isolating subprocess lifecycles from the terminal.

- **Primary Engine (`agy`)**: Supports persistent bidirectional `agy acp --stdio` JSON-RPC 2.0 (`AcpEngine`) including multimodal image attachments.
- **Secondary Engine (`opencode`)**: Supports per-turn execution via `opencode run --format json` (`OpenCodeEngine`), dynamic runtime model discovery (`opencode models`), and unified `/model`, `/quota`, and `/resume` workflows.
- **Verification**: Validated across 8 hermetic integration domains (`tests/suite.rs`).

---

## 2. Core Architectural Invariants

1. **$O(1)$ Two-Level Render Cache**: Consolidated turns are stored as immutable AST blocks (`MessageBlock`) in L1, while L2 caches width-wrapped visual lines indexed by `(width, revision)`, recalculating layout only on terminal resize or block collapse/expand.
2. **Non-Blocking 60 FPS Event Loop**: The `tokio::select!` UI loop in `src/ui/mod.rs` performs zero synchronous disk I/O, SQLite queries, or subprocess scans; clipboard, history, file search, and quota fetches run off-thread.
3. **$O(1)$ Multi-Session `TabState`**: Every session encapsulates its state in `TabState`. `App` accesses the active tab via index and explicit `active_tab()` / `active_tab_mut()` accessors without memory swaps or `Deref`, routing active and background streams through `TabState::apply_stream_event`.
4. **POSIX Subprocess Isolation**: Child engines spawn in dedicated process groups (`setpgid(0, 0)`) with `PR_SET_PDEATHSIG(libc::SIGTERM)` and terminate through ordered `killpg` escalation (`SIGINT` -> `SIGTERM` -> `SIGKILL`).
5. **Deterministic Terminal Ergonomics**: Sticky scroll viewport, collapsed multi-line paste pills (`> 5` lines), atomic `@file` / `/command` / `[Image #N]` extmarks, and double-`Esc` active-turn interruption (`1500 ms` confirmation window).

---

## 3. Technology Stack (Rust)

| Layer | Crate / Library | Technical Role |
| :--- | :--- | :--- |
| **Presentation & TUI** | `ratatui` + `crossterm` | Immediate-mode double-buffered rendering, TrueColor, and raw-mode input events. |
| **Async Runtime & IPC** | `tokio` + `tokio-util` | Subprocess orchestration, MPSC channels, and 16 MB `LinesCodec` NDJSON framing. |
| **Serialization** | `serde` + `serde_json` | Typed deserialization for `stream-json` and JSON-RPC 2.0 ACP payloads. |
| **Prompt Editor** | `ropey` + Extmark Table | B-Tree text buffer supporting atomic mentions, media pills, and paste folding. |
| **Markdown Parsing** | `pulldown-cmark` | Incremental CommonMark streaming parser producing modular `MessageBlock` nodes. |
| **Syntax Highlighting** | `syntect` | Incremental line-by-line highlighting with saved parse/highlight checkpoints. |
| **Local Persistence** | `rusqlite` (WAL) | Embedded SQLite store for prompt history, unified session index, and telemetry. |
| **Clipboard** | `arboard` + OSC 52 | Native text and RGBA-to-PNG clipboard capture plus OSC 52 remote fallback. |
| **Process Control** | `libc` | POSIX process group leadership (`setpgid`/`killpg`) and parent-death signaling. |
| **Buffers & Streams** | `bytes` + `futures-util` | Zero-overhead framing buffers and async stream combinators. |

---

## 4. Quickstart & CLI

```bash
# Build release binary
cargo build --release

# Run full integration suite across 8 domains
cargo test --quiet

# Launch interactive TUI
cargo run --release

# Select model, effort, and mode, or override engine binaries
cargo run --release -- --model gemini-4-neon --effort high --mode plan
cargo run --release -- --agy-bin /path/to/agy --opencode-bin /path/to/opencode

# Resume an existing conversation or run headless
cargo run --release -- --conversation <ID>
cargo run --release -- --headless -p "Summarize the repository architecture"
```

---

## 5. Navigation

- **[[Frontal-Architecture]]**: System topology diagram, multi-engine adapters (`AcpEngine`, `OpenCodeEngine`), module layers, Atlas Crimson theme, and test domain matrix.
- **[ARCHITECTURE.md](https://github.com/julioCoronetti/frontal/blob/main/ARCHITECTURE.md)**: Canonical layer contract, runtime invariants, ADRs, and 10-release structural audit protocol.
- **[GitHub Project Board #8](https://github.com/users/julioCoronetti/projects/8)**: Live backlog and milestone tracking.
