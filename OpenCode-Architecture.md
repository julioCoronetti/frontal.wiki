# Technical Specification: OpenCode General Architecture

Technical specification document covering the architectural design, internal structure, and operational model of **OpenCode** (`github.com/anomalyco/opencode`), obtained via static code analysis and formal domain documentation (`CONTEXT.md`).

---

## 1. System Identification and Metadata

| Attribute | Technical Definition |
| :--- | :--- |
| **Repository** | `https://github.com/anomalyco/opencode` |
| **License** | MIT |
| **Package Manager / Runtime** | Bun (`bun@1.3.14`) under Turborepo (`turbo@2.10.2`) |
| **Base Language** | TypeScript 5.8+ (compilation and typechecking via `tsgo` / `@typescript/native-preview`) |
| **Operational Paradigm** | Functional Effect-Oriented Programming with **Effect-TS** (`effect@4.0.0-beta.83`) |
| **Data Layer / ORM** | **Drizzle ORM** (`drizzle-orm@1.0.0-rc.2`) over **SQLite** (`@effect/sql-sqlite-bun`) |
| **TUI Framework** | **OpenTUI** (`@opentui/core`, `@opentui/solid`, `@opentui/keymap`) + **SolidJS** (`solid-js@1.9.10`) |
| **Model Engine (LLM)** | **Vercel AI SDK** (`ai@6.0.168`) extended by proprietary adapters in `@opencode-ai/llm` |
| **Linters & Validation** | Oxlint (`oxlint@1.60.0`), Prettier (`3.6.2`) |

OpenCode is a development agentic harness engineered under strict separation between the execution engine (Core/Server) and interaction surfaces (TUI, CLI, Web, Desktop, IDE Extensions).

---

## 2. Monorepo Topology and Package Breakdown

The source code is organized as a modular monorepo composed of 34 packages in `packages/`, with decoupled responsibilities:

```text
packages/
├── opencode/                  - CLI entry point, process orchestration, and worker thread
├── core/                      - Core agentic engine, context lifecycle, database, and tools
├── tui/                       - Terminal user interface (TUI) in OpenTUI and SolidJS
├── server/                    - Headless HTTP/SSE server based on Effect HTTP
├── client/                    - Typed network clients (Promise and Effect API)
├── protocol/                  - Canonical contract of endpoints, routes, and payloads
├── schema/                    - Structural schemas via Effect Schema (Schema.Struct)
├── llm/                       - LLM provider abstraction, streaming, and prompt caching
├── codemode/                  - Secure execution of isolated code over typed tools
├── effect-drizzle-sqlite/     - Persistence adapter integrating Effect-TS and Drizzle ORM
├── effect-sqlite-node/        - SQLite driver for Node environments
├── plugin/                    - Plugin SDK and extensibility host
├── enterprise/                - Enterprise modules and advanced authentication
├── stats/                     - Usage metrics and telemetry
├── desktop/                   - Desktop application (Tauri/Electron)
├── app/ & web/                - Web visual interface
└── sdks/ & sdk-next/          - Third-party developer consumer SDKs
```

### Detailed Breakdown of Core Packages

#### A. `packages/opencode`
- Acts as the primary binary (`bin/opencode`) and unified CLI via `yargs`.
- Manages process lifecycles, startup flags, thread pooling, and heap snapshots.
- Contains operational subcommands:
  - `$0 [project]` (TuiThreadCommand): Launches the full interactive TUI interface via Worker Thread.
  - `run`: One-off non-interactive execution or minimalist linear mode (`--mini`).
  - `serve`: Launches the persistent headless HTTP/SSE server for remote or IDE access.
  - `attach <url>`: Connects the local TUI interface to a remote server instance.
  - `mcp`: Management and tests of Model Context Protocol servers.
  - `acp`: Agent Client Protocol compliant server.

