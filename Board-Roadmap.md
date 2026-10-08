# Visão e Objetivos do Frontal

## 1. Visão Geral
Construir um harness TUI em **Rust** para o Antigravity CLI (`agy`), consumindo seu protocolo headless `stream-json` via pipes assíncronos (`stdin`/`stdout`).

O projeto busca aliar a simplicidade, fluidez e estabilidade de execução do `agy` com recursos visuais e ergonômicos superiores de um harness moderno (como OpenCode e Claude Code).

---

## 2. Meta do Projeto (Onde Queremos Chegar)
- **Performance Nativa:** Execução em *immediate-mode* com Rust e Ratatui, garantindo 60 FPS e zero lag no consumo de streaming de tokens.
- **Viewport Estável:** Ocupação total e controlada do terminal sem "empurrar" linhas ou poluir o scrollback do emulador.
- **Estruturação Visual:** Separação clara entre mensagens do usuário, respostas do assistente, raciocínio colapsável (*thoughts*) e execuções de ferramentas (*tool calls*).
- **Múltiplas Sessões:** Gerenciamento nativo de abas de conversação independentes.
- **Navegação Dinâmica:** Modais centralizados flutuantes para alternância de modelo, esforço de raciocínio e diffs.

---

## 3. Ponto de Partida: Equiparação Técnica com o `agy`
Antes de adicionar camadas visuais complexas, o foco inicial é atingir paridade técnica e funcional mínima com a estabilidade do `agy`:
1. **Engenharia Reversa e Protocolo:** Analisar a fundo a estrutura de payloads, eventos e sinais enviados e recebidos pelo binário do `agy` em modo `stream-json`.
2. **Subprocesso e IPC:** Orquestrar o ciclo de vida do processo de forma robusta e assíncrona, tratando cancelamentos (`Ctrl+C`), encerramento de turnos e pipes não-bloqueantes.
3. **Interface Funcional Inicial:** Um cliente básico em terminal que permita digitar prompts, despachar turnos e exibir respostas de forma contínua e sem travamentos.
