# Technical Specification: OpenCode Backend

Exhaustive technical specification document of the execution engine, agentic turn loop, tool system, relational persistence layer, and model adapters of **OpenCode** (`github.com/anomalyco/opencode`), obtained via static code analysis and formal repository specifications.

---

## 1. Backend Overview and Design Philosophy

The OpenCode backend is completely decoupled from the graphical interface and terminal, running across three distinct topologies:

1. **Worker Thread via In-Memory RPC (`packages/opencode/src/cli/tui/worker.ts`)**: Default topology when running the local interactive TUI (`opencode`). The backend engine operates isolated in a worker thread, communicating with the TUI via RPC over message ports and virtualized in-memory HTTP/SSE requests (`http://opencode.internal`).
2. **Persistent Headless HTTP/SSE Server (`packages/opencode/src/server/server.ts`)**: Initialized via `opencode serve`, providing support for remote TCP connections with authentication headers and streaming via Server-Sent Events (SSE) and WebSockets.
3. **Embedded In-Process Runtime (`@opencode-ai/sdk-next`)**: Direct execution model executing Effect's `HttpRouter` in memory without opening network ports, targeted at automations and programmatic SDKs.

The backend is entirely modeled under **Effect-TS** (`effect@4.0.0-beta.83`). Every subsystem is declared as an injectable service (`Context.Service`), composing layers via `Layer`, executing tasks in structured concurrency through *Fibers*, and releasing resources atomically and deterministically via `Scope.Scope`.

---

## 2. The Agentic Turn Loop (Turn Loop & Prompt Engine)

The core agentic orchestration flow resides in `packages/opencode/src/session/prompt.ts` (`SessionPrompt.run` / `SessionPrompt.loop`) and executes in direct cooperation with `packages/opencode/src/session/processor.ts` (`SessionProcessor.Service`).

### A. Main Loop Algorithm (`while (true)`)

For each model interaction turn, the `SessionPrompt.run` function executes the following deterministic sequence of steps:

1. **Status Transition**: Session state is updated to `busy` via `SessionStatus.set(sessionID, { type: "busy" })`.
2. **History Loading and Filtering**:
   - Active session messages are retrieved via `MessageV2.filterCompactedEffect(sessionID)`, applying cutoff points of previous compactions and pruning irrelevant or obsolete parts.
3. **Continuation Inspection and Stop Criterion**:
   - The latest user message (`lastUser`) and assistant message (`lastAssistant`) are identified via `MessageV2.latest(msgs)`.
   - If the model ended its response (`lastAssistant.finish` is `"stop"`, `"end_turn"`, or similar) **AND** there are no pending tool calls (`hasToolCalls === false`) **AND** the response belongs to the current user prompt, the agentic loop reaches its stop condition and exits via `break`.
4. **Background Tasks on First Step**:
   - On the first execution step (`step === 1`), two async tasks are spawned in independent *Fibers* via `Effect.forkIn(scope)`:
     - Session title generation (`title(...)`).
     - Preliminary summarization and diff calculation (`summary.summarize(...)`).
5. **Queued Internal Task Processing**:
   - Pending tasks are inspected via `tasks.pop()`.
   - If a subtask (`task.type === "subtask"`), it is dispatched to the subtask executor (`handleSubtask`).
   - If a compaction request (`task.type === "compaction"`), the compaction process executes immediately via `compaction.process(...)`.
6. **Preventive Context Overflow Detection**:
   - Cumulative token consumption is checked with `compaction.isOverflow({ tokens, model })`.
   - If the configured threshold is violated, an automatic compaction task is created (`compaction.create({ auto: true })`) and the loop advances to the next cycle without calling the model with blown context.
7. **Agent Resolution and Step Limit Validation**:
   - The agent configured in the message (`lastUser.agent`) is instantiated via `agents.get(agentName)`.
   - The agent's configured maximum step limit (`agent.steps ?? Infinity`) is inspected. If the current step reaches the limit (`step >= maxSteps`), the special `MAX_STEPS_PROMPT` instruction is appended to guide the model toward an immediate textual conclusion without further tool calls.