#### B. `packages/core`
- Core business rules, persistence, authorization, and agentic orchestration.
- Implements the unified context model (`System Context`, `Context Epoch`, `Safe Provider-Turn Boundary`).
- Provides the centralized `ToolRegistry`, with output bounding and truncation.
- Provides `Database.Service` (SQLite WAL + Drizzle) and manages automatic migrations.
- Manages interactive terminal subprocesses (`pty.ts`), worktree isolation, and Git.

#### C. `packages/tui`
- Terminal user interface built with **SolidJS** and **OpenTUI** rendering primitives.
- Uses a reactive JSX component tree (`<box>`, `<text>`, `<input>`) with Flexbox layout for terminal.
- Manages screen routing (`Home`, `Session`), command palette (`CommandPaletteDialog`), session list (`DialogSessionList`), model selection, and streaming with Shiki syntax highlighting (`shiki@4.2.0`).

#### D. `packages/server`
- Headless server implementing the `OpenCodeHttpApi` specification via Effect HTTP and Hono.
- Provides support for both traditional TCP connections (HTTP/REST and SSE) and in-memory transport (`in-memory fetch`) for zero-local-network-socket consumption.
- Provides endpoints for instance control, prompt execution, event streaming, and bidirectional PTY streaming.

#### E. `packages/schema` and `packages/protocol`
- Pure contract layers without heavy database, provider, or execution runtime dependencies.
- `packages/schema`: Defines fundamental data structures via `Schema.Struct` (`Agent`, `Session`, `Message`, `Part`, `Event`, `Permission`, `Pty`).
- `packages/protocol`: Maps endpoints, routes, error codes, and network envelope structures (`Page`, `SessionApi`, `PtyApi`).

#### F. `packages/client`
- Client library generated automatically from the `HttpApi` specification.
- `/` export (root): Pure Promise-based async client (zero Effect dependency), targeted at external consumers.
- `/effect` export: Native Effect-TS client with functional error typing and direct streaming via `Stream`.

---

## 3. Operational Model and Process Architecture

OpenCode adopts a dual-process/thread execution model to isolate the visual rendering layer from the computational load of the AI engine and database operations.

```text
+-----------------------------------------------------------------------+
| MAIN PROCESS (TUI)                                                    |
|                                                                       |
|  [ OpenTUI Engine ] <---> [ SolidJS Reactive Tree ]                   |
|            |                        |                                 |
|            v                        v                                 |
|  [ Terminal Stdout/Stdin ]   [ EventSource / Fetch Adapter ]          |
+-----------------------------------------------------------------------+
                                  |
            Worker IPC RPC        |  client.call("fetch", ...)
          (Worker Message Port)   |  client.on("global.event", ...)
                                  v
+-----------------------------------------------------------------------+
| WORKER THREAD (Backend Worker: packages/opencode/src/cli/tui/worker)  |
|                                                                       |
|  [ Rpc.listen(rpc) ] ---> [ Server.Default().app.fetch() ]            |
|                                     |                                 |
|                  +------------------+------------------+              |
|                  |                                     |              |
|                  v                                     v              |
|         [ Effect-TS Runtime ]                 [ Drizzle SQLite ]      |
|                  |                         (session, event, message)  |
|         +--------+--------+                                           |
|         |                 |                                           |
|         v                 v                                           |
|  [ LLM Adapters ]   [ Tool Registry ]                                 |
|    (AI SDK/gRPC)     (FS, Shell, MCP)                                 |
+-----------------------------------------------------------------------+
```

### A. In-Memory Communication via Worker RPC
1. In the default TUI command (`opencode`), the main process does not open network TCP ports or local UNIX sockets unnecessarily.
2. A `Worker` thread executing `worker.ts` is instantiated.
3. A typed async RPC channel is established (`Rpc.client<typeof rpc>(worker)`).
4. The TUI's HTTP client connects to the pseudo-internal address `http://opencode.internal`:
   - Each HTTP call (`fetch`) is serialized by the `createWorkerFetch` adapter and forwarded via `client.call("fetch", ...)`.
   - In the worker, the request is dispatched directly to the Hono/Effect instance: `Server.Default().app.fetch(request)`.
   - The SSE global event stream is dispatched via RPC through the `global.event` event.

