# Multi-Harness Architecture: FrontalEngine, Agy, and OpenCode

Official technical specification for multi-harness agentic execution in Frontal, establishing universal TUI decoupling and strict isolation between the primary Antigravity (`agy`) engine and auxiliary engines (`opencode`).

---

## 1. Overview and Engineering Goals

Frontal operates as a high-performance, asynchronous Terminal User Interface (TUI) harness in **Rust**, consuming streaming events over channels (`mpsc::Sender<SessionEnvelope>`). This specification establishes a multi-harness architecture allowing Frontal to drive both `agy` and `opencode` (with support for external providers such as Anthropic Claude, OpenAI, and DeepSeek) without breaking the default Agy execution path.

### Core Invariants
1. **Strict Agy Isolation**: The default `agy` backend path remains 100% untouched and isolated. `BackendKind::Agy` is the default in all configurations and existing test suites.
2. **Visual Decoupling**: The TUI rendering layer (`TabState`, `RenderCache` L1/L2, `pulldown-cmark`, `Viewport`) consumes only the canonical `StreamEvent` enum. No UI component interacts with subprocess binaries directly.
3. **Turn-Level Lifecycle Adaptation**: While `AgyEngine` manages a long-lived persistent process with bidirectional pipes, `OpenCodeEngine` manages per-turn ephemeral process execution (`opencode run --format json --thinking`), treating clean process exits (`code == 0`) as turn completions rather than session terminations.
4. **Mechanical Governance**: Zero comments in code, strict ceiling of 500 lines per `.rs` file, zero Clippy warnings (`-D warnings`), and 150 integration tests passing cleanly.

---

## 2. Component Taxonomy & Naming Conventions

Internal symbols are standardized into universal Frontal abstractions and harness-specific implementations:

| Domain | Symbol | Responsibility |
| :--- | :--- | :--- |
| **Universal Core** | `FrontalEngine` | Dispatch enum in `src/infra/session.rs`: `enum FrontalEngine { Agy(Box<AgyEngine>), OpenCode(Box<OpenCodeEngine>), Replay(FixtureReplayEngine) }`. `pub type SessionEngine = FrontalEngine;` is retained for backward compatibility. |
| **Agy Engine** | `AgyEngine` | Persistent daemon subprocess in `src/infra/engine/mod.rs`. `pub type SubprocessEngine = AgyEngine;` is retained for backward compatibility. |
| **OpenCode Engine** | `OpenCodeEngine` | Per-turn process supervisor in `src/infra/engine/opencode.rs`. |
| **Universal Config** | `BackendKind` | Enum in `src/core/config.rs`: `pub enum BackendKind { #[default] Agy, OpenCode }`. |
| **Agy Protocol** | `AgyStreamParser` | NDJSON decoder for `agy stream-json` in `src/core/protocol/agy.rs`. |
| **OpenCode Protocol** | `OpenCodeStreamParser` | NDJSON translator for `opencode run` in `src/core/protocol/opencode.rs`. |
| **Agy Models** | `AgyModelCatalog` | Gemini model list and fallback catalog in `src/infra/transport.rs`. |
| **OpenCode Models** | `OpenCodeModelCatalog` | Multi-provider model list (DeepSeek, Claude, GPT) in `src/infra/transport.rs`. |

---

## 3. OpenCode Protocol Translator (`OpenCodeStreamParser`)

`opencode run --format json --thinking` outputs one NDJSON object per line on `stdout`.

### Event Mapping to `StreamEvent`:
- `type: "step_start"`: Extracts `sessionID` (`ses_...`) and maps to `StreamEvent::Init` to bootstrap session continuity.
- `type: "text"`: Extracts `part.text` and maps to `StreamEvent::StepUpdate` (`step_type: StepType::AgentResponse`, `text_delta`).
- `type: "reasoning"` (or `"thought"`): Extracts `part.text` and maps to `StreamEvent::StepUpdate` (`step_type: StepType::Thought`, `thought`).
- `type: "tool_use"`: Maps `callID` / `id` to deterministic `step_index: Option<u64>` via 64-bit FNV-1a hash. Maps state to `StepState::Active` / `Done` / `Error`. Emits `StreamEvent::StepUpdate` (`step_type: StepType::Tool`).
- `type: "step_finish"`:
  - If `part.reason == "tool-calls"` (intermediate step in agentic loop): Emits intermediate `StreamEvent::StepUpdate` with token usage. Does **not** terminate the active turn.
  - If `part.reason == "stop" | "length" | "end_turn"` (terminal step): Emits `StreamEvent::Result` with accumulated `TokenUsage`.