8. **Dynamic Reminders Application**:
   - Active reminders and pending items are processed and injected into history via `SessionReminders.apply(...)`.
9. **Assistant Message Creation in Database**:
   - A new `SessionV1.Assistant` message is inserted atomically into SQLite with `MessageID.ascending()`, initializing zeroed costs and clean token counters.
10. **Streaming Processor Instantiation**:
    - The `handle` processor is created by calling `processor.create({ assistantMessage, sessionID, model })`.
    - An interrupt routine (`Effect.onInterrupt`) is bound to finalize and record the message should the process be aborted by the user or POSIX signal.
11. **Tool Resolution and Binding**:
    - The toolset permitted for the agent, model, and session permissions is assembled via `SessionTools.resolve(...)`.
    - If formatted output was requested (`lastUser.format.type === "json_schema"`), the special `StructuredOutput` tool is injected dynamically.
12. **System Context Assembly**:
    - Active context sources are queried in parallel:
      - Skills available to the agent: `sys.skills(agent)`.
      - Execution environment and model metadata: `sys.environment(model)`.
      - Static and dynamic project instructions (such as `AGENTS.md`): `instruction.system()`.
      - Connected MCP tool definitions: `sys.mcp(agent, permission)`.
    - All sections are concatenated into a structured list of system instructions (`system`).
13. **Provider Stream Dispatch**:
    - The streaming flow is triggered via `handle.process(...)`.
    - The return evaluates one of three directives:
      - `"continue"`: The turn requested tools or continued generation; the loop repeats for the next step.
      - `"compact"`: Context compaction became mandatory during execution; the loop advances to compact history.
      - `"stop"`: The turn completed, a terminal error occurred, or permission was denied; the loop terminates.

---

## 3. The Streaming Processor (`SessionProcessor`)

Located in `packages/opencode/src/session/processor.ts`, `SessionProcessor` is the state machine that consumes raw streaming events from the LLM (`LLMEvent`), decomposes output into granular parts (`Part`), and persists modifications to the SQLite database.

### A. Event Mapping and Part Decomposition

| Received Event (`StreamEvent`) | Backend Technical Behavior |
| :--- | :--- |
| `reasoning-start` | Initializes an atomic `reasoning` part (`ReasoningPart`) attached to the assistant message with initial timestamp and provider metadata. |
| `reasoning-delta` | Applies the received text delta directly to the in-memory buffer and invokes `session.updatePartDelta` in the database for real-time SSE synchronization. |
| `reasoning-end` | Finalizes the reasoning part, sets the final timestamp, and persists consolidated state. |
| `text-start` | Allocates a new `text` part (`TextPart`) with a monotonic ascending ID (`PartID.ascending()`). |
| `text-delta` | Appends accumulated text and emits an atomic delta update via `session.updatePartDelta`. |
| `text-end` | Triggers the `experimental.text.complete` plugin hook allowing post-generation text transformations, sets the end timestamp, and finalizes the text part. |
| `tool-input-start` / `delta` | Creates or updates a `tool` part (`ToolPart`) in `pending` state, bound to the `callID` returned by the model. |
| `tool-call` | Transitions the tool to `running` state, saving typed input arguments and attaching a `Deferred<void>` for concurrency management. |
| `tool-result` | Receives local execution completion, normalizes images and attachments (`FilePart`), updates part status to `completed`, persists output and metadata, and resolves the tool `Deferred`. |
| `tool-error` | Updates tool state to `error` with a descriptive message. If the error is a permission rejection (`PermissionV1.RejectedError`), signals execution halt (`ctx.blocked = true`). |
| `step-start` | Records repository snapshot prior to command execution via `snapshot.track()`. |
| `step-finish` | Records the step's final snapshot, generates a unified patch if files were modified, and updates session telemetry (`usage.tokens` and `usage.cost`). |

### B. Doom Loop Protection