### B. Network Server Mode (`--port` / `--hostname`)
1. When network parameters are supplied, the worker initializes a real HTTP listener via `Server.listen(opts)`.
2. The network layer requires basic or token authentication through the `Authorization` header validated by `ServerAuth`.
3. Allows physical decoupling where the TUI runs on a local machine or terminal while the execution engine operates remotely via `opencode attach <url>`.

### C. CLI Operational Modes

| Mode | Command | Operational Mechanics |
| :--- | :--- | :--- |
| **Full TUI** | `opencode [project]` | Launches the rich OpenTUI interface and isolates the engine in a Worker Thread. |
| **Mini TUI** | `opencode --mini` | Direct linear terminal interface with a fixed split-footer, without full-screen switching (*no alt-screen*). |
| **Headless Run** | `opencode run "prompt"` | One-off non-interactive execution. Executes the requested task, streams deltas to stdout, and exits after the turn. |
| **Headless Server** | `opencode serve` | Continuous background HTTP/SSE server for remote connections, extensions, and integrations. |
| **Attach** | `opencode attach <url>` | Connects a local TUI to a running remote instance. |
| **Agent Client Protocol** | `opencode acp` | Runs the harness as a standardized ACP server. |

---

## 4. The Effect-TS Runtime

OpenCode utilizes **Effect-TS** (`effect@4.0.0-beta.83`) as the architectural backbone across all backend, server, and orchestration layers.

### Runtime Principles in OpenCode
1. **Strict Effect Typing**: All async and fallible operations return `Effect<Success, Error, Requirements>`, guaranteeing explicit handling of all error causes without uncaught `throw` exceptions.
2. **Functional Dependency Injection**: Core components are declared as `Context.Service` classes (e.g., `Database.Service`, `Config.Service`, `LLM.Service`, `ToolRegistry.Service`), deterministically composed via `Layer`.
3. **Deterministic Lifecycle Management (`Scope`)**:
   - Resources such as SQLite connections, workers, child PTY processes, and HTTP streams are allocated within a `Scope.Scope`.
   - Scope termination tears down and cleans up all subordinate resources atomically, eliminating orphan process leaks.
4. **Structured Concurrency**: Use of lightweight *Fibers* for background jobs, cooperative cancellation via `Deferred` and `Latch`.

---

## 5. Context Management and Session Lifecycle (`CONTEXT.md`)

OpenCode implements a rigorous context assembly and turn management specification named **Session Runtime**.

### Canonical Domain Concepts

| Concept | Technical Definition |
| :--- | :--- |
| **System Context** | The structured collection of contextual facts presented to the model as initial instructions and chronological updates. |
| **Session History** | The chronological conversation projected for a provider turn after applying compaction cuts and the active context epoch. |
| **Context Source** | A typed and independently observed data source (e.g., rules in `AGENTS.md`, system date/time, Git status, active skills). Each source has a stable key, JSON codec, and pure renderers. |
| **Baseline System Context** | The complete context text rendered at the start of a context epoch (`Context Epoch`), durably preserved as an immutable prefix for **Prompt Caching** at the provider. |
| **Context Epoch** | The interval during which a baseline remains valid and immutable. Concludes only after compaction, directory change, or an incompatible baseline break. |
| **Context Snapshot** | Hidden model JSON state used to compare each `Context Source` against the value admitted in the last turn and detect divergence. |
| **Safe Provider-Turn Boundary** | Point immediately preceding the model invocation where contextual changes are admitted deterministically. |
| **Admitted Prompt** | A user prompt accepted into the session inbox, but not yet added to the model's visible history. |
| **Prompt Promotion** | Atomic transition that consumes a pending input and appends the user message to the session history (`Session History`). |
| **Mid-Conversation System Message** | Durable system message injected into chronological history notifying the model of state changes in a `Context Source` modified during the session. |
| **Session Drain** | Local execution span that drains eligible prompts and executes turns until the session becomes idle. |

