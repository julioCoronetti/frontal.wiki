# Roadmap e Arquitetura do Frontal

## 1. Visão Geral
Harness TUI em **Rust** para o Antigravity CLI (`agy`), operando sobre o protocolo oficial `stream-json` via pipes assíncronos (`stdin`/`stdout`).

### Diretrizes Centrais
- **Desempenho e Determinismo:** Modelo *immediate-mode* (Ratatui + Crossterm) para eliminar engasgos de streaming e travamentos visuais.
- **Simplicidade Inicial:** Paridade funcional com a velocidade e estabilidade do `agy` antes de introduzir complexidade gráfica.
- **Evolução Modular:** Entrega faseada com arquitetura desacoplada.

---

## 2. Stack Tecnológica
- **Linguagem:** Rust (compilação estática, footprint de memória < 15 MB).
- **Runtime Assíncrono:** `tokio` (orquestração de subprocessos e canais `mpsc`).
- **Interface de Terminal:** `ratatui` + `crossterm` (viewport estável em alternate-screen).
- **Protocolo:** `serde` + `serde_json` (parsing de NDJSON em tempo real).
- **Buffer de Entrada:** `tui-textarea` (multiline, histórico e navegação por cursor).

---

## 3. Fases de Entrega

### Fase 1: MVP Funcional (Paridade com `agy`)
- Loop de eventos assíncrono com `tokio` e `crossterm`.
- Spawn e controle de subprocesso `agy` com flags `--input-format stream-json --output-format stream-json`.
- Parser tipado de eventos de streaming (`turn_start`, `stream_delta`, `step_update`, `turn_complete`).
- Layout base de tela cheia: área de histórico rolável + input inferior com `tui-textarea`.
- Tratamento de interrupção e saída limpa (`Ctrl+C`, `Ctrl+D`, `/exit`).

### Fase 2: Estruturação Visual e Ergonomia
- Blocos visuais distintos para usuário, assistente e ferramentas (*tool calls*).
- Raciocínio colapsável (*thoughts*).
- Formatação de Markdown e destaque de sintaxe em blocos de código.
- Telemetria de turno: tempo de resposta e velocidade de geração (tok/s).

### Fase 3: Recursos Avançados (Padrão OpenCode)
- Múltiplas sessões em abas superiores (`Tabs` via `Ctrl+T` / `Tab`).
- Diálogos modais centralizados flutuantes (`/model`, `/diff`, `/resume`).
- Suporte a sequências ANSI OSC 52 para integração direta com clipboard do sistema.