To prevent models from entering infinite loops executing failing tools repeatedly:
1. Fixed threshold: `DOOM_LOOP_THRESHOLD = 3`.
2. At each `tool-call` event, the processor inspects the last 3 message parts via `MessageV2.parts(messageID)`.
3. If the last 3 calls target the **same tool** with the **exact same JSON parameters**:
   - Execution is frozen immediately.
   - The processor triggers the permission subsystem requesting explicit user confirmation: `permission.ask({ permission: "doom_loop", ... })`.

---

## 4. Tool Execution System and Output Bounding

The native tool catalog is managed by `ToolRegistry` (`packages/opencode/src/tool/registry.ts`) and bound to the session via `SessionTools.resolve` (`packages/opencode/src/session/tools.ts`).

### A. Native Tool Catalog

| Tool | Source File | Operational Responsibility & Behavior |
| :--- | :--- | :--- |
| `read` | `src/tool/read.ts` | File reading with offset pagination and strict line limits for memory protection. |
| `write` | `src/tool/write.ts` | Atomic file creation and writing to disk, creating intermediate directories automatically. |
| `edit` | `src/tool/edit.ts` | Exact replacement of contiguous text blocks in source code, guaranteeing edit target uniqueness. |
| `apply_patch` | `src/tool/apply_patch.ts` | Application of unified diffs to the working repository via Git. |
| `shell` | `src/tool/shell.ts` | Asynchronous command execution in the operating system, with PTY subprocess support, continuous buffer capture, and POSIX signal propagation. |
| `glob` / `grep` | `src/tool/glob.ts`, `grep.ts` | Structured file discovery and text searching across the project, automatically adhering to `.gitignore` rules. |
| `lsp` | `src/tool/lsp.ts` | Integrated Language Server Protocol client querying symbol definitions, references, and diagnostics in real time. |
| `task` | `src/tool/task.ts` | Concurrent subagent orchestrator in foreground (blocking) or background (asynchronous) mode. |
| `skill` | `src/tool/skill.ts` | Dynamic discovery and injection of custom skill bodies stored in the project or user configuration. |
| `question` | `src/tool/question.ts` | Synchronous interactive question forms with predefined options or free-form inputs. |
| `plan` | `src/tool/plan.ts` | Planning mode transitions (`plan_enter` and `plan_exit`), enabling the read-only agent profile. |
| `webfetch` / `websearch` | `src/tool/webfetch.ts`, `websearch.ts` | Secure HTTP web scraping and external search integration. |
| `code-mode` (`execute`) | `src/tool/code-mode.ts` | Sandboxed JavaScript/TypeScript interpreter (`@opencode-ai/codemode`) to orchestrate and chain multiple MCP tools in a single local script under strict time (`timeoutMs`), call count (`maxToolCalls`), and output byte (`maxOutputBytes`) limits. |

### B. Output Bounding and Managed Tool Output Files (`truncate.ts`)

To ensure terminal command outputs or large file reads do not exhaust the LLM's context window:

1. **Standard Bounding Limits**:
   - Line limit: `MAX_LINES = 2000`.
   - Byte limit: `MAX_BYTES = 50 * 1024` (50 KB UTF-8).
2. **Unilateral Truncation Strategy**:
   - If tool text exceeds either limit, `Truncate.Service` intercepts the result.
   - Applies strict unilateral truncation per configured direction (`direction: "head" | "tail"`, default `"head"`).
   - If `"head"`, preserves initial lines up to the limit and discards the remainder, appending: `\n\n...<removed> <bytes|lines> truncated...\n\n<hint>`.
3. **Intelligent Delegation to Explore Subagent**:
   - Truncation injects an explicit contextual directive into the prompt:
     - If the agent has the `task` tool, directs dispatch of the `explore` subagent to query the managed file using `grep` and paginated `read` with offset/limit, warning: *"Do NOT read the full file yourself - delegate to save context."*.
     - Otherwise, instructs the primary agent to use `grep` or `read` with offset/limit.