### Context and Execution Invariants
1. **Lazy Admission**: Modified context sources never wake idle sessions. Divergence checks occur strictly at the safe provider-turn boundary (`Safe Provider-Turn Boundary`).
2. **Baseline Immutability**: The `Baseline System Context` is never recalculated dynamically within the same context epoch, ensuring maximum prefix cache reuse at the LLM provider.
3. **Input Error Isolation**: If initial context preparation fails, input promotion is suspended, keeping the user prompt in the pending state without corrupting session history.

---

## 6. Data Persistence and Relational Schema (SQLite)

Unlike `agy`, which utilizes JSON files on disk and a lightweight database for summaries, OpenCode uses a relational **SQLite** database with WAL as the primary source of truth for the entire session, structured via **Drizzle ORM**.

### Core Schema Tables

```text
+--------------------------------------------------------------------------+
| OPENCODE RELATIONAL SCHEMA (SQLite & CQRS-lite)                          |
|                                                                          |
|  +------------------+        +------------------+        +-------------+ |
|  |     project      |------->|    workspace     |------->|   session   | |
|  | (id, worktree,   | 1:N    | (id, type, name, | 1:N    | (id, title, | |
|  |  vcs, sandboxes) |        |  directory, etc) |        |  slug, cost)| |
|  +------------------+        +------------------+        +------+------+ |
|                                                                 |        |
|                                                                 | 1:N    |
|        +--------------------------------------------------------+        |
|        |                     |                    |                      |
|        v                     v                    v                      |
|  +-------------+     +---------------+    +------------------------+     |
|  |   message   |     | session_input |    |  session_context_epoch |     |
|  | (id, data,  |     | (id, prompt,  |    | (session_id, baseline, |     |
|  |  created_at)|     |  delivery,    |    |  snapshot, seq)        |     |
|  +------+------+     |  promoted_seq)|    +------------------------+     |
|         |            +---------------+                                   |
|         | 1:N                                                            |
|         v                                                                |
|  +-------------+     +-----------------------+    +--------------------+ |
|  |    part     |     |    session_message    |    |   event_sequence   | |
|  | (id, data,  |     | (id, session_id, type,|    | (aggregate_id, seq,| |
|  |  message_id)|     |  seq, data: JSON)     |    |  owner_id)         | |
|  +-------------+     +-----------------------+    +---------+----------+ |
|                                                             |            |
|                                                             | 1:N        |
|                                                             v            |
|                                                   +--------------------+ |
|                                                   |       event        | |
|                                                   | (id, aggregate_id, | |
|                                                   |  seq, type, data)  | |
|                                                   +--------------------+ |
+--------------------------------------------------------------------------+
```

1. **`session`**: Stores session metadata, associated project, working directory, consumed tokens, and accumulated monetary costs.
2. **`session_input`**: Input queue of pending and recorded prompts.
3. **`session_context_epoch`**: Tracks the active context baseline and associated snapshot for cache control.
4. **Dual Relational Model (CQRS-lite)**:
   - **History V1 (`message` and `part`)**: The `part` table references `message.id` via cascading foreign key, decomposing messages into individual parts (`TextPart`, `ToolPart`, `ReasoningPart`, `FilePart`).
   - **History V2 (`session_message`)**: Stores the consolidated message with its sequence number (`seq`) and full payload serialized as typed JSON in the `data` column. Has no foreign key to `part`.
   - **Projection Engine (`projector.ts`)**: As raw events occur, the projector updates projection tables (`session_message`, `session`). Read queries (API and TUI) execute directly on these projected tables, bypassing costly event replays.
5. **`event_sequence` and `event`**: Strict Event Sourcing architecture. All generated events carry monotonic sequential identifiers (`seq`), enabling gapless replication and safe reconnection via SSE using the `after` cursor.

---

## 7. Tool System and Output Bounding

