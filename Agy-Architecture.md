# Arquitetura Geral do Antigravity CLI (`agy`)

## 1. Visão Geral do Sistema
O **Antigravity CLI** (`agy`) é um binário único compilado em **Go** (projeto interno `jetski/cli`), estruturado em duas camadas desacopláveis:
1. **Camada de Apresentação (Frontend):** Responsável pela interação visual no terminal, dividida entre uma interface TUI interativa nativa (baseada em **Bubble Tea v2**) e um despachador de streaming estruturado (**`printmode`**).
2. **Camada de Orquestração do Agente (Backend):** Responsável pelo ciclo de vida dos turnos, despacho de chamadas para os modelos de inteligência artificial, execução segura de ferramentas locais e persistência de sessões no disco.

---

## 2. Mapa Técnico da Arquitetura Geral

```mermaid
graph TD
    subgraph ENTRADA["Entrada e Controle"]
        User["Usuário / Terminal"] -->|Digitação ou Pipe| InputRouter["Roteador de Inicialização"]
        Driver["Frontal / Harness Externo"] -->|STDIN NDJSON| InputRouter
    end

    subgraph FRONTEND["Camada de Apresentação (Frontend)"]
        InputRouter -->|Modo Interativo Padrão| TUI["TUI Nativa (Bubble Tea v2)"]
        InputRouter -->|--output-format stream-json| Headless["Despachador Headless (printmode)"]
        
        subgraph TUI_MODELS["Modelos Visuais (TEA)"]
            Root["RootModel"]
            Conv["ConversationModel"]
            Input["EditArea / PromptModel"]
            Suggest["SuggestionModel (/ e @)"]
            Modals["SelectorModel / DiffModel / AskQuestion"]
            Root --> Conv
            Root --> Input
            Root --> Suggest
            Root --> Modals
        end
        TUI --> TUI_MODELS
    end

    subgraph CORE["Motor de Orquestração (Backend)"]
        Headless -->|Eventos de Turno| Session["Session & Turn Runner"]
        TUI_MODELS -->|Ações do Usuário| Session
        
        Session --> Trajectory["Gerenciador de Trajetória e Contexto"]
        Session --> ToolDispatcher["Despachador de Ferramentas (Tool Engine)"]
    end

    subgraph TOOLS["Execução de Ferramentas Locais"]
        ToolDispatcher --> Shell["Terminal Sandbox (run_command)"]
        ToolDispatcher --> FileSystem["Workspace FS (view, write, replace)"]
        ToolDispatcher --> Subagents["Subagentes & Tarefas em Background"]
        ToolDispatcher --> MCP["Servidores MCP (Model Context Protocol)"]
    end

    subgraph STORAGE["Persistência Local (~/.gemini/antigravity-cli/)"]
        Session --> SQLite["SQLite (conversation_summaries.db)"]
        Session --> History["Histórico de Prompts (history.jsonl)"]
        Session --> Brain["Artefatos e Logs (brain/ID/)"]
        Session --> Config["Configurações (settings.json)"]
    end

    subgraph CLOUD["Comunicação Remota (Serviços de IA)"]
        Session -->|gRPC / HTTP2 WebChannel| AIPlatform["Google AI / Gemini Platform"]
    end

    Headless -->|STDOUT NDJSON| Driver
```

---

## 3. Divisão Estrutural das Camadas

### A. Camada de Apresentação (Frontend)
- **Modo TUI Interativo (Nativo):** Implementa o paradigma TEA (*The Elm Architecture*) em Go via Bubble Tea v2. Possui um modelo raiz (`RootModel`) que delega eventos para modelos filhos de mensagens (`ConversationModel`), buffer de digitação (`EditArea`), pop-ups flutuantes (`SuggestionModel`) e caixas de diálogo modais (`SelectorModel`, `DiffModel`, `AskQuestionModel`).
- **Modo Headless / Integração (`printmode`):** Desativa a renderização TUI e ativa o `streamJSONEmitter`. Consome mensagens estruturadas do `stdin` e devolve um fluxo contínuo de eventos NDJSON no `stdout` (`init`, `step_update`, `result`).

### B. Camada de Orquestração (Core / Backend)
- **Gerenciador de Sessão (`session`):** Mantém o estado da conversa ativa, atribuindo um identificador único de sessão (`conversation_id`).
- **Ciclo de Turnos:** Despacha o histórico acumulado e o novo prompt para a API do modelo de linguagem, orquestra a recepção dos tokens de resposta e executa rodadas subsequentes quando ferramentas são acionadas.
- **Roteamento de Slash Commands:** Comandos utilitários locais iniciados com `/` (como `/help`, `/model`, `/effort`) são processados exclusivamente no contexto do cliente TUI interativo e não trafegam como prompts para o modelo remoto.

### C. Camada de Ferramentas Locais (Tools Engine)
- Executa ações diretamente no sistema operacional e no diretório de trabalho (`cwd`):
  - **Comandos de Terminal:** Execução não-bloqueante e gerenciamento de processos em background (`run_command`, `send_command_input`).
  - **Sistema de Arquivos:** Leitura, criação e edição atômica de arquivos dentro do workspace ativo.
  - **Extensibilidade e Protocolos:** Suporte nativo a ferramentas expostas por servidores MCP (*Model Context Protocol*) e instanciação de subagentes com espaços de trabalho compartilhados ou isolados.

### D. Camada de Armazenamento Local
- O binário mantém seu estado operacional no diretório do usuário (`~/.gemini/antigravity-cli/`):
  - **`conversation_summaries.db`:** Banco de dados SQLite com modo WAL para indexação e recuperação rápida de históricos de conversa.
  - **`history.jsonl`:** Registro linear de todos os comandos e prompts submetidos.
  - **`conversations/` & `brain/`:** Armazenamento em disco das trajetórias completas dos turnos, artefatos gerados e logs de tarefas assíncronas.
  - **`settings.json`:** Arquivo JSON com configurações persistentes de modelos, permissões e parâmetros do usuário.

### E. Camada de Comunicação Remota
- Conexão autenticada via credenciais OAuth (`antigravity-oauth-token`) com a infraestrutura de inteligência artificial da Google através de canais gRPC / HTTP2 de baixa latência para streaming de respostas.