4. **Managed Tool Output File Persistence**:
   - The full, uncompressed discarded text content is written to disk in the managed temporary directory (`TRUNCATION_DIR`) under the unique name `tool_<id>`.
   - Temporary files follow a periodic cleanup policy expiring after 7 days (`RETENTION = Duration.days(7)`).

### C. Concurrent Subagents (`task.ts`)

The `task` tool provides robust multi-agent execution:
1. Creates a child session in the SQLite database linked via the `parent_id` field.
2. **Foreground Mode (Default)**: Parent agent execution is suspended until the child session completes all its turns. Consolidated output is wrapped in XML tags: `<task id="..." state="completed"><task_result>...</task_result></task>`.
3. **Background Mode (`background: true`)**: Child session is dispatched to `BackgroundJob.Service` and executes asynchronously. The parent agent is notified automatically upon completion.
4. **Policy Inheritance**: The subagent inherits a restrictive set of permissions derived from the parent agent via `deriveSubagentSessionPermission(...)`.

---

## 5. Repository Snapshot System and Rollback (Undo / Redo)

OpenCode provides a native code rollback mechanism without relying on destructive commits in the user's workspace (`packages/opencode/src/snapshot/index.ts` and `packages/opencode/src/session/revert.ts`).

### A. Shadow Git Directory
- For each project and worktree, OpenCode creates an isolated Git repository in:
  `~/.local/share/opencode/snapshot/<project_id>/<worktree_hash>`
- **Git Alternates (Zero Object Duplication)**:
  - The shadow repository writes `objects/info/alternates` pointing to `.git/objects` of the original repository, referencing existing blobs without duplicating disk storage.
- **Pure Git Plumbing (Zero Commits)**:
  - No commits are created and no branch references are moved (`HEAD`, `refs/heads/*`).
  - At each step start (`step-start`), state is captured via `snap.track()`, executing `git write-tree` to obtain the SHA-1 tree hash.
  - To compute turn diffs (`snap.patch()`), executes `git diff --cached --no-ext-diff <hash> -- .`.
- **Large File Filtering**:
  - Files larger than 2 MB (`limit = 2 * 1024 * 1024`) are automatically ignored and excluded from snapshots to avoid I/O overhead.

### B. Rollback Mechanics (`SessionRevert`)
- **Rollback Operation (`revert`)**:
  1. User or agent requests rollback specifying target `sessionID` and `messageID` (or `partID`).
  2. `SessionRevert` verifies that the session is idle (`assertNotBusy`).
  3. Retrieves the recorded snapshot and executes atomic restoration via Git Plumbing:
     `git read-tree <snapshot>` followed by `git checkout-index -a -f`.
  4. File state on physical disk is restored exactly to the pre-change state.
  5. A revert record is persisted to the session with computed diffs and `Session.Event.Diff` is emitted.
- **Undo Rollback Operation (`unrevert`)**:
  - Restores the snapshot captured at the moment rollback was triggered, undoing the rollback and reinstating the latest code.

---

## 6. Relational Persistence, CQRS-lite, and Compaction (SQLite + Drizzle ORM)

OpenCode utilizes a relational **SQLite** database with WAL managed via **Drizzle ORM** (`@opencode-ai/effect-drizzle-sqlite`) as its single source of truth.

### A. Relational Schema Structure and Projections

