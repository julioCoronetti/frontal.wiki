# Antigravity CLI (`agy`) Backend Specification

Technical reference document regarding internal mechanics, agentic architecture, turn execution lifecycle, tools subsystem, and local persistence of the `agy` backend engine.

---

## 1. Backend Core Identification: The "Cortex" Engine

The core operational intelligence and orchestration engine of `agy` is internally designated as **Cortex** (namespace `google3/third_party/jetski/cortex/...`).

### Structural Characteristics
- **Language and Runtime:** Compiled in Go with massive concurrency based on goroutines and asynchronous channels.
- **Role of Cortex:** Operates as an autonomous *Agentic Harness*. It manages conversation state, dispatches prompts to remote large language models (LLMs), handles token streaming, executes local tools on the operating system, enforces security policies, and commits state and artifacts to disk.

---

## 2. Turn Execution Lifecycle (The Agentic Loop)

When a prompt reaches the backend (either via interactive TUI or the `stdin` pipe in `stream-json` mode), Cortex executes the following deterministic workflow:

### A. Prompt Reception and Validation
1. The dispatcher (`printmode.session` or TUI controller) receives the user message.
2. Local slash commands (`/`) are intercepted before dispatch to the remote engine.
3. If the input is a valid prompt, it is packaged into the active session history (`conversation_id`).

### B. Context Assembly
Cortex compiles the request payload by aggregating:
1. **Dynamic System Prompt:** Active agent instructions, persona, operational constraints, and behavioral rules.
2. **Global and Local Rules:** Loads user rules from `~/.gemini/` and repository-specific rules (e.g., `AGENTS.md` or project rules).
3. **Tool Catalog:** JSON schemas of enabled native tools and dynamic tools discovered via MCP.
4. **Trajectory History:** Previous messages, outputs of already executed tools, and accumulated context.
5. **Prompt Cache Order (`cortex/.../promptcacheorder`):** Reorders static context blocks (instructions and rules) at the beginning of the prompt to maximize prompt cache hits on model provider infrastructure.

### C. Remote Model Dispatch
1. Cortex establishes a bidirectional gRPC connection over HTTP/2 with the `JetskiRemoteAgentProxyService` service (`google.gca.aicode.v1main`).
2. The request utilizes OAuth credentials retrieved from `~/.gemini/antigravity-cli/antigravity-oauth-token`.
3. The remote model streams response chunks.

### D. Delta Streaming and Token Accumulation
1. The `cortex/accumulator` component intercepts protocol chunks received over the network.
2. Emits `step_update` events with `state: ACTIVE` and text fragments in `text_delta`.
3. Tracks partial token metrics (`input_tokens`, `output_tokens`, `thinking_tokens`, `cache_read_tokens`).

### E. Tool Call Detection and Execution
When the model response includes a function call (*tool call*):
1. **Security Interception (Policy Guardian):** The `cortex/policyguardian` / `policyguardianv2` component evaluates the command against deterministic risk profiles.
2. **Permission Resolution:**
   - If the permission mode is `always-proceed` (default in headless or with `--dangerously-skip-permissions`), execution proceeds immediately.
   - Otherwise, the loop pauses and emits an explicit confirmation request to the user.
3. **Local Execution:** The corresponding tool is invoked (e.g., shell command execution or file modification).
4. **Result Capture:** Output (stdout, stderr, file content, or error status) is normalized and packaged as a new trajectory step.
5. **Re-invocation Feedback:** The tool result is returned to the language model as a function response (`tool_result`), triggering a new internal generation round.

### F. Turn Completion (`result`)
When the model concludes its response without emitting further tool calls:
1. Cortex consolidates the final response.
2. Saves the conversation snapshot to disk (`conversations/` and SQLite database).
3. Emits the final `result` event containing completion status (`SUCCESS`/`ERROR`), aggregated token telemetry, and total elapsed duration.

---

## 3. Native Tools Subsystem (Tools Engine)

Cortex provides a rich set of built-in tools exposed to the model:

### A. Terminal and Processes
- **`run_command`:** Executes bash/shell commands on the operating system. Supports both synchronous commands and background processes.
- **`command_status` & `send_command_input`:** Monitors background command execution and sends input (`stdin`).
- **`manage_task`:** Lists, terminates (`kill`), or inspects running terminal tasks.

### B. File System (Workspace I/O)
- **`view_file`:** Reads files with 1-indexed line pagination and safety byte limits (maximum 46,080 bytes per call with offset support).
- **`write_to_file`:** Creates or atomically overwrites files.
- **`replace_file_content`:** Performs precise edits on contiguous code blocks with exact match validation to prevent file corruption.
- **`list_dir` & `grep_search` / `find_by_name`:** Structured directory navigation and rapid searching within the working directory.

