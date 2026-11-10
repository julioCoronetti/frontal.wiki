# Technical Specifications: OpenCode

Central hub for technical specifications, reverse engineering, and architectural analysis of **OpenCode** (`github.com/anomalyco/opencode`).

OpenCode is a modern agentic harness engineered in **TypeScript / Bun**, structured under the functional discipline of **Effect-TS**, persisted in **SQLite / Drizzle ORM**, and featuring a high-performance terminal user interface (TUI) layer built on **SolidJS** and **OpenTUI**.

---

## 1. Structure and Division of Specifications

The OpenCode documentation is structured across specialized technical pages to guide the implementation of `frontal` in Rust:

| Subpage | Primary Scope | Covered Topics |
| :--- | :--- | :--- |
| **[[OpenCode-Architecture]]** | **General Structure & How It Works** | Monorepo topology (34 packages in `packages/`), dual-process architecture (Main TUI + Worker Thread via in-memory RPC), operational modes (`tui`, `mini`, `run`, `serve`, `attach`, `acp`), Effect-TS runtime, canonical context model (`CONTEXT.md`), relational SQLite database, security policies, and direct comparison with `agy`. |
| **[[OpenCode-Backend]]** | **Execution Engine, Sessions & Tools** | Agentic turn loop (`SessionPrompt.run`), streaming processor (`SessionProcessor`), native tool catalog, output bounding system (`truncate.ts`), snapshots via shadow Git dir, rollback mechanism (`SessionRevert`), strict Event Sourcing (`seq`), and LLM abstraction with prompt caching. |
| **[[OpenCode-UI]]** | **TUI Interface, OpenTUI & SolidJS Reactivity** | Integration with `@opentui/core` and `@opentui/solid`, 28 Context Providers stack, session viewport, message part decomposition, tool cards and visual truncation, prompt editor with extmarks and paste placeholders, autocomplete with frecency and `#` line suffix, external integration with `$EDITOR` and Zed SQLite, 33-theme system, multi-layer keymap, diff viewer, and sensory audio/notification subsystem. |

---

## 2. Executive Architecture Summary

### A. Process Separation and In-Memory Transport
- OpenCode decouples the TUI interface from the execution engine via a Worker Thread (`packages/opencode/src/cli/tui/worker.ts`).
- Standard communication occurs through HTTP/SSE calls serialized over in-memory RPC (`http://opencode.internal`), without exposing local network ports.
- When configured with `--port` or `--serve`, the backend exposes a real HTTP/SSE server with token authentication, enabling remote attachment (`opencode attach`).
- *See full details at:* **[[OpenCode-Architecture]]**

### B. Turn Loop, Tools, and Bounding
- The turn engine (`SessionPrompt.run`) coordinates the agentic cycle, automatically detecting stop conditions, context overflow, and infinite tool loops (*Doom Loops*).
- `SessionProcessor` consumes raw streaming events and writes deltas in real time to SQLite, decomposing messages into atomic parts (`TextPart`, `ToolPart`, `ReasoningPart`, `FilePart`).
- Excessive tool outputs undergo unilateral truncation (`head` or `tail`, default `head`) upon reaching 2000 lines or 50 KB, persisting the full content to disk (`Managed Tool Output Files`) with 7-day retention and instructing the model to delegate exploration to the `explore` subagent via `grep` and paginated `read`.
- *See full details at:* **[[OpenCode-Backend]]**

### C. Relational Persistence, Snapshots, and Event Sourcing
- Uses **SQLite** managed via **Drizzle ORM** with a CQRS-lite architecture: strict Event Sourcing indexed by aggregate (`seq`) for gapless SSE streaming and projected relational tables (`session_message`, `part`) for high-performance read queries.
- Implements a shadow Git repository operated via pure Git Plumbing (`git write-tree`, `git read-tree`, `git checkout-index`) and Git Alternates to capture snapshots without creating commits or duplicating objects on disk, ignoring files larger than 2 MB.
- *See full details at:* **[[OpenCode-Backend]]**

### D. Reactive Presentation and Terminal User Interface (TUI)
- Built on **SolidJS** and **OpenTUI**, operating with fine-grained reactivity at 60 FPS, without fixed headers polluting vertical space, and featuring a responsive 42-column fluid sidebar.
- Prompt editor with virtual extmarks for `@` mentions, intelligent reverse expansion for long pasted text (`[Pasted ~X lines]`), and deep integration with external editors (including direct selection extraction from Zed's SQLite database).
- Stackable modal subsystem with focus trapping (`DialogProvider`), command palette via `Ctrl+P`, 33 JSON themes, and native MP3 audio with OSC 9/777 terminal notifications.
- *See full details at:* **[[OpenCode-UI]]**

---

## 3. Detailed Subpages
- [[OpenCode-Architecture]]: Specification of General Structure, Monorepo, and OpenCode Operation.
- [[OpenCode-Backend]]: Specification of Execution Engine, Turns, Tools, and Persistence in OpenCode.
- [[OpenCode-UI]]: Technical Dossier on Terminal User Interface (TUI), SolidJS, OpenTUI, Prompt Editor, Dialogs, and Theming.