```text
+--------------------------------------------------------------------------+
| RELATIONAL PERSISTENCE SCHEMA (SQLite & CQRS-lite)                       |
|                                                                          |
|  +------------------+         +---------------------+                    |
|  |     project      |-------->|  project_directory  |                    |
|  | (id, worktree,   | 1:N     | (project_id, dir,   |                    |
|  |  vcs, sandboxes) |         |  strategy, type)    |                    |
|  +------------------+         +---------------------+                    |
|           |                                                              |
|           | 1:N                                                          |
|           v                                                              |
|  +------------------+         +---------------------+                    |
|  |    workspace     |-------->|       session       |                    |
|  | (id, type, name, | 1:N     | (id, project_id,    |                    |
|  |  directory, etc) |         |  parent_id, title,  |                    |
|  +------------------+         |  cost, tokens, etc) |                    |
|                               +----------+----------+                    |
|                                          |                               |
|         +--------------------------------+------------------------+      |
|         |                                |                        |      |
|         | 1:N                            | 1:N                    | 1:1  |
|         v                                v                        v      |
|  +---------------+             +-------------------+    +--------------+ |
|  | session_input |             |      message      |    |session_epoch | |
|  | (id, prompt,  |             | (id, session_id,  |    | (session_id, | |
|  |  delivery,    |             |  data, created_at)|    |  baseline,   | |
|  |  admitted_seq,|             +---------+---------+    |  snapshot)   | |
|  |  promoted_seq)|                       |              +--------------+ |
|  +---------------+                       | 1:N                           |
|                                          v                               |
|  +-----------------------+     +-------------------+                     |
|  |    session_message    |     |       part        |                     |
|  | (id, session_id, type,|     | (id, message_id,  |                     |
|  |  seq, data: JSON)     |     |  session_id, data)|                     |
|  +-----------------------+     +-------------------+                     |
|                                                                          |
|  +-----------------------+     +-------------------+                     |
|  |    event_sequence     |---->|       event       |                     |
|  | (aggregate_id, seq)   | 1:N | (id, aggregate_id,|                     |
|  +-----------------------+     |  seq, type, data) |                     |
|                                +-------------------+                     |
+--------------------------------------------------------------------------+
```

1. **Dual Model (CQRS-lite)**:
   - **History V1 (`message` and `part`)**: Classic relational table where each `part` record references `message_id` with cascading deletes.
   - **History V2 (`session_message`)**: Optimized table where the entire message is stored as a structured JSON document in the `data` column, indexed by `(session_id, seq)` and `(session_id, type, seq)`. No foreign key relationship to the `part` table.
   - **Projection Engine (`projector.ts`)**: As session events occur, `SessionProjector` consumes the stream and updates projection tables (`session_message`, `session`). History, rollback, and rendering queries (TUI and REST) execute directly as indexed `SELECT` statements on projected tables, bypassing costly aggregate event replays.
2. **Strict Event Sourcing and Transport Resilience**:
   - `packages/core/src/event.ts` implements canonical Event Sourcing.
   - **`event_sequence` Table**: Tracks the latest atomic sequence pointer (`seq: number`) for each aggregate (`aggregate_id`).
   - **`event` Table**: Persists the immutable event history (`id`, `aggregate_id`, `seq`, `type`, `data`).
   - **Gapless SSE Replay**: The public `sessions.events({ sessionID, after })` endpoint accepts an `after` cursor. Upon reconnecting after network interruption, the client provides its last processed sequence number (`after = 42`). The backend executes `readAggregate` via `WHERE aggregate_id = :sessionID AND seq > :after ORDER BY seq ASC`, immediately replaying all missed events.

### B. Two-Stage History Compaction (`compaction.ts`)

OpenCode mitigates context saturation through a progressive two-stage strategy:

1. **Stage 1: Surgical Pruning of Historical Tools**:
   - Before invoking the summarization LLM, the engine traverses history identifying completed tool calls outside the recent budget (`preserveRecentBudget`).
   - Marks timestamp `part.state.time.compacted = Date.now()` and replaces the raw tool payload with the constant string:
     `"[Old tool result content cleared]"`
   - This preliminary pruning eliminates up to 70% of consumed tokens without losing structural visibility of invoked parameters.
2. **Stage 2: Structured Summarization via LLM**:
   - Invokes a lightweight compaction model using an instruction prompt to summarize completed objectives, touched files, and next steps.
   - The plugin hook `"experimental.session.compacting"` allows injecting domain-specific context or overriding the default prompt.
   - Upon completion, generates a new durable synthetic continuation message and advances the context baseline (`SessionContextEpoch`).

---

## 7. Context Management and Baseline (`CONTEXT.md` / `context-epoch.ts`)

The `SessionContextEpoch` module implements formal rules described in `CONTEXT.md` to protect prompt caching and guarantee predictability across model turns.

