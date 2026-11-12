# Multi-Harness Architecture: FrontalEngine, Agy, and OpenCode

Official technical specification for multi-harness agentic execution in Frontal, establishing universal TUI decoupling and strict isolation between the primary Antigravity (`agy`) engine and auxiliary engines (`opencode`).

---

## 1. Overview and Engineering Goals

Frontal operates as a high-performance, asynchronous Terminal User Interface (TUI) harness in **Rust**, consuming streaming events over channels (`mpsc::Sender<SessionEnvelope>`). This specification establishes a multi-harness architecture allowing Frontal to drive both `agy` and `opencode` (with support for external providers such as Anthropic Claude, OpenAI, and DeepSeek) without breaking the default Agy execution path.

### Core Invariants
1. **Strict Agy Isolation**: The default `agy` backend path remains 100% untouched and isolated. `BackendKind::Agy` is the default in all configurations and existing test suites.
2. **Visual Decoupling**: The TUI rendering layer (`TabState`, `RenderCache` L1/L2, `pulldown-cmark`, `Viewport`) consumes only the canonical `StreamEvent` enum. No UI component interacts with subprocess binaries directly.
3. **Turn-Level Lifecycle Adaptation**: While `AgyEngine` manages a long-lived persistent process with bidirectional pipes, `OpenCodeEngine` manages per-turn ephemeral process execution (`opencode run --format json --thinking`), treating clean process exits (`code == 0`) as turn completions rather than session terminations.
4. **Mechanical Governance**: Zero comments in code, strict ceiling of 500 lines per `.rs` file, zero Clippy warnings (`-D warnings`), and 175 integration tests passing cleanly.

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
| **Agy Models** | `EngineConfig::default_fallback_models` | Gemini fallback list in `src/infra/transport/mod.rs`, unchanged. |
| **OpenCode Models** | `parse_opencode_models_output` / `fetch_opencode_models` | Runtime discovery via `opencode models` plus ANSI-tolerant parser in `src/infra/transport/opencode.rs`. No hand-maintained model list. |

---

## 3. OpenCode Protocol Translator (`OpenCodeStreamParser`)

`opencode run --format json --thinking` outputs one NDJSON object per line on `stdout`.

### Event Mapping to `StreamEvent`:
- `type: "step_start"`: Extracts `sessionID` (`ses_...`) and maps to `StreamEvent::Init` to bootstrap session continuity. The session ID is also read from any event carrying `sessionID` or `part.sessionID`.
- `type: "text"`: Extracts `part.text` and maps to `StreamEvent::StepUpdate` (`step_type: StepType::AgentResponse`, `text_delta`).
- `type: "reasoning"` (or `"thought"`): Extracts `part.text` and maps to `StreamEvent::StepUpdate` (`step_type: StepType::Thought`, `thought`).
- `type: "tool_use"`: Maps non-empty `callID` / `id` to deterministic `step_index: Option<u64>` via 64-bit FNV-1a hash; empty or missing identifiers yield `None` so the render cache correlates by active tool name. Maps state to `StepState::Active` / `Done` / `Error`. Emits `StreamEvent::StepUpdate` (`step_type: StepType::Tool`).
- `type: "step_finish"`: The parser is stateless and always emits `StreamEvent::StepUpdate` carrying that step's `TokenUsage`. Cross-step accumulation belongs to `OpenCodeEngine`, which sums each step and emits the terminal `StreamEvent::Result` with the turn total. The parser never synthesizes `Result`.
- `type: "error"`: Maps to `StreamEvent::Error`.

---

## 4. `OpenCodeEngine` Lifecycle & Process Supervisor

