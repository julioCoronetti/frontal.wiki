# Frontal - Terminal Harness

## 1. Overview
Frontal is a decoupled, high-performance, asynchronous terminal user interface (TUI) for the Antigravity CLI (`agy`) and engines compatible with the `stream-json` protocol.

The project goal is to build a fast, responsive, and deterministic harness, combining the performance and decoupling of `agy` with the reactive, modular, and persistence capabilities observed in `OpenCode`.

---

## 2. Documentation Structure

### Reference Specifications
- **[[Agy]]**: Central technical specifications hub for the Antigravity CLI (`agy`).
  - [[Agy-Architecture]]: General architecture, Go binary, and `stream-json` protocol.
  - [[Agy-Backend]]: Cortex engine, turn lifecycle, tools, security, and SQLite.
  - [[Agy-UI]]: Technical dossier of the TUI interface (Bubble Tea, 48 models, keybindings, EditArea, and viewports).
- **[[OpenCode]]**: Central technical specifications hub for OpenCode.
  - [[OpenCode-Architecture]]: General architecture, 34-package topology, Effect-TS runtime, process model (Worker RPC), context lifecycle (`CONTEXT.md`), and relational SQLite database.
  - [[OpenCode-Backend]]: Turn engine (`SessionPrompt.run`), streaming (`SessionProcessor`), tool catalog, 50 KB bounding, shadow Git snapshots, Event Sourcing, and prompt caching.
  - [[OpenCode-UI]]: Technical dossier of the TUI interface (SolidJS + OpenTUI, 28 Context Providers, flexbox viewport, extmarks in prompt, autocomplete, 33 themes, keymap, and diff viewer).

### Official Frontal Architecture
- **[[Frontal-Architecture]]**: Technical dossier of the Rust implementation (v0.11.0), module topology, 60 FPS L2 cache, multi-session tab management, modals, Atlas Crimson visual theme, and unified suite with 194 tests across 8 domains.

### Project and Planning
- [[Board-Roadmap]]: Architectural planning, official Rust technology stack, decision matrix, consolidated capabilities (v0.11.0, 194 tests), and continuous evolution via Project Board cards.
- [[Legacy]]: Record and documentation of the v0.1 prototype (Python / Textual).