### A. Context Baseline Invariants
1. **Preliminary Verification (`SessionContextEpoch.prepare`)**:
   - The current state of observable context sources is evaluated against the `Context Snapshot` stored in SQLite.
2. **Three Resolution Paths**:
   - `Unchanged`: No context source was modified. The durable baseline (`stored.baseline`) and sequence number (`stored.baseline_seq`) are reused verbatim without invalidating provider cache.
   - `ContextUpdated`: One or more sources changed during the session. `SessionEvent.ContextUpdated` is published with the delta text, inserting a durable **`Mid-Conversation System Message`** into history and advancing the snapshot atomically.
   - `ReplacementReady`: A session compaction occurred or the session moved to a different directory. The previous epoch terminates, a complete new baseline is persisted, and a new **`Context Epoch`** begins.

### B. Input Lifecycle: Admission vs Promotion (`input.ts`)
- **`SessionInput.admit`**: When a user submits a prompt, the input is recorded in the `session_input` table as an **Admitted Prompt** with `admitted_seq`. It is not yet part of the model's visible history.
- **`SessionInput.projectPrompted`**: Strictly at the **`Safe Provider-Turn Boundary`**, immediately prior to model invocation, the pending prompt is promoted atomically (**`Prompt Promotion`**) to the `session_message` table with its `promoted_seq`, becoming visible in turn history.

---

## 8. LLM Provider Abstraction and Prompt Caching

The model integration layer resides in `packages/llm/` and utilizes the catalog in `packages/core/src/catalog.ts`.

### A. Request Normalization and Telemetry
- **`LLMRequest` and `LLMResponse`**: Canonical classes unifying message formats, sampling parameters (`temperature`, `topP`), tool definitions, and token limits across multiple providers (Anthropic, OpenAI, Google Gemini/Vertex, AWS Bedrock, Groq, Mistral, OpenRouter).
- **Usage Telemetry (`Usage`)**: Captures and normalizes detailed consumption:
  - `tokens.input`: Standard input tokens.
  - `tokens.output`: Assistant-generated tokens.
  - `tokens.reasoning`: Tokens dedicated to internal reasoning (*thinking tokens*).
  - `tokens.cache.read`: Tokens retrieved from cache with discounted pricing.
  - `tokens.cache.write`: Tokens written to the provider's prefix cache.

### B. Prompt Cache Policy (`cache-policy.ts`)
To minimize costs and latency across extended conversations, OpenCode applies the automatic cache policy (`CachePolicyObject`):

```typescript
const AUTO: CachePolicyObject = {
  tools: true,
  system: true,
  messages: "latest-user-message",
}
```

- `tools: true`: Cache breakpoint at the last tool definition.
- `system: true`: Cache breakpoint at the end of system instructions.
- `messages: "latest-user-message"`: Cache breakpoint at the latest user message.
- **Providers with Implicit Caching**: Providers such as OpenAI and Google Gemini perform prefix matching automatically; OpenCode preserves the exact prefix ordering without injecting synthetic markers.
- **Providers with Inline Markers**: For Anthropic (`anthropic-messages`) and AWS Bedrock (`bedrock-converse`), the module explicitly injects the ephemeral header `CacheHint({ type: "ephemeral" })` at the three strategic boundaries defined in the `AUTO` policy.

### C. Streaming Retry Machine and Overflow Resilience (`retry.ts`)
The streaming processor (`SessionProcessor` and `SessionRetry`) implements a robust state machine for transient LLM failure tolerance:
1. **Exponential Backoff with Jitter**:
   - `RETRY_INITIAL_DELAY = 2000` ms (2 seconds).
   - `RETRY_BACKOFF_FACTOR = 2`.
   - `RETRY_JITTER_FACTOR = 0.25` (25% stochastic jitter to prevent synchronized request storms).
   - `RETRY_MAX_RETRIES = 5` (maximum of 5 retries).
2. **Upstream Header Compliance**:
   - Parses `retry-after-ms` and `retry-after` (in seconds or HTTP timestamp), respecting the provider's window before retrying.