1. **Lazy Spawning**: Subprocess is not spawned on tab creation. Instantiation immediately sends `StreamEvent::Init` with the active conversation ID (if any) to set the tab state to `Ready`.
2. **Turn Execution**: On `send_prompt`:
   - Builds arguments: `["run", "--format", "json", "--thinking", "--auto", "--model", "<provider>/<model>#<variant>", "--", "<prompt>"]`.
   - `--thinking` only requests reasoning blocks; effort is the `#variant` suffix (`Low -> low`, `Medium -> high`, `High -> max`). Pre-suffixed models pass verbatim.
   - `--auto` prevents non-interactive permission blocking.
   - On Turn 1: Omits `--session`; captures `sessionID` (`ses_...`) from any event that carries it.
   - On Turn 2+: Passes `["--session", ses_id]`.
   - Spawns with `stdin` set to `Stdio::null()`, in a dedicated process group (`process_group(0)`) with `PR_SET_PDEATHSIG(libc::SIGTERM)`.
   - The child is owned by the per-turn supervisor task; the engine stores only the PGID in an atomic cell and registers it in `ACTIVE_CHILD_PGIDS`, unregistering on reap.
3. **Turn Completion**:
   - Process exit always yields exactly one terminal `StreamEvent::Result`: success on exit `0`, error with the `stderr` tail otherwise.
   - Does **not** emit `EngineEvent::ProcessExited` on completion or failure, keeping the session `Ready`.
   - `EngineEvent::ProcessExited` is only emitted by explicit `shutdown()`.
4. **Interruption & Teardown**:
   - `interrupt()`: Sends `libc::killpg(pgid, libc::SIGINT)`.
   - `shutdown()`: Escalates `SIGTERM` -> `SIGKILL` via `killpg` and unregisters the PGID.

---

## 5. UI Integration & Modals

1. **Modal `/model` (`ModelEffortModal`)**:
   - Opens on a unified provider list: `antigravity` (Agy) plus every OpenCode provider derived from the discovered catalog, each with its model count.
   - `Enter` activates the provider and scopes the model list; `Esc` on the model level returns to providers; `Esc` on providers closes the modal.
   - Typing performs a global search across both catalogs and shows the provider right-aligned on each result; the provider column is omitted inside a provider scope.
   - Effort maps to the `#variant` suffix for OpenCode and to `--effort` for Agy; the effort slider is hidden on the provider level.
   - Display names are prettified (`Antigravity`, `OpenCode Go`, `DeepSeek V4.1 Flash`) while identifiers remain lowercase slugs (`agy`, `opencode-go`, `opencode-go/deepseek-v4.1-flash`).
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
  `BackendKind` in `src/core/config.rs`, discovery and binary resolvers in `src/infra/transport/{mod.rs, opencode.rs}`.
- **Slice 3 — Engine & Session Dispatch**:
  `AgyEngine` & `OpenCodeEngine` in `src/infra/engine/`, `FrontalEngine` in `src/infra/session.rs`, mock tests in `tests/domains/engine_and_session/`.
- **Slice 4 — UI & Modals**:
  `TabState` backend tracking in `src/ui/tab.rs`, `/model` harness switcher in `src/ui/modal/model_effort/`, `/quota` contextual dispatch in `src/ui/modal/usage/` and `src/ui/app/`.

---

## 7. History and Resume (`/resume`)

- **Persistence**: at the end of each turn, consolidated blocks (`user`, `assistant`, `thought`, `tool`) are written to the `messages` table in `history.db`, with a per-tab watermark to avoid duplication.
- **Hydration**: `hydrate_conversation` first tries the Agy transcript (`~/.gemini/antigravity-cli/brain/<id>/...`) and falls back to rebuilding the `RenderCache` from the Frontal store, covering OpenCode `ses_...` sessions without depending on third-party private formats.
- **Backend on resume**: the `conversation_id` defines the engine (`ses_` → OpenCode, UUID → Agy); a foreign session switches the backend instead of being discarded, while model-only flows still clear incompatible ids.
- **Title**: queries the Agy summary and falls back to the Frontal `sessions` table.
- **Limit**: conversations started before persistence existed have no local transcript and only reopen when an Agy transcript is available.
