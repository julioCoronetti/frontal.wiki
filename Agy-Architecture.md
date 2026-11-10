# Technical Specification and Architecture of Antigravity CLI (`agy`)

Technical reference document for agents and developers regarding internal mechanics, communication protocol, subprocess execution, and local storage of the `agy` binary.

---

## 1. Binary Identification and Runtime
- **Default Environment Path:** `/home/julio_regino/.local/bin/agy` (or accessible via `$PATH`).
- **Format:** Native ELF 64-bit LSB (x86-64) executable, dynamically linked, compiled in **Go** (version `1.4.7`).
- **Internal Go Namespace:** `google3/third_party/jetski/cli/...` (core modules: `printmode`, `keybindings`, `editing`, `model`, `backend`).
- **Embedded TUI Framework:** Bubble Tea v2 (`charm_land/bubbletea/v/v2/tea`) used exclusively when launched in interactive terminal mode.

---

## 2. Binary Operating Modes

The executable operates in three distinct modes controlled via command-line flags:

### A. Interactive Mode (Default TUI)
- **Invocation:** `agy` (without formatting flags).
- **Behavior:** Takes over the terminal in alternate screen buffer mode (*alternate-screen*), rendering the interactive interface with Bubble Tea v2, including its own chat rendering, multiline editor, and popups.

### B. Headless Streaming Mode (`stream-json`)
- **Invocation:**
  ```bash
  agy --input-format stream-json --output-format stream-json \
    [--conversation <UUID>] \
    [--project <ID>] \
    [--model <MODEL>] \
    [--effort <low|medium|high|xhigh|max>] \
    [--mode <accept-edits|auto|plan>] \
    [--dangerously-skip-permissions]
  ```
- **Behavior:** The internal TUI is completely disabled. The executable reads commands from `stdin` and emits events on `stdout` in Newline-Delimited JSON (NDJSON) format. The process remains open in an event loop waiting for sequential turns.
- **Hot-Respawn Mechanics (Dynamic Reconfiguration):** Because model flags (`--model`), reasoning effort (`--effort`), and execution mode (`--mode`) can only be configured at CLI startup and cannot be altered via `stdin` streaming, any change requested by the user during an active session (e.g., selecting another model in the TUI menu) requires the harness to perform a *hot-respawn*:
  1. The harness sends EOF to `stdin` of the current process and awaits its graceful shutdown via `child.wait()`.
  2. The harness immediately restarts the `agy` subprocess keeping the same `--conversation <UUID>`, applying the new parameters (`--model`, `--effort`, etc.). `agy` reconnects to the persisted conversation in SQLite (`conversation_summaries.db`) without losing history.

### C. Print / Batch Mode (Single Turn)
- **Invocation:** `agy -p "<prompt>"` or `agy --print "<prompt>"` (accepts `--output-format text|json|stream-json`).
- **Behavior:** Executes strictly one conversation turn and terminates the process, returning exit code zero on success.

---

## 3. Headless `stream-json` Protocol Specification

Integration of external harnesses (such as Frontal) with `agy` occurs exclusively through asynchronous pipes (`stdin`, `stdout`, `stderr`) in `stream-json` mode.

### A. Input Channel (`stdin`)

`stdin` consumes exactly one JSON message per line terminated by a newline (`\n`):

#### 1. User Message Payload (Turn Trigger)
```json
{"event": "user", "message": {"content": "User prompt text"}}
```

#### 2. Strict Input Rules
- The `"event"` field is required. If omitted, the engine rejects the input with the error:
  `stream input message is missing the "event" field`.
- Commands starting with `/` (local slash commands such as `/help`, `/model`, `/effort`, `/diff`) **cannot** be submitted via `stdin`. The binary rejects their execution in the stream with the error:
  `/<cmd> is answered by the CLI itself and is unavailable with --input-format stream-json; run it as its own --print /<cmd> invocation`.
