# Especificação Técnica e Arquitetura do Antigravity CLI (`agy`)

Documento de referência técnica para consumo por agentes e desenvolvedores sobre o funcionamento interno, protocolo de comunicação, execução de subprocesso e armazenamento local do binário `agy`.

---

## 1. Identificação do Binário e Runtime
- **Caminho Padrão no Ambiente:** `/home/timexp/.local/bin/agy` (ou acessível via `$PATH`).
- **Formato:** Executável nativo ELF 64-bit LSB (x86-64), dinamicamente linkado, compilado em **Go** (versão `1.4.7`).
- **Namespace Interno no Go:** `google3/third_party/jetski/cli/...` (módulos centrais: `printmode`, `keybindings`, `editing`, `model`, `backend`).
- **Framework de TUI Embutido:** Bubble Tea v2 (`charm_land/bubbletea/v/v2/tea`) utilizado exclusivamente quando iniciado em modo interativo de terminal.

---

## 2. Modos de Operação do Executável

O executável opera em três modos distintos controlados por flags de linha de comando:

### A. Modo Interativo (TUI Padrão)
- **Invocação:** `agy` (sem flags de formatação).
- **Comportamento:** Assume o terminal em modo alternado (*alternate-screen*), desenhando a interface interativa com Bubble Tea v2, com renderização própria de chat, editor multiline e pop-ups.

### B. Modo Headless Streaming (`stream-json`)
- **Invocação:**
  ```bash
  agy --input-format stream-json --output-format stream-json \
    [--conversation <UUID>] \
    [--project <ID>] \
    [--model <MODEL>] \
    [--effort <low|medium|high|xhigh|max>] \
    [--mode <accept-edits|auto|plan>] \
    [--dangerously-skip-permissions]
  ```
- **Comportamento:** A TUI interna é totalmente desativada. O executável passa a ler comandos do `stdin` e a emitir eventos no `stdout` no formato Newline-Delimited JSON (NDJSON). O processo permanece aberto em loop aguardando turnos sequenciais.
- **Mecânica de Hot-Respawn (Reconfiguração Dinâmica):** Como as flags de modelo (`--model`), esforço de raciocínio (`--effort`) e modo de execução (`--mode`) só podem ser definidas na inicialização da CLI e não via stream no `stdin`, qualquer alteração realizada pelo usuário durante a sessão ativa (ex.: seleção de outro modelo no menu da TUI) exige que o harness realize um *hot-respawn*:
  1. O harness envia EOF no `stdin` do processo atual e aguarda seu encerramento gracioso via `child.wait()`.
  2. O harness reinicia imediatamente o subprocesso `agy` mantendo o mesmo `--conversation <UUID>`, aplicando os novos parâmetros (`--model`, `--effort`, etc.). O `agy` reconecta à conversa persistida no SQLite (`conversation_summaries.db`) sem perda de histórico.

### C. Modo Print / Batch (Turno Único)
- **Invocação:** `agy -p "<prompt>"` ou `agy --print "<prompt>"` (aceita `--output-format text|json|stream-json`).
- **Comportamento:** Executa estritamente um turno de conversação e encerra o processo devolvendo código de saída zero em sucesso.

---

## 3. Especificação do Protocolo Headless `stream-json`

A integração de harnesses externos (como o Frontal) com o `agy` ocorre exclusivamente através de pipes assíncronos (`stdin`, `stdout`, `stderr`) no modo `stream-json`.

### A. Canal de Entrada (`stdin`)

O `stdin` consome exatamente uma mensagem JSON por linha terminada por quebra de linha (`\n`):

#### 1. Payload de Mensagem de Usuário (Disparo de Turno)
```json
{"event": "user", "message": {"content": "Texto do prompt enviado pelo usuário"}}
```

#### 2. Regras Rígidas de Entrada
- O campo `"event"` é obrigatório. Se ausente, o motor rejeita a entrada com o erro:
  `stream input message is missing the "event" field`.
- Comandos iniciados com `/` (comandos slash locais como `/help`, `/model`, `/effort`, `/diff`) **não podem** ser enviados via `stdin`. O binário rejeita sua execução no stream com o erro:
  `/<cmd> is answered by the CLI itself and is unavailable with --input-format stream-json; run it as its own --print /<cmd> invocation`.
- **Implicação para o Harness:** Todo comando slash deve ser interceptado e tratado localmente pelo Frontal antes de atingir o pipe de entrada do `agy`.

---

### B. Canal de Saída (`stdout`)

O `stdout` emite uma sequência determinística de eventos NDJSON para cada sessão e turno. Cada linha é um objeto JSON autocontido.

#### 1. Evento `init` (Abertura da Sessão)
Emitido uma única vez logo após a inicialização do motor ou conexão com a conversa:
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
- `conversation_id`: Identificador UUID persistente da conversa ativa.
- `init.cwd`: Diretório de trabalho raiz do workspace do projeto.
- `init.tools`: Catálogo de todas as ferramentas disponíveis no runtime para aquele ambiente.
- `init.permission_mode`: Política de execução de ferramentas (`always-proceed` ou confirmação explícita).

#### 2. Eventos `step_update` (Ciclo de Passos e Streaming)
Emitidos continuamente durante o processamento do turno:

- **Início do Passo do Usuário:**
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

- **Delta de Texto do Assistente (Streaming em Tempo Real):**
  ```json
  {
    "event": "step_update",
    "step_update": {
      "conversation_id": "6bd902cf-...",
      "step_index": 1,
      "state": "ACTIVE",
      "step_type": "agent_response",
      "text_delta": "Texto do chunk de resposta gerado"
    }
  }
  ```

