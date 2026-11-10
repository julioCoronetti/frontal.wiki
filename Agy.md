# Technical Specifications: Antigravity CLI (`agy`)

Central aggregator page for technical specifications, reverse engineering, and architecture of the `agy` binary (`/home/julio_regino/.local/bin/agy`).

`agy` is an agentic harness compiled in **Go** (`v1.3.1`) that combines an autonomous engine executing local tools and remote language model invocations with a terminal user interface built on **Bubble Tea v2**.

---

## 1. Structure and Specification Breakdown

The detailed documentation for `agy` is partitioned into 3 specialized technical subpages:

| Subpage | Primary Scope | Covered Topics |
| :--- | :--- | :--- |
| **[[Agy-Architecture]]** | **General Architecture & Protocol** | Identification of the ELF Go binary, the 3 operating modes (Interactive, Headless `stream-json`, and Batch), specification of NDJSON payloads on `stdin` and `stdout` (`init`, `step_update`, `result`), Process Group leadership (`setpgid`), and cancellation via POSIX signals (`killpg`). |
| **[[Agy-Backend]]** | **Execution Engine (Cortex)** | Turn lifecycle (*the agentic loop*), context assembly (`promptcacheorder`), gRPC invocation via `JetskiRemoteAgentProxyService`, local tool execution (terminal sandbox, filesystem, CDP web, subagents, and MCP), security via *Policy Guardian*, and SQLite database (`conversation_summaries.db`). |
| **[[Agy-UI]]** | **Terminal User Interface (TUI)** | Complete catalog of 48 Bubble Tea visual models (`RootModel`, `ConversationModel`, `PromptModel`, modals), keybinding mapping across scopes (Global, Vim Insert, Vim Normal), `EditArea` editing mechanics (graphemes, atomic ranges `@`), viewport system (`InlineStrategy` vs `AltScreenStrategy`), 8 color schemes (Lip Gloss v2), and modal state machine (`UIPhase`). |

---

## 2. Executive Summary of Architectural Layers

### A. Protocol and Headless Integration
- `agy` decouples its user interface from its core engine through `--input-format stream-json --output-format stream-json`.
- Input (`stdin`) requires NDJSON payloads with the `"event": "user"` discriminator.
- Commands starting with `/` (*slash commands*) are the responsibility of the client layer and are rejected in the input stream.
- Output (`stdout`) streams partial text deltas alongside continuous token telemetry (`input_tokens`, `output_tokens`, `thinking_tokens`, `cache_read_tokens`).
- *See detailed documentation at:* **[[Agy-Architecture]]**

### B. Orchestration and Tools (Backend)
- The backend core is named **Cortex** (`google3/third_party/jetski/cortex`).
- Manages on-disk session history under `~/.gemini/antigravity-cli/` using SQLite with WAL mode for conversation indexing.
- The agentic loop intercepts tool calls, evaluates risk profiles via *Policy Guardian*, executes operations locally, and feeds results back to the language model until turn completion.
- *See detailed documentation at:* **[[Agy-Backend]]**

### C. Presentation and Interaction (TUI Frontend)
- Built on the Elm/TEA paradigm (Bubble Tea v2) with `RootModel` serving as the master orchestrator.
- Provides native support for two viewport modes: continuous terminal stream (`InlineStrategy`) or dedicated fullscreen alternate buffer (`AltScreenStrategy`).
- Implements a robust multiline editor (`EditArea`) with Vim mode support and intelligent autocompletion (`/` for commands and `@` for files/context).
- *See detailed documentation at:* **[[Agy-UI]]**

---

## 3. Detailed Subpages
- [[Agy-Architecture]]: General Architecture and `stream-json` Protocol Specification.
- [[Agy-Backend]]: Cortex Engine Specification, Turn Lifecycle, and Tools.
- [[Agy-UI]]: TUI Technical Dossier, Bubble Tea Models, Keybindings, and Viewports.
