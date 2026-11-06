# Frontal - Terminal Harness

## 1. Visão Geral
O Frontal é uma interface de terminal (TUI) desacoplada, de alta performance e assíncrona para o Antigravity CLI (`agy`) e motores compatíveis com o protocolo `stream-json`.

O objetivo do projeto é construir um harness rápido, responsivo e determinístico, combinando a performance e o desacoplamento do `agy` com as capacidades reativas, modulares e de persistência observadas no `OpenCode`.

---

## 2. Estrutura da Documentação

### Especificações de Referência
- **[[Agy]]**: Página central de especificações técnicas do Antigravity CLI (`agy`).
  - [[Agy-Architecture]]: Arquitetura geral, binário Go e protocolo `stream-json`.
  - [[Agy-Backend]]: Motor Cortex, ciclo de turnos, ferramentas, segurança e SQLite.
  - [[Agy-UI]]: Dossiê técnico da interface TUI (Bubble Tea, 48 modelos, keybindings, EditArea e viewports).
- **[[OpenCode]]**: Página central de especificações técnicas do OpenCode.
  - [[OpenCode-Architecture]]: Arquitetura geral, topologia de 34 pacotes, runtime Effect-TS, modelo de processos (Worker RPC), ciclo de contexto (`CONTEXT.md`) e banco SQLite relacional.
  - [[OpenCode-Backend]]: Motor de turnos (`SessionPrompt.run`), streaming (`SessionProcessor`), catálogo de ferramentas, bounding de 50 KB, shadow Git snapshots, Event Sourcing e cache de prompt.
  - [[OpenCode-UI]]: Dossiê técnico da interface TUI (SolidJS + OpenTUI, 28 Context Providers, viewport flexbox, extmarks no prompt, autocomplete, 33 temas, keymap e diff viewer).

### Arquitetura Oficial do Frontal
- **[[Frontal-Architecture]]**: Dossiê técnico da implementação em Rust (v0.8.0), topologia de módulos, cache L2 a 60 FPS, gerenciamento de abas multissessão, modais, tema visual Atlas Crimson e suíte unificada com 123 testes em 8 domínios.

### Projeto e Planejamento
- [[Board-Roadmap]]: Planejamento arquitetural, stack tecnológica oficial em Rust, matriz de decisões, capacidades consolidadas (v0.8.0, 123 testes) e evolução contínua por cards do Project Board.
- [[Legacy]]: Registro e documentação do protótipo v0.1 (Python / Textual).