- **Raciocínio Interno (*Thoughts*):**
  Quando o modelo emite blocos de raciocínio, `step_type` assume `"thought"` ou deltas específicos de pensamento.

- **Conclusão do Passo com Métricas de Uso:**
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

- **Execução de Ferramentas — Disparo (`state: ACTIVE`):**
  Emitido no momento em que o modelo decide invocar uma ferramenta:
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
          "Path": "/home/timexp/workspace/frontal/README.md",
          "StartLine": 1
        }
      }
    }
  }
  ```

- **Execução de Ferramentas — Conclusão (`state: DONE`):**
  Emitido quando a ferramenta finaliza sua execução local:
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
          "Path": "/home/timexp/workspace/frontal/README.md",
          "StartLine": 1
        },
        "output": "76 lines, 6273 bytes"
      }
    }
  }
  ```
  - `tool_name`: Identificador da ferramenta executada (ex.: `read_file`, `run_command`, `write_to_file`).
  - `tool_info.parameters`: Objeto JSON com os argumentos tipados fornecidos pelo modelo.
  - `tool_info.output`: String contendo o resultado da execução retornado para o modelo.
  - `duration_seconds`: Tempo de execução da ferramenta em segundos.
  - *Nota sobre Permissões:* O uso da flag `--dangerously-skip-permissions` no boot do `agy` garante a execução autônoma das ferramentas pelo motor sem interrupções de confirmação no terminal. Caso omitida, o motor suspende a execução aguardando aprovação explícita.

#### 3. Evento `result` (Conclusão do Turno)
Emitido como o último evento de um turno, indicando que o motor concluiu todas as rodadas e está ocioso aguardando o próximo prompt:
```json
{
  "event": "result",
  "result": {
    "conversation_id": "6bd902cf-...",
    "status": "SUCCESS",
    "response": "Texto integral compilado da resposta final do turno\n",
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
- `status`: `"SUCCESS"` ou `"ERROR"`.
- `response`: Conteúdo textual final agregado do turno.
- `num_turns`: Quantidade acumulada de turnos naquela conversa.
- `usage`: Consolidação total dos tokens consumidos.

---

### C. Canal de Diagnóstico (`stderr`)
- Emite avisos operacionais, mensagens de bootstrap e alertas de contingência (ex.: `warning: conversation "<id>" not found`).
- **Requisito Técnico:** O harness **deve** drenar o pipe do `stderr` de forma assíncrona e contínua em uma tarefa separada para evitar bloqueios de I/O por saturação do buffer de pipe do kernel Linux.

---

## 4. Gerenciamento do Ciclo de Processo e Sinais POSIX

Ao instanciar o `agy` como subprocesso:
1. **Liderança de Process Group (PGID):** O `agy` dispara comandos locais no shell do usuário via ferramentas internas (`run_command`), criando árvores de processos filhos e netos. O processo deve ser iniciado como líder de grupo (`setpgid(0, 0)` no Unix).
2. **Interrupção de Turno (`Ctrl+C`):** Para interromper a geração de um turno ativo sem finalizar a sessão do `agy`, o sinal `SIGINT` deve ser enviado para o Process Group inteiro (`killpg(pgid, SIGINT)`). O motor cancela o turno ativo, emite um evento de erro ou cancelamento gracioso no `stdout` e retorna ao estado de escuta.
3. **Encerramento Limpo (`Shutdown`):** Para fechar o motor:
   - Fechar o canal `stdin` (envio de EOF).
   - Aguardar encerramento gracioso via `child.wait()`.
   - Em caso de timeout (>1s), enviar `SIGTERM` ao PGID, seguido de `SIGKILL` após tolerância adicional.

---

## 5. Estrutura de Diretórios e Persistência Local

O `agy` mantém todo o seu estado operacional, banco de dados, histórico e configurações locais sob o diretório:
`~/.gemini/antigravity-cli/`

### Mapeamento dos Arquivos Críticos:
- `conversation_summaries.db`: Banco de dados SQLite (com arquivos auxiliares `-wal` e `-shm`) que indexa os identificadores de conversas (`conversation_id`), resumos e metadados de histórico.
- `history.jsonl`: Arquivo linear em JSONL contendo todos os comandos e prompts submetidos no terminal pelo usuário.
- `conversations/`: Diretório contendo os snapshots completos das trajetórias de conversação indexadas por ID.
- `brain/<conversation_id>/`: Armazenamento de arquivos de suporte, artefatos gerados pelo agente, arquivos de rascunho (*scratchpad*) e logs operacionais.
- `settings.json`: Configurações persistentes de preferências do usuário, modelos padrão, limites de tokens e credenciais locais.
- `antigravity-oauth-token`: Token de sessão OAuth utilizado pelo binário para autenticação nas APIs de nuvem da Google.

---

## 6. Subcomandos Nativos Úteis para o Harness

O executável disponibiliza subcomandos autônomos que o harness pode invocar para popular interfaces e menus dinâmicos:

| Comando | Saída / Utilidade para o Harness |
| :--- | :--- |
| `agy models` | Lista em stdout todos os modelos remotos disponíveis (ex: `gemini-3.8-flash-high`, `claude-sonnet-5-5-high`) para popular o seletor do `/model`. |
| `agy agents` | Lista agentes especializados cadastrados no ambiente. |
| `agy mcp` | Gerenciador de servidores MCP configurados. |
| `agy --version` | Retorna a versão instalada do binário para verificação de compatibilidade. |
| `agy --help` | Lista todas as flags de inicialização suportadas pelo executável. |
