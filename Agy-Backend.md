# Especificação do Backend do Antigravity CLI (`agy`)

Documento técnico de referência sobre o funcionamento interno, arquitetura agêntica, ciclo de execução de turnos, subsistema de ferramentas e persistência local do motor de backend do `agy`.

---

## 1. Identificação do Núcleo Backend: O Motor "Cortex"

O núcleo operacional de inteligência e orquestração do `agy` é internamente denominado **Cortex** (namespace `google3/third_party/jetski/cortex/...`).

### Características Estruturais
- **Linguagem e Runtime:** Compilado em Go com concorrência massiva baseada em goroutines e channels assíncronos.
- **Papel do Cortex:** Atua como um *Agentic Harness* autônomo. Ele gerencia o estado da conversa, despacha prompts para modelos de linguagem remotos (LLMs), processa streaming de tokens, executa ferramentas locais no sistema operacional, resolve políticas de segurança e grava o estado e artefatos no disco.

---

## 2. O Ciclo de Execução de um Turno (The Agentic Loop)

Quando um prompt chega ao backend (seja pela TUI interativa ou pelo pipe `stdin` em modo `stream-json`), o Cortex executa o seguinte fluxo determinístico:

### A. Recepção e Validação do Prompt
1. O despachador (`printmode.session` ou controlador TUI) recebe a mensagem do usuário.
2. Comandos locais iniciados com barra (`/`) são interceptados antes do envio para o motor remoto.
3. Se o texto for um prompt real, ele é empacotado no histórico da sessão ativa (`conversation_id`).

### B. Montagem do Contexto (Context Assembly)
O Cortex compila o payload da requisição incorporando:
1. **System Prompt Dinâmico:** Instruções do agente ativo, persona, restrições operacionais e regras comportamentais.
2. **Regras Globais e Locais:** Carrega regras de usuário em `~/.gemini/` e regras específicas do repositório (ex.: `AGENTS.md` ou regras de projeto).
3. **Catálogo de Ferramentas:** Schemas JSON das ferramentas nativas habilitadas e ferramentas dinâmicas descobertas via MCP.
4. **Histórico da Trajetória:** Mensagens anteriores, saídas de ferramentas já executadas e contexto acumulado.
5. **Prompt Cache Order (`cortex/.../promptcacheorder`):** Reordenação de blocos de contexto estáticos (instruções e regras) no início do prompt para maximizar acertos de cache (*prompt cache hits*) nos servidores do modelo.

### C. Invocação Remota do Modelo (Model Dispatch)
1. O Cortex abre uma conexão gRPC bidirecional sobre HTTP/2 com o serviço `JetskiRemoteAgentProxyService` (`google.gca.aicode.v1main`).
2. A requisição utiliza credenciais OAuth lidas de `~/.gemini/antigravity-cli/antigravity-oauth-token`.
3. O modelo remoto começa a gerar a resposta em streaming de chunks de protocolo.

### D. Streaming de Deltas e Acúmulo de Tokens
1. O componente `cortex/accumulator` intercepta os chunks recebidos da rede.
2. Emite eventos `step_update` com `state: ACTIVE` e o fragmento textual em `text_delta`.
3. Contabiliza tokens parciais (`input_tokens`, `output_tokens`, `thinking_tokens`, `cache_read_tokens`).

### E. Detecção de Tool Calls e Execução
Se a resposta do modelo incluir uma chamada de função (*function call* / *tool call*):
1. **Interceptação de Segurança (Policy Guardian):** O componente `cortex/policyguardian` / `policyguardianv2` avalia o comando contra perfis de risco determinísticos.
2. **Resolução de Permissão:** 
   - Se o modo de permissão for `always-proceed` (padrão em headless ou com `--dangerously-skip-permissions`), a execução ocorre imediatamente.
   - Caso contrário, pausa o loop e emite solicitação de confirmação ao usuário.
3. **Execução Local:** A ferramenta correspondente é acionada (ex.: execução de comando no shell ou escrita de arquivo).
4. **Captura do Resultado:** O output (stdout, stderr, conteúdo de arquivo ou status de erro) é normalizado e empacotado como um novo passo na trajetória.
5. **Retroalimentação (Re-invocation):** O resultado da ferramenta é reenviado ao modelo de linguagem como uma resposta de função (`tool_result`), iniciando uma nova rodada interna de geração.

### F. Fechamento do Turno (`result`)
Quando o modelo encerra sua resposta sem novas chamadas de ferramentas:
1. O Cortex consolida a resposta final.
2. Salva o snapshot da conversa no disco (`conversations/` e banco SQLite).
3. Emite o evento final `result` com o status (`SUCCESS`/`ERROR`), telemetria agregada de tokens e tempo total de duração.

---

## 3. Subsistema de Ferramentas Nativas (Tools Engine)

O Cortex fornece um conjunto rico de ferramentas integradas que expõe para o modelo:

### A. Terminal e Processos
- **`run_command`:** Executa comandos bash/shell no sistema operacional. Suporta comandos com término rápido e processos em background.
- **`command_status` & `send_command_input`:** Monitoramento e envio de entrada (`stdin`) para comandos em execução em background.
- **`manage_task`:** Lista, cancela (`kill`) ou consulta tarefas de terminal em execução.