- **Harness Implication:** All slash commands must be intercepted and handled locally by Frontal before reaching the `agy` input pipe.

---

### B. Output Channel (`stdout`)

`stdout` emits a deterministic sequence of NDJSON events for each session and turn. Each line is a self-contained JSON object.

#### 1. `init` Event (Session Initialization)
Emitted once immediately following engine startup or connection to the conversation:
```json
{
  "event": "init",
  "conversation_id": "6bd902cf-4200-4bc5-aec9-2f7c79c3d5fc",
  "init": {
    "cwd": "/home/julio_regino/workspace/Github/frontal",
    "tools": [
      "run_command",
      "view_file",
      "write_to_file",
      "replace_file_content",
      "ask_question",
      "invoke_subagent",
      "manage_task"
    ],
    "permission_mode": "always-proceed"
  }
}
```
- `conversation_id`: Persistent UUID identifier of the active conversation.
- `init.cwd`: Root working directory of the project workspace.
- `init.tools`: Catalog of all tools available in the runtime for that environment.
- `init.permission_mode`: Tool execution policy (`always-proceed` or explicit confirmation).

#### 2. `step_update` Events (Step Lifecycle and Streaming)
Emitted continuously during turn processing:

- **User Step Start:**
  ```json
  {
    "event": "step_update",
    "step_update": {
      "conversation_id": "6bd902cf-...",
      "step_index": 0,
      "state": "DONE",
      "step_type": "user_input"
    }
  }
  ```

- **Assistant Text Delta (Real-Time Streaming):**
  ```json
  {
    "event": "step_update",
    "step_update": {
      "conversation_id": "6bd902cf-...",
      "step_index": 1,
      "state": "ACTIVE",
      "step_type": "agent_response",
      "text_delta": "Response text chunk"
    }
  }
  ```

- **Internal Reasoning (*Thoughts*):**
  When the model generates reasoning blocks, `step_type` is set to `"thought"` or emits specific thinking deltas.

- **Step Completion with Usage Metrics:**
  ```json
  {
    "event": "step_update",
    "step_update": {
      "conversation_id": "6bd902cf-...",
      "step_index": 1,
      "state": "DONE",
      "step_type": "agent_response",
      "text_delta": "\n",
      "duration_seconds": 3.85967651,
      "usage": {
        "input_tokens": 13415,
        "output_tokens": 173,
        "thinking_tokens": 171,
        "cache_read_tokens": 0,
        "total_tokens": 13588
      }
    }
  }
  ```

- **Tool Execution — Dispatch (`state: ACTIVE`):**
  Emitted when the model decides to invoke a tool:
  ```json
  {
    "event": "step_update",
    "step_update": {
      "conversation_id": "43781261-122a-4f9b-a4b6-a8070c820530",
      "step_index": 2,
      "state": "ACTIVE",
      "step_type": "tool",
      "tool_name": "read_file",
      "tool_info": {
        "name": "read_file",
        "parameters": {
          "EndLine": 1,
          "Path": "/home/julio_regino/workspace/Github/frontal/README.md",
          "StartLine": 1
        }
      }
    }
  }
  ```

- **Tool Execution — Completion (`state: DONE`):**
  Emitted when the tool finishes its local execution:
  ```json
  {
    "event": "step_update",
    "step_update": {
      "conversation_id": "43781261-122a-4f9b-a4b6-a8070c820530",
      "step_index": 2,
      "state": "DONE",
      "step_type": "tool",
      "tool_name": "read_file",
      "duration_seconds": 0.0359293,
      "tool_info": {
        "name": "read_file",
        "parameters": {
          "EndLine": 1,
          "Path": "/home/julio_regino/workspace/Github/frontal/README.md",
          "StartLine": 1
        },
        "output": "76 lines, 6273 bytes"
      }
    }
  }
  ```
  - `tool_name`: Identifier of the executed tool (e.g., `read_file`, `run_command`, `write_to_file`).
  - `tool_info.parameters`: JSON object with typed arguments provided by the model.
  - `tool_info.output`: String containing execution result returned to the model.
  - `duration_seconds`: Tool execution duration in seconds.
  - *Permissions Note:* Passing `--dangerously-skip-permissions` during `agy` boot ensures autonomous tool execution by the engine without interactive terminal prompts. If omitted, the engine pauses execution awaiting explicit confirmation.

