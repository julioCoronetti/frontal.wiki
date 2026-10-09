# Especificações Técnicas: Antigravity CLI (`agy`)

Página central agregadora de especificações técnicas, engenharia reversa e arquitetura do executável `agy` (`/home/julio_regino/.local/bin/agy`).

O `agy` é um harness agêntico compilado em **Go** (`v1.3.1`) que combina um motor autônomo de execução de ferramentas locais e chamadas remotas de modelos de linguagem com uma interface de terminal construída em **Bubble Tea v2**.

---

## 1. Estrutura e Divisão das Especificações

A documentação detalhada do `agy` está dividida em 3 subpáginas técnicas especializadas:

| Subpágina | Escopo Principal | Tópicos Cobertos |
| :--- | :--- | :--- |
| **[[Agy-Architecture]]** | **Arquitetura Geral & Protocolo** | Identificação do binário ELF Go, os 3 modos de operação (Interativo, Headless `stream-json` e Batch), especificação dos payloads NDJSON no `stdin` e `stdout` (`init`, `step_update`, `result`), liderança de Process Group (`setpgid`) e cancelamento via sinais POSIX (`killpg`). |
| **[[Agy-Backend]]** | **Motor de Execução (Cortex)** | Ciclo de vida do turno (*the agentic loop*), montagem de contexto (`promptcacheorder`), invocação gRPC via `JetskiRemoteAgentProxyService`, execução de ferramentas locais (terminal sandbox, filesystem, CDP web, subagentes e MCP), segurança com *Policy Guardian*, e banco de dados SQLite (`conversation_summaries.db`). |
| **[[Agy-UI]]** | **Interface de Terminal (TUI)** | Catálogo completo dos 48 modelos visuais Bubble Tea (`RootModel`, `ConversationModel`, `PromptModel`, modais), mapeamento de atalhos por escopos (Global, Vim Insert, Vim Normal), mecânica de edição do `EditArea` (graphemes, atomic ranges `@`), sistema de viewport (`InlineStrategy` vs `AltScreenStrategy`), 8 paletas de cores (Lip Gloss v2) e máquina de estados de modais (`UIPhase`). |

---

## 2. Resumo Executivo das Camadas

### A. Protocolo e Integração Headless
- O `agy` desacopla a interface de usuário de seu motor através do modo `--input-format stream-json --output-format stream-json`.
- A entrada (`stdin`) exige payloads NDJSON com o discriminador `"event": "user"`.
- Comandos iniciados com `/` (*slash commands*) são de responsabilidade da camada cliente e rejeitados no stream de entrada.
- A saída (`stdout`) emite deltas parciais de texto com telemetria contínua de tokens (`input_tokens`, `output_tokens`, `thinking_tokens`, `cache_read_tokens`).
- *Consulte o detalhamento completo em:* **[[Agy-Architecture]]**

### B. Orquestração e Ferramentas (Backend)
- O núcleo backend é denominado **Cortex** (`google3/third_party/jetski/cortex`).
- Gerencia o histórico da sessão em disco sob `~/.gemini/antigravity-cli/` utilizando SQLite com WAL para indexação de conversas.
- O loop agêntico intercepta chamadas de ferramentas (*tool calls*), avalia os riscos através do *Policy Guardian*, executa a operação localmente e retroalimenta o modelo de linguagem até a finalização do turno.
- *Consulte o detalhamento completo em:* **[[Agy-Backend]]**

### C. Apresentação e Interação (Frontend TUI)
- Construído sobre o paradigma Elm/TEA (Bubble Tea v2) com `RootModel` como orquestrador mestre.
- Fornece suporte nativo a dois modos de viewport: fluxo contínuo no terminal (`InlineStrategy`) ou tela cheia dedicada (`AltScreenStrategy`).
- Implementa um editor multiline robusto (`EditArea`) com suporte a modos Vim e autocompletes inteligentes (`/` para comandos e `@` para arquivos/contexto).
- *Consulte o detalhamento completo em:* **[[Agy-UI]]**

---

## 3. Subpáginas Detalhadas
- [[Agy-Architecture]]: Especificação da Arquitetura Geral e Protocolo `stream-json`.
- [[Agy-Backend]]: Especificação do Motor Cortex, Ciclo de Turnos e Ferramentas.
- [[Agy-UI]]: Dossiê Técnico da TUI, Modelos Bubble Tea, Keybindings e Viewports.