### B. Sistema de Arquivos (Workspace I/O)
- **`view_file`:** Leitura de arquivos com paginação de linhas (1-indexed) e limite de bytes de segurança (máximo de 46.080 bytes por chamada com suporte a offset).
- **`write_to_file`:** Criação ou sobrescrita atômica de arquivos.
- **`replace_file_content`:** Edição cirúrgica de blocos contíguos de código com validação de correspondência exata para evitar corrupção de arquivos.
- **`list_dir` & `grep_search` / `find_by_name`:** Navegação estruturada e busca rápida no diretório de trabalho.

### C. Navegação e Automação Web
- Gerenciado via `browser_pb` e CDP (*Chrome DevTools Protocol*):
  - `open_browser_url`, `read_browser_page`, `browser_click_element`, `browser_input`, `capture_browser_screenshot`.

### D. Orquestração de Subagentes e Tarefas Paralelas
- Gerenciado por `cortex/agentmanager` (`LocalAgentManager`):
  - `invoke_subagent`: Dispara subagentes assíncronos especializados com contextos isolados. Suporta modos de workspace:
    - `inherit`: Compartilha o workspace do agente pai.
    - `branch`: Cria um branch isolado via Git worktree (`git worktree add`).
    - `share`: Compartilha o repositório sem duplicar armazenamento.
  - `manage_subagents`: Lista e encerra subagentes em execução.
  - `send_message`: Barramento interno de mensagens inter-agentes.

### E. Model Context Protocol (MCP)
- Módulos `cortex/providers/mcp` e `cli/mcp`.
- Atua como cliente MCP oficial:
  - Conecta-se a servidores MCP locais via transporte `stdio` (subprocesso) ou remotos via HTTP/SSE.
  - Descobre ferramentas e recursos dinamicamente no boot (`list_resources`, `call_mcp_tool`).
  - Registra as ferramentas descobertas no catálogo do Cortex com validação de schema JSON.

---

## 4. Subsistema de Segurança: Policy Guardian e Permissões

O Cortex implementa uma camada determinística de segurança para prevenir execuções destrutivas:

### A. Policy Guardian (`cortex/policyguardian`)
- Analisa sintaticamente comandos antes da execução no terminal.
- Detecta padrões destrutivos (como `rm -rf /`, comandos perigosos contra bases de dados, modificações indevidas no sistema operacional).
- Classifica ações em níveis de severidade (baixo, médio, crítico) e bloqueia comandos que violem a política estipulada pelo usuário.

### B. Modos de Permissão
- **`always-proceed`:** Permite que ferramentas de leitura, escrita e terminal rodem sem prompt modal bloqueante.
- **`ask_permission` / `ask_custom_permission`:** Pausa o loop de execução e aguarda confirmação do operador humano.
- **Terminal Sandbox:** Opção de isolamento estrito via containers ou restrições de ambiente (`--sandbox`).

### C. Sistema de Hooks de Ciclo de Vida
O Cortex suporta ganchos configuráveis em JSON (`cortex/customization/hooks`):
- `prehooks` / `posthooks`: Disparados antes e depois de cada turno do agente.
- `pretoolhooks` / `posttoolhooks`: Disparados imediatamente antes e após a execução de ferramentas específicas.
- `stophooks`: Disparados quando a sessão é interrompida ou concluída.

---

## 5. Subsistema de Persistência e Armazenamento Local

O backend centraliza seus dados estruturados sob o diretório `~/.gemini/antigravity-cli/`:

```text
~/.gemini/antigravity-cli/
├── conversation_summaries.db      # Banco SQLite (GORM) indexando conversas
├── conversation_summaries.db-wal  # Log de Write-Ahead do SQLite
├── conversation_summaries.db-shm  # Memória compartilhada do SQLite
├── history.jsonl                  # Histórico linear dos prompts do usuário
├── conversations/                 # Trajetórias completas e snapshots de turnos
├── brain/                         # Artefatos, tarefas e logs por conversation_id
│   └── <UUID>/
│       ├── .system_generated/
│       │   ├── logs/transcript.jsonl
│       │   └── tasks/             # Logs de comandos em background
│       ├── scratch/               # Scripts temporários gerados pelo agente
│       └── *.md                   # Documentos e artefatos de entrega
├── settings.json                  # Configurações do usuário, modelos e chaves
└── antigravity-oauth-token        # Credencial OAuth para autenticação em nuvem
```

### Características do Armazenamento SQLite:
- Gerenciado via GORM em Go com a string de conexão:
  `file:%s?mode=rw&_synchronous=NORMAL&_busy_timeout=5000`
- Utiliza modo WAL (*Write-Ahead Logging*) para permitir leituras concorrentes em alta velocidade enquanto o motor grava deltas de turnos em segundo plano.

---

## 6. Provedores Remotos e Roteamento de Modelos

### A. Integração de Nuvem
O Cortex não executa os pesos neurais dos modelos localmente. Toda geração de linguagem ocorre via chamadas autenticadas para a infraestrutura de IA da Google:
- **Gemini Developer API:** Para instâncias públicas e desenvolvimento padrão.
- **Vertex AI & Enterprise Agent Platform:** Para instâncias corporativas com suporte a VPC e isolamento de dados.

### B. Resolução de Modelos (`modelresolver` / `modelrouter`)
- Resolve identificadores de modelos (ex.: `gemini-3.8-flash-high`, `claude-sonnet-5-5-high`).
- Mapeia o parâmetro `--effort` para configurações internas de orçamento de pensamento (*thinking budget tokens*):
  - `low`: Mínimo raciocínio estendido, menor latência.
  - `medium`: Raciocínio intermediário equilibrado.
  - `high` / `xhigh` / `max`: Raciocínio profundo para tarefas de arquitetura e refatoração complexa.
