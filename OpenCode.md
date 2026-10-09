# Especificações Técnicas: OpenCode

Página central agregadora de especificações técnicas, engenharia reversa e análise arquitetural do **OpenCode** (`github.com/anomalyco/opencode`).

O OpenCode é um harness agêntico moderno projetado em **TypeScript / Bun**, estruturado sob a disciplina funcional de **Effect-TS**, persistência em **SQLite / Drizzle ORM** e uma camada de terminal (TUI) de alta performance construída sobre **SolidJS** e **OpenTUI**.

---

## 1. Estrutura e Divisão das Especificações

A documentação do OpenCode está estruturada em páginas técnicas especializadas para guiar a implementação do `frontal` em Rust:

| Subpágina | Escopo Principal | Tópicos Cobertos |
| :--- | :--- | :--- |
| **[[OpenCode-Architecture]]** | **Estrutura Geral & Como Funciona** | Topologia do monorepo (34 pacotes em `packages/`), arquitetura bi-processo (Main TUI + Worker Thread via RPC in-memory), modos operacionais (`tui`, `mini`, `run`, `serve`, `attach`, `acp`), runtime Effect-TS, modelo canônico de contexto (`CONTEXT.md`), banco SQLite relacional, políticas de segurança e comparativo direto com o `agy`. |
| **[[OpenCode-Backend]]** | **Motor de Execução, Sessões & Ferramentas** | Ciclo de turnos agênticos (`SessionPrompt.run`), processador de streaming (`SessionProcessor`), catálogo nativo de ferramentas, sistema de bounding de saída (`truncate.ts`), snapshots com shadow Git dir, mecanismo de reversão (`SessionRevert`), Event Sourcing estrito (`seq`) e abstração LLM com cache de prompt. |
| **[[OpenCode-UI]]** | **Interface TUI, OpenTUI & Reatividade SolidJS** | Integração com `@opentui/core` e `@opentui/solid`, pilha de 28 Context Providers, viewport da sessão, decomposição de partes de mensagem, cards de ferramentas e truncamento visual, editor de prompt com extmarks e placeholders de colagem, autocomplete com frecency e sufixo `#`, integração externa com `$EDITOR` e Zed SQLite, sistema de 33 temas, keymap multicamadas, visualizador de diffs e subsistema sensorial de áudio/notificações. |

---

## 2. Resumo Executivo da Arquitetura

### A. Separação de Processos e Transporte In-Memory
- O OpenCode desacopla a interface TUI do motor de execução através de um Worker Thread (`packages/opencode/src/cli/tui/worker.ts`).
- A comunicação padrão ocorre através de chamadas HTTP/SSE serializadas sobre RPC em memória (`http://opencode.internal`), sem expor portas de rede locais.
- Quando configurado com `--port` ou `--serve`, o backend expõe um servidor HTTP/SSE real com autenticação por token, viabilizando anexação remota (`opencode attach`).
- *Consulte o detalhamento completo em:* **[[OpenCode-Architecture]]**

### B. Ciclo de Turnos, Ferramentas e Bounding
- O motor de turnos (`SessionPrompt.run`) coordena o ciclo agêntico, detectando automaticamente condições de parada, estouro de contexto e laços infinitos (*Doom Loops*).
- O `SessionProcessor` consome eventos brutos de streaming e grava deltas em tempo real no SQLite, decompondo mensagens em partes atômicas (`TextPart`, `ToolPart`, `ReasoningPart`, `FilePart`).
- Saídas de ferramentas excessivas sofrem truncamento unilateral (`head` ou `tail`, padrão `head`) ao atingirem 2000 linhas ou 50 KB, gravando o conteúdo integral em disco (`Managed Tool Output Files`) com retenção de 7 dias e instruindo o modelo a delegar a exploração ao subagente `explore` via `grep` e `read` paginado.
- *Consulte o detalhamento completo em:* **[[OpenCode-Backend]]**

### C. Persistência Relacional, Snapshots e Event Sourcing
- Utiliza **SQLite** gerenciado via **Drizzle ORM** com arquitetura CQRS-lite: Event Sourcing estrito indexado por agregador (`seq`) para streaming SSE gapless e tabelas relacionais projetadas (`session_message`, `part`) para consultas de leitura de alta performance.
- Implementa um repositório Git sombra operado via Git Plumbing puro (`git write-tree`, `git read-tree`, `git checkout-index`) e Git Alternates para capturar snapshots sem criar commits nem duplicar objetos em disco, ignorando arquivos acima de 2 MB.
- *Consulte o detalhamento completo em:* **[[OpenCode-Backend]]**

### D. Apresentação Reativa e Interface de Terminal (TUI)
- Construído sobre **SolidJS** e **OpenTUI**, operando com reatividade fina em 60 FPS, sem cabeçalhos fixos poluindo a verticalidade e com sidebar fluida de 42 colunas responsiva.
- Editor de prompt com extmarks virtuais para menções `@`, expansão reversa inteligente de textos colados longos (`[Pasted ~X lines]`) e integração profunda com editores externos (incluindo leitura direta de seleção do banco SQLite do Zed).
- Subsistema modal empilhável com foco blindado (`DialogProvider`), paleta de comandos via `Ctrl+P`, 33 temas JSON e áudio nativo MP3 com notificações de terminal OSC 9/777.
- *Consulte o detalhamento completo em:* **[[OpenCode-UI]]**

---

## 3. Subpáginas Detalhadas
- [[OpenCode-Architecture]]: Especificação da Estrutura Geral, Monorepo e Funcionamento do OpenCode.
- [[OpenCode-Backend]]: Especificação do Motor de Execução, Turnos, Ferramentas e Persistência do OpenCode.
- [[OpenCode-UI]]: Dossiê Técnico da Interface de Terminal (TUI), SolidJS, OpenTUI, Prompt Editor, Diálogos e Theming.