### C. Web Navigation and Automation
- Managed via `browser_pb` and CDP (*Chrome DevTools Protocol*):
  - `open_browser_url`, `read_browser_page`, `browser_click_element`, `browser_input`, `capture_browser_screenshot`.

### D. Subagent and Parallel Task Orchestration
- Managed by `cortex/agentmanager` (`LocalAgentManager`):
  - `invoke_subagent`: Spawns asynchronous specialized subagents with isolated contexts. Supports workspace modes:
    - `inherit`: Shares parent agent workspace.
    - `branch`: Creates an isolated Git worktree branch (`git worktree add`).
    - `share`: Shares repository without duplicating storage.
  - `manage_subagents`: Lists and terminates active subagents.
  - `send_message`: Internal inter-agent message bus.

### E. Model Context Protocol (MCP)
- Modules `cortex/providers/mcp` and `cli/mcp`.
- Acts as an official MCP client:
  - Connects to local MCP servers via `stdio` transport (subprocess) or remote servers via HTTP/SSE.
  - Discovers tools and resources dynamically at boot (`list_resources`, `call_mcp_tool`).
  - Registers discovered tools into the Cortex catalog with JSON schema validation.

---

## 4. Security Subsystem: Policy Guardian and Permissions

Cortex implements a deterministic security layer to prevent destructive operations:

### A. Policy Guardian (`cortex/policyguardian`)
- Syntactically inspects commands prior to terminal execution.
- Detects destructive patterns (such as `rm -rf /`, hazardous database modifications, unauthorized operating system alterations).
- Categorizes actions into severity tiers (low, medium, critical) and blocks commands violating user-defined policies.

### B. Permission Modes
- **`always-proceed`:** Permits read, write, and terminal tools to execute without blocking modal prompts.
- **`ask_permission` / `ask_custom_permission`:** Pauses execution loop awaiting explicit human operator confirmation.
- **Terminal Sandbox:** Strict isolation option via containers or environment constraints (`--sandbox`).

### C. Lifecycle Hooks System
Cortex supports JSON-configurable hooks (`cortex/customization/hooks`):
- `prehooks` / `posthooks`: Fired immediately before and after each agent turn.
- `pretoolhooks` / `posttoolhooks`: Fired immediately before and after specific tool executions.
- `stophooks`: Fired when a session is aborted or concluded.

---

## 5. Persistence Subsystem and Local Storage

The backend centralizes structured data under `~/.gemini/antigravity-cli/`:

```text
~/.gemini/antigravity-cli/
├── conversation_summaries.db
├── conversation_summaries.db-wal
├── conversation_summaries.db-shm
├── history.jsonl
├── conversations/
├── brain/
│   └── <UUID>/
│       ├── .system_generated/
│       │   ├── logs/transcript.jsonl
│       │   └── tasks/
│       ├── scratch/
│       └── *.md
├── settings.json
└── antigravity-oauth-token
```

### Path Breakdown:
- `conversation_summaries.db`: SQLite database (GORM) indexing conversations.
- `conversation_summaries.db-wal`: SQLite Write-Ahead Log.
- `conversation_summaries.db-shm`: SQLite shared memory file.
- `history.jsonl`: Linear history of user terminal prompts.
- `conversations/`: Full trajectories and turn snapshots.
- `brain/<UUID>/`: Artifacts, tasks, and logs partitioned by `conversation_id`.
  - `.system_generated/logs/transcript.jsonl`: Execution transcript.
  - `.system_generated/tasks/`: Background command logs.
  - `scratch/`: Temporary scripts generated by the agent.
  - `*.md`: Delivered documents and artifacts.
- `settings.json`: User configurations, default models, and credentials.
- `antigravity-oauth-token`: OAuth credentials for cloud authentication.

### SQLite Storage Characteristics:
- Managed via GORM in Go with connection string:
  `file:%s?mode=rw&_synchronous=NORMAL&_busy_timeout=5000`
- Uses WAL (*Write-Ahead Logging*) mode to enable high-concurrency non-blocking reads while the engine records turn deltas in the background.

---

## 6. Remote Providers and Model Routing

### A. Cloud Integration
Cortex does not execute model neural weights locally. All language generation runs via authenticated calls to Google AI infrastructure:
- **Gemini Developer API:** For public instances and standard development.
- **Vertex AI & Enterprise Agent Platform:** For enterprise instances requiring VPC support and enterprise data isolation.

### B. Model Resolution (`modelresolver` / `modelrouter`)
- Resolves model identifiers (e.g., `gemini-3.8-flash-high`, `claude-sonnet-5-5-high`).
- Maps `--effort` flag to internal thinking budget token limits:
  - `low`: Minimal extended thinking, lowest latency.
  - `medium`: Balanced intermediate reasoning.
  - `high` / `xhigh` / `max`: Deep reasoning for architectural design and complex refactoring tasks.