OpenCode provides a native catalog of tools executed locally by `ToolRegistry`:

| Tool | Technical Purpose |
| :--- | :--- |
| `read` | File reading with offset and line limits. |
| `write` | Complete file creation and writing. |
| `edit` | Exact contiguous text block replacement. |
| `apply_patch` | Applying unified diffs to the repository. |
| `shell` | Asynchronous terminal command execution with buffer capture. |
| `glob` / `grep` | Structured file search by pattern and regex. |
| `lsp` | Direct Language Server Protocol integration (definitions, references, diagnostics). |
| `task` | Invoking and delegating subtasks to concurrent subagents. |
| `skill` | Dynamic discovery and execution of registered skills. |
| `question` | Displaying interactive questions to the user. |
| `plan_enter` / `plan_exit` | Structured planning mode transitions. |
| `webfetch` / `websearch` | Web content retrieval and scraping. |
| `code-mode` (`execute`) | Sandboxed TypeScript interpreter (`@opencode-ai/codemode`) to chain multiple MCP tools in a single local script under execution time and call limits. |

### Truncation Policy and Managed Tool Output Files
- To prevent uncontrolled context window exhaustion, excessive text outputs are intercepted by `Truncate.Service` (`packages/opencode/src/tool/truncate.ts`).
- Default limits: `maxLines = 2000` lines or `maxBytes = 50 * 1024` (50 KB UTF-8).
- **Unilateral Truncation**: Truncation operates with an explicit direction (`direction: "head" | "tail"`, default `"head"`). If limits are exceeded, it strictly preserves the head (or tail), discarding the remainder and appending the count of omitted lines/bytes.
- **Delegation to Explore Subagent**: Truncation injects an explicit model instruction into the tool output: if the `task` tool is available, the model is directed to dispatch the `explore` subagent to query the managed file using `grep` and paginated `read` with offset/limit, avoiding primary context exhaustion.
- **Managed Tool Output File**: The discarded full content is saved to disk under a managed temporary directory (`tool_<id>`), with automatic expiration after 7 days.

---

## 8. Security Model, Policies, and Agents

Action execution in OpenCode is strictly governed by a rule-based authorization engine (`PermissionV1.Ruleset`):

### Granular Policies
- Each tool and resource can be assigned one of three policy levels:
  - `allow`: Automatic, autonomous execution.
  - `ask`: Execution paused to request explicit user confirmation.
  - `deny`: Immediate operation block with refusal notice returned to the model.

### Default Defensive Rules
1. **Secret Protection**: Reading `.env` or related secret files is intercepted as `ask`.
2. **Scope Isolation**: Access to directories outside the project worktree is intercepted as `ask`.
3. **Doom Loop Protection**: If the model attempts to execute the same tool repeatedly with consecutive failures (default threshold = 3), execution is paused for explicit user confirmation.

### Native Agent Profiles

| Agent | Type | Access Profile and Permissions |
| :--- | :--- | :--- |
| `build` | Primary (Default) | Full execution with editing, writing, and terminal tools enabled per general permissions. |
| `plan` | Primary | Architectural analysis mode. All code editing tools are disabled (`deny`); writing restricted to `.opencode/plans/*.md`. |
| `general` | Subagent | Utility agent for concurrent tasks and research delegated by the primary agent via the `task` tool. |
| `explore` | Subagent | Read-only agent for rapid repository exploration and documentation lookup. |

### PTY Transport Security (Anti-Hijacking WebSockets)
To mitigate terminal hijacking risks (Cross-Site WebSocket Hijacking):
1. **Handshake via Temporary Ticket**: TUI or web clients do not connect directly to the PTY socket. They require a prior authenticated call: `POST /api/pty/:ptyID/connect-token`.
2. **Strict Origin and Token Validation**: The WebSocket upgrade route (`GET /pty/:ptyID/connect?ticket=...`) verifies the in-memory ticket and the internal `x-opencode-ticket` header, rejecting uncredentialed requests or invalid CORS origins.

