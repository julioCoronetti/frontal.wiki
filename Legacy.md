# Legacy Prototype (Python / Textual)

## Historical Context
The initial version of Frontal (`v0.1`) was built in Python using the `Textual` and `Rich` libraries, aiming to decouple a TUI interface from the `agy` engine.

The complete code of this version has been preserved in the repository on the dedicated Git branch `legacy`.

To access the legacy code:
```bash
git checkout legacy
```

## Developed Components
- **Subprocess Orchestration (`agy_tui/engine.py`):** Asynchronous lifecycle management of the `agy` engine with non-blocking streams.
- **Protocol Parser (`agy_tui/protocol.py`):** Normalization and typing of JSON events (`stream-json`).
- **Session Persistence (`agy_tui/session.py`):** Conversation history isolated across files.
- **Cross-Platform Clipboard (`agy_tui/clipboard.py`):** Ordered support for WSL2, ANSI OSC 52, Wayland, and X11.
- **Automated Test Suite (`tests/`):** Engine mock and functional test coverage.

## Reasons for Discontinuation
1. **Token Streaming Bottleneck:** Continuous reflow of Textual's DOM tree causing slowness and visual stutters.
2. **Compromised Terminal Ergonomics:** Aggressive mouse event capture and forced alternate screen, preventing native selection and smooth scrolling in the terminal emulator.
3. **Architectural Decision:** Transition to an implementation focused on native high performance, determinism, and operational simplicity.