3. **ContextOverflow Conversion to Auto-Compaction**:
   - Context saturation errors (`SessionV1.ContextOverflowError`) are **not retried** via backoff.
   - The processor intercepts the error and immediately sets `ctx.needsCompaction = true`, triggering automatic session compaction without failing the user's turn.

---

## 9. Subprocesses, PTY, and MCP Protocol

### A. Subprocesses and PTY (Interactive Pseudo-Terminals)
The `Pty` subsystem (`packages/core/src/pty.ts`) manages interactive background processes:
1. **Terminal Multiplexing**: Wraps `@lydell/node-pty` in Effect services to create processes with real pseudo-terminals associated with a `PtyID`.
2. **In-Memory Rotating Buffer**: Maintains a circular buffer of up to 2 MB (`BUFFER_LIMIT = 1024 * 1024 * 2`) per active terminal.
3. **Absolute Cursor Attachment (`AttachInput`)**:
   - Supports dynamic attachment via WebSocket or IPC calls.
   - Allows new observers to receive historical playback starting from a specific cursor (`cursor`), subsequently enabling the synchronous live chunk stream via `onData(chunk)`.
4. **Exited Terminal Retention Policy**:
   - Completed terminals remain accessible for status, exit code, and buffer queries up to a limit of 25 instances (`EXITED_LIMIT = 25`), avoiding memory leaks from abandoned zombie processes.
5. **Anti-Hijacking Security**:
   - Opening a WebSocket connection to the terminal requires prior generation of a temporary ticket (`POST /api/pty/:ptyID/connect-token`) and inclusion of the token in the URL (`?ticket=...`), alongside the `x-opencode-ticket` header.

### B. Multi-Transport MCP Architecture (`packages/opencode/src/mcp`)
OpenCode connects external tools via the official `@modelcontextprotocol/sdk`:
1. **Multi-Transport Clients**:
   - `StdioClientTransport`: Runs local MCP executables via `stdin`/`stdout` pipes.
   - `SSEClientTransport`: Connects to remote MCP servers via Server-Sent Events.
   - `StreamableHTTPClientTransport`: Low-latency bidirectional HTTP streaming transport.
2. **Embedded OAuth Callback Server (`McpOAuthCallback`)**:
   - Dedicated HTTP server on route `/mcp/oauth/callback` listening on a designated port to handle OAuth token exchanges for third-party MCP tools.

---

## 10. Lessons and Architectural Guidelines for Frontal in Rust

Reverse engineering the OpenCode backend yields mature architectural decisions to inform the `frontal` project:

| OpenCode Subsystem | OpenCode Implementation | Recommended Equivalent for Frontal (Rust) |
| :--- | :--- | :--- |
| **Async Orchestration** | Effect-TS (`Effect`, `Fiber`, `Scope`) | Tokio Runtime (`tokio::task`, `tokio::select!`, `CancellationToken`) |
| **Database** | SQLite WAL via Drizzle ORM (CQRS-lite) | SQLite WAL via `rusqlite` with immediate transactions |
| **Streaming & Events** | SSE with `seq` sequencing | Broadcast channels (`tokio::sync::broadcast`) and NDJSON pipes |
| **Snapshot Isolation** | Shadow Git dir with Git Alternates and Plumbing | Rejected for Frontal: the underlying engine (`agy`) manages disk modifications; harness diffs are extracted directly from tool NDJSON events (`write_to_file`, `replace_file_content`) or via `git status`/`git diff` on demand in the workspace. |
| **Tool Bounding** | Unilateral truncation + 50 KB disk dump | Streaming bounding via circular buffer + tempfile recording |
| **Doom Loop Protection** | 3 identical consecutive calls threshold | Sliding window analysis on recent tool call history |
| **Terminal Subprocesses** | Node-PTY with 2 MB buffer | Async pipes (`tokio::process`) with 16 MB `LinesCodec` (`portable-pty` reserved as future extension for terminal emulator). |