### Extensibility Lifecycle and Plugin Hooks (`@opencode-ai/plugin`)
OpenCode exposes a programmatic interception lifecycle via the `Hooks` interface:
- `"chat.params"`: Dynamic modification of LLM parameters (`temperature`, `topP`, `topK`, `maxOutputTokens`) prior to turn dispatch.
- `"chat.headers"`: Injection of custom HTTP headers for model provider requests.
- `"permission.ask"`: Programmatic interception and resolution of tool authorization requests.
- `"shell.env"`: Injection of custom environment variables into terminal subprocesses spawned by the `shell` tool or PTY.
- `"experimental.session.compacting"`: Injection of domain-specific context before LLM history compaction begins.
- `"experimental.compaction.autocontinue"`: Enabling or suppressing the synthetic user continuation message following successful compaction.
- `"tool.definition"`: Dynamic rewriting of tool descriptions and parameter schemas exposed to the model.

### Multi-Transport MCP Architecture and OAuth Flow
The Model Context Protocol subsystem (`packages/opencode/src/mcp`) supports multiple communication transports:
1. `StdioClientTransport`: Communication with local binaries via `stdin`/`stdout`.
2. `SSEClientTransport`: Connection to remote MCP servers via Server-Sent Events.
3. `StreamableHTTPClientTransport`: Low-latency streaming HTTP transport.
4. **Embedded OAuth Callback Server**: OpenCode initializes an embedded HTTP listener (`/mcp/oauth/callback`) on a configurable port to receive authorization redirects from remote MCP tools, automatically capturing access and refresh tokens.

---

## 9. Direct Comparative Analysis: OpenCode vs Agy

| Technical Dimension | Antigravity CLI (`agy`) | OpenCode |
| :--- | :--- | :--- |
| **Language / Stack** | Go (single compiled ELF binary) | TypeScript on Bun (Node-compatible) |
| **Overall Architecture** | Monolith in Go with internal gRPC | Modular monorepo (Turborepo) with Effect-TS |
| **Harness Model** | Subprocess emitting NDJSON via pipes | Full HTTP/SSE server (network or in-memory) |
| **User Interface** | Bubble Tea v2 (Elm Architecture / TEA) | OpenTUI + SolidJS (fine-grained reactivity, JSX, Flexbox) |
| **Communication Protocol** | NDJSON over `stdin`/`stdout` (`stream-json`) | Typed REST / SSE (`HttpApi` with Effect schemas) |
| **Process Management** | Single Process with POSIX Process Group | Dual-Process (Main TUI + Worker Thread via RPC) |
| **Database** | SQLite WAL for summaries (`conversation_summaries.db`) | SQLite WAL with Drizzle ORM as full primary storage |
| **Context Management** | On-demand assembly with `promptcacheorder` | `System Context`, `Context Epoch`, and `Mid-Conversation Messages` |
| **Extensibility** | Local skills and declarative rules | JavaScript/TypeScript plugins, MCP, and extensible SDK |
| **Security** | Internal Policy Guardian with risk assessment | Declarative granular ruleset (`allow` / `ask` / `deny`) |

---

## 10. Technical Implications for Frontal in Rust

The analysis of OpenCode's architecture provides vital architectural guidance for the implementation of `frontal`:

1. **Strict Separation of Concerns**:
   - Maintain the protocol parsing core (`stream-json`) and subprocess orchestration completely decoupled from the terminal presentation engine.
2. **Reactivity and State Machine**:
   - Utilizing an explicit state machine for session lifecycle and events with strict sequencing (`seq`) prevents rendering inconsistencies during complex streaming turns.
3. **Child Process Resilience**:
   - Both OpenCode and `agy` treat child processes with extreme care (encapsulation in workers or POSIX `setpgid` process groups). `frontal` must adopt async management via `tokio::process` with clean process termination upon interrupt signals.
4. **Context Cache Isolation**:
   - Preserving immutable prompt prefixes minimizes token costs and drastically accelerates model responses across extended sessions.