#### 3. `result` Event (Turn Completion)
Emitted as the terminal event of a turn, indicating that the engine has finished all rounds and is idle awaiting the next prompt:
```json
{
  "event": "result",
  "result": {
    "conversation_id": "6bd902cf-...",
    "status": "SUCCESS",
    "response": "Full aggregated text response of the turn\n",
    "duration_seconds": 4.146217104,
    "num_turns": 1,
    "usage": {
      "input_tokens": 13415,
      "output_tokens": 173,
      "thinking_tokens": 171,
      "cache_read_tokens": 0,
      "total_tokens": 13588
    }
  }
}
```
- `status`: `"SUCCESS"` or `"ERROR"`.
- `response`: Aggregated final textual content of the turn.
- `num_turns`: Cumulative number of turns in the conversation.
- `usage`: Total consolidated token consumption.

---

### C. Diagnostic Channel (`stderr`)
- Emits operational warnings, bootstrap messages, and fallback alerts (e.g., `warning: conversation "<id>" not found`).
- **Technical Requirement:** The harness **must** continuously and asynchronously drain the `stderr` pipe in a dedicated background task to avoid I/O deadlocks caused by Linux kernel pipe buffer saturation.

---

## 4. Process Lifecycle Management and POSIX Signals

When instantiating `agy` as a child subprocess:
1. **Process Group Leadership (PGID):** `agy` launches local user shell commands via internal tools (`run_command`), spawning child and grandchild process trees. The process must be spawned as a process group leader (`setpgid(0, 0)` on Unix).
2. **Turn Interruption (`Ctrl+C`):** To interrupt active turn generation without terminating the `agy` session, `SIGINT` must be sent to the entire Process Group (`killpg(pgid, SIGINT)`). The engine cancels the active turn, emits an error or graceful cancellation event on `stdout`, and returns to the listening state.
3. **Clean Shutdown:** To terminate the engine:
   - Close the `stdin` channel (send EOF).
   - Await graceful termination via `child.wait()`.
   - On timeout (>1s), send `SIGTERM` to the PGID, followed by `SIGKILL` after an additional grace period.

---

## 5. Directory Structure and Local Persistence

`agy` maintains its operational state, database, history, and local configurations under:
`~/.gemini/antigravity-cli/`

### Critical File Mapping:
- `conversation_summaries.db`: SQLite database (with auxiliary `-wal` and `-shm` files) indexing conversation IDs (`conversation_id`), summaries, and history metadata.
- `history.jsonl`: Linear JSONL file containing all commands and prompts entered by the user in the terminal.
- `conversations/`: Directory containing complete snapshots of conversation trajectories indexed by ID.
- `brain/<conversation_id>/`: Storage for supporting files, agent-generated artifacts, scratchpad scripts, and operational logs.
- `settings.json`: Persistent user preferences, default models, token limits, and local credentials.
- `antigravity-oauth-token`: OAuth session token used by the binary for Google Cloud API authentication.

---

## 6. Native Subcommands Useful for Harnesses

The executable provides standalone subcommands that external harnesses can invoke to populate dynamic UI menus:

| Command | Output / Utility for Harness |
| :--- | :--- |
| `agy models` | Lists all available remote models on stdout (e.g., `gemini-3.8-flash-high`, `claude-sonnet-5-5-high`) to populate `/model` selectors. |
| `agy agents` | Lists specialized agents registered in the environment. |
| `agy mcp` | Manages configured MCP servers. |
| `agy --version` | Returns installed binary version for compatibility verification. |
| `agy --help` | Lists all startup flags supported by the executable. |
