# Especificações Técnicas: OpenCode

Página central agregadora de especificações técnicas, engenharia reversa e análise arquitetural do **OpenCode** (`github.com/anomalyco/opencode`).

O OpenCode é um harness agêntico moderno projetado em **TypeScript / Bun**, estruturado sob a disciplina funcional de **Effect-TS**, persistência em **SQLite / Drizzle ORM** e uma camada de terminal (TUI) de alta performance construída sobre **SolidJS** e **OpenTUI**.

---

## 1. Estrutura e Divisão das Especificações

A documentação do OpenCode está estruturada em páginas técnicas especializadas para guiar a implementação do `frontal` em Rust:

| Subpágina | Escopo Principal | Tópicos Cobertos |
| :--- | :--- | :--- |
| **[[OpenCode-Architecture]]** | **Estrutura Geral & Como Funciona** | Topologia do monorepo (34 pacotes em `packages/`), arquitetura bi-processo (Main TUI + Worker Thread via RPC in-memory), modos operacionais (`tui`, `mini`, `run`, `serve`, `attach`, `acp`), runtime Effect-TS, modelo canônico de contexto (`CONTEXT.md`), banco SQLite relacional, políticas de segurança e comparativo direto com o `agy`. |
| *OpenCode-Backend* | *Motor de Execução, Sessões & Ferramentas* | *(Fase subsequente de documentação)* |
| *OpenCode-UI* | *Interface TUI, OpenTUI & Reatividade SolidJS* | *(Fase subsequente de documentação)* |

---

## 2. Resumo Executivo da Arquitetura

### A. Separação de Processos e Transporte In-Memory
- O OpenCode desacopla a interface TUI do motor de execução através de um Worker Thread (`packages/opencode/src/cli/tui/worker.ts`).
- A comunicação padrão ocorre através de chamadas HTTP/SSE serializadas sobre RPC em memória (`http://opencode.internal`), sem expor portas de rede locais.
- Quando configurado com `--port` ou `--serve`, o backend expõe um servidor HTTP/SSE real com autenticação por token, viabilizando anexação remota (`opencode attach`).
- *Consulte o detalhamento completo em:* **[[OpenCode-Architecture]]**

### B. Gestão Canônica de Contexto e Cache de Prompt
- As instruções de contexto (`System Context`) são decompostas em fontes independentes e tipadas (`Context Sources`).
- Linhas de base imutáveis (`Baseline System Context`) delimitam épocas de contexto (`Context Epoch`) para maximizar o reaproveitamento de cache nos provedores de LLM.
- Alterações ambientais durante a sessão são admitidas apenas em fronteiras seguras de turno (`Safe Provider-Turn Boundary`) e registradas como mensagens cronológicas duráveis (`Mid-Conversation System Messages`).
- *Consulte o detalhamento completo em:* **[[OpenCode-Architecture]]**

### C. Persistência Relacional Estruturada
- Ao contrário do modelo puramente baseado em arquivos JSON e texto linear, o OpenCode utiliza um banco relacional **SQLite** com WAL gerenciado via **Drizzle ORM**.
- O modelo decompõe mensagens em partes atômicas (`part`) e implementa Event Sourcing estrito com identificadores sequenciais (`seq`) por agregador, garantindo reprodução determinística e auditoria.
- *Consulte o detalhamento completo em:* **[[OpenCode-Architecture]]**

---

## 3. Subpáginas Detalhadas
- [[OpenCode-Architecture]]: Especificação da Estrutura Geral, Monorepo e Funcionamento do OpenCode.