- `type: "error"`: Maps to `StreamEvent::Error`.

---

## 4. `OpenCodeEngine` Lifecycle & Process Supervisor

1. **Lazy Spawning**: Subprocess is not spawned on tab creation. Instantiation immediately sends `StreamEvent::Init` with the active conversation ID (if any) to set the tab state to `Ready`.
2. **Turn Execution**: On `send_prompt`:
   - Builds arguments: `["run", "--format", "json", "--thinking", "--model", <model>]`.
   - On Turn 1: Omits `--session`; captures `sessionID` (`ses_...`) from the first stream event.
   - On Turn 2+: Passes `["--session", ses_id]`.
   - Spawns subprocess in dedicated process group (`process_group(0)`) with `PR_SET_PDEATHSIG(libc::SIGTERM)`.
   - Registers PGID in `ACTIVE_CHILD_PGIDS`.
3. **Turn Completion**:
   - Clean process exit (`code == 0`) terminates the turn and synthesizes `StreamEvent::Result` if not emitted during streaming.
   - Does **not** emit `EngineEvent::ProcessExited` on normal completion, keeping the session `Ready`.
   - `EngineEvent::ProcessExited` is only emitted on non-zero crashes or explicit `shutdown()`.
4. **Interruption & Teardown**:
   - `interrupt()`: Sends `libc::killpg(pgid, libc::SIGINT)`.
   - `shutdown()`: Escalates `SIGTERM` -> `SIGKILL` via `killpg` and unregisters the PGID.

---

## 5. UI Integration & Modals

1. **Modal `/model` (`ModelEffortModal`)**:
   - Header harness selector bar: `[ 1: Antigravity (Google) ]  [ 2: OpenCode (DeepSeek/Multi-Provider) ]` (toggled via `Ctrl+H` / `F2`).
   - Dynamic catalog swap between `AgyModelCatalog` and `OpenCodeModelCatalog`.
   - DeepSeek models supported out-of-the-box: `opencode/deepseek-v4.1-flash-free`, `deepseek/deepseek-chat`, `deepseek/deepseek-reasoner`.
   - Effort mapped to reasoning flag (`Thinking (Enabled)` vs `Standard`).
2. **Modal `/quota` (`UsageModal`)**:
   - Inferred from active tab `backend`:
     - `BackendKind::Agy`: Runs OAuth quota check for Google/Gemini.
     - `BackendKind::OpenCode`: Renders local token telemetry (context window capacity, prompt cache efficiency, accumulated tokens).
3. **Session Reconfiguration**:
   - Switching backends on an active tab clears `conversation_id` (`None`) to prevent cross-backend ID collisions.

---

## 6. Implementation Slices (Zero Regression)

- **Slice 1 — Protocol Partitioning & OpenCode Translator**:
  `src/core/protocol/{mod.rs, agy.rs, opencode.rs}` + tests in `tests/domains/protocol_and_cli.rs`.
- **Slice 2 — Config, Transport & Dual Catalogs**:
  `BackendKind` in `src/core/config.rs`, `OpenCodeModelCatalog` & binary resolvers in `src/infra/transport.rs`.
- **Slice 3 — Engine & Session Dispatch**:
  `AgyEngine` & `OpenCodeEngine` in `src/infra/engine/`, `FrontalEngine` in `src/infra/session.rs`, mock tests in `tests/domains/engine_and_session.rs`.
- **Slice 4 — UI & Modals**:
  `TabState` backend tracking in `src/ui/tab.rs`, `/model` harness switcher in `src/ui/modal/model_effort/`, `/quota` contextual dispatch in `src/ui/modal/usage/` and `src/ui/app/`.
