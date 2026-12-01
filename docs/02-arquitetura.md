# 02 — Arquitetura

## Visão de contexto

Um único aplicativo full-stack (SSR + server functions) roda em container na AWS. Banco, autenticação, storage e
realtime ficam no Supabase; a IA é chamada direto na API da OpenAI, sem SDK nem gateway intermediário.

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart LR
    U["Jovem no celular (navegador)"]
    subgraph AWS["Conta AWS (região us-west-2)   "]
        CF["CloudFront (HTTPS na borda)"]
        ALB["Application Load Balancer"]
        ECS["ECS Fargate: app TanStack Start em Node 22"]
        SCH["EventBridge Scheduler (de hora em hora)"]
        LBD["Lambda gatilho do cron"]
        SM["Secrets Manager"]
    end
    subgraph SUPA["Supabase   "]
        AUTH["Auth (anônimo, e-mail e senha, OAuth)"]
        PG["Postgres com RLS"]
        ST["Storage privado (anexos e PDFs)"]
        RT["Realtime (mensagens e rascunho)"]
    end
    OAI["OpenAI: Chat Completions e Whisper"]

    U -->|HTTPS| CF --> ALB --> ECS
    U <-->|"sessão e realtime"| AUTH
    U <--> RT
    ECS --> PG
    ECS --> ST
    ECS --> OAI
    SCH --> LBD -->|"POST autenticado"| ECS
    SM -.->|"segredos injetados"| ECS
    SM -.->|"token do cron"| LBD

    class U canal
    class CF,ALB,SCH,RT infra
    class ECS destaque
    class LBD app
    class SM,AUTH seg
    class PG,ST dados
    class OAI ia
    style AWS fill:#F1F5F9,stroke:#475569,stroke-width:1.5px,color:#0F172A
    style SUPA fill:#FFFBEB,stroke:#D97706,stroke-width:1.5px,color:#78350F
    classDef canal fill:#E0F2FE,stroke:#0284C7,color:#0C4A6E,stroke-width:1.5px
    classDef app fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:1.5px
    classDef dados fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:1.5px
    classDef ia fill:#F3E8FF,stroke:#9333EA,color:#581C87,stroke-width:1.5px
    classDef infra fill:#E2E8F0,stroke:#475569,color:#0F172A,stroke-width:1.5px
    classDef seg fill:#FEE2E2,stroke:#DC2626,color:#7F1D1D,stroke-width:1.5px
    classDef destaque fill:#4F46E5,stroke:#312E81,color:#FFFFFF,stroke-width:2px
```

## Componentes

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart TB
    subgraph CLIENTE["Navegador (React 19)   "]
        R1["Rotas file-based (TanStack Router)"]
        R2["Chat: gravador de áudio, anexos, botões rápidos, barra de progresso"]
        R3["Hook de auth e hook de telemetria"]
        MW1["Middleware cliente: injeta o token em toda server function"]
    end
    subgraph SERVIDOR["Servidor Node (container)   "]
        ENTRY["Entry HTTP próprio: checagem de saúde, varredura de enriquecimento, estáticos com cache imutável"]
        SSR["SSR do TanStack Start"]
        MW2["Middleware servidor: valida o JWT do Supabase"]
        SF["Server functions: sessões, chat, anexos, leads, PDF, conta, perfis, enriquecimento, telemetria"]
        ORQ["Orquestrador do agente (somente servidor)"]
        PURO["Módulos puros testados: normalização e merge do currículo, alocação de bullets, classificação geográfica, log"]
        ADM["Cliente service role (somente arquivos .server)"]
        USR["Cliente do usuário (sujeito a RLS)"]
    end
    R1 --> SSR
    R2 --> MW1 --> SF
    SF --> MW2
    SF --> ORQ
    SF --> PURO
    SF --> USR
    SF --> ADM
    ORQ --> USR
    ENTRY --> SSR

    class R1,R2,R3 canal
    class MW1,MW2,ADM,USR seg
    class ENTRY,SSR,SF,PURO app
    class ORQ destaque
    style CLIENTE fill:#F0F9FF,stroke:#0284C7,stroke-width:1.5px,color:#0C4A6E
    style SERVIDOR fill:#F0FDF4,stroke:#16A34A,stroke-width:1.5px,color:#14532D
    classDef canal fill:#E0F2FE,stroke:#0284C7,color:#0C4A6E,stroke-width:1.5px
    classDef app fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:1.5px
    classDef seg fill:#FEE2E2,stroke:#DC2626,color:#7F1D1D,stroke-width:1.5px
    classDef destaque fill:#4F46E5,stroke:#312E81,color:#FFFFFF,stroke-width:2px
```

| Componente | Responsabilidade |
|---|---|
| Entry HTTP Node | Servidor `http` próprio que adapta requisições Node para `Request`/`Response` web, responde `/healthz`, expõe o endpoint do cron, serve estáticos com bloqueio de path traversal, aplica headers de segurança e faz graceful shutdown |
| SSR + server functions | Renderização no servidor e RPC tipado (`createServerFn`) com validação por zod em toda entrada |
| Middlewares de auth | No cliente, anexam o token da sessão a toda chamada; no servidor, validam o JWT e entregam ao handler um cliente Supabase do próprio usuário (passa pelo RLS) |
| Cliente service role | Usado só onde o RLS precisa ser contornado de forma legítima (leads, prova de consentimento, logs de auditoria); vive em arquivos com sufixo `.server` para nunca entrar no bundle do navegador |
| Orquestrador | Conduz a entrevista, extrai dados para o rascunho e detecta sinais de menoridade (detalhes em [10](10-agente-de-ia.md)) |
| Módulos puros | Lógica sem I/O, consolidada em fonte única e coberta por testes de caracterização |
| Supabase Realtime | Empurra mensagens novas e mudanças do rascunho para a interface do chat |

## Fluxo principal: um turno de conversa

```mermaid
sequenceDiagram
    autonumber
    box rgb(224,242,254) Navegador
        participant U as Usuário
        participant FE as Frontend
    end
    box rgb(220,252,231) Servidor
        participant SF as Server function do chat
        participant RL as Rate limit por sessão
        participant OR as Orquestrador
    end
    box rgb(254,243,199) Supabase
        participant DB as Postgres
    end
    box rgb(243,232,255) IA
        participant AI as OpenAI
    end

    U->>FE: digita ou toca num botão
    FE->>SF: mensagem + token
    SF->>DB: confere status da sessão (bloqueada?)
    SF->>RL: conta mensagens na janela de 60 min
    alt botão de caminho fixo
        SF->>DB: grava resposta pronta, sem IA
    else turno livre
        SF->>OR: executa turno
        OR->>DB: últimas 12 mensagens + resumo + rascunho
        OR->>AI: prompt estável em cache + contexto, saída em JSON Schema estrito
        AI-->>OR: mensagem, tipo, botões, dados extraídos, ação sugerida
        OR->>DB: merge no rascunho e grava resposta
    end
    DB-->>FE: realtime entrega a nova mensagem
    FE-->>U: bolha + botões (ou resumo, ou bloqueio)
```

## Fluxo: anexo (foto, PDF ou áudio)

```mermaid
sequenceDiagram
    autonumber
    box rgb(224,242,254) Navegador
        participant FE as Frontend
    end
    box rgb(220,252,231) Servidor
        participant SF as Server function de anexos
        participant OR as Orquestrador
    end
    box rgb(254,243,199) Supabase
        participant ST as Storage privado
    end
    box rgb(243,232,255) IA
        participant AI as OpenAI
    end

    FE->>ST: upload em pasta do próprio usuário e sessão
    FE->>SF: caminho + tipo MIME + legenda
    SF->>SF: valida posse do caminho, rejeita "..", normaliza MIME
    SF->>ST: baixa o arquivo com credencial de servidor
    alt áudio
        SF->>AI: Whisper, transcrição literal em pt
    else imagem ou PDF
        SF->>AI: modelo multimodal, extração fiel
        opt erro ou resposta vazia na leitura de PDF
            SF->>AI: nova tentativa com modelo de outra família
        end
    end
    SF->>OR: mensagem com o texto extraído anexado
    OR-->>FE: agente comenta o anexo e segue a entrevista
```

## Fluxo: gate final, PDF e enriquecimento

```mermaid
sequenceDiagram
    autonumber
    box rgb(224,242,254) Navegador
        participant U as Usuário
        participant FE as Gate final
    end
    box rgb(220,252,231) Servidor
        participant LD as Server function de lead
        participant PDF as Server function de PDF
        participant EN as Enriquecimento
    end
    box rgb(254,243,199) Supabase
        participant AU as Supabase Auth
        participant DB as Postgres e Storage
    end

    U->>FE: nome, WhatsApp, e-mail, consentimento
    opt quer criar conta
        FE->>AU: converte a sessão anônima (mesmo uid)
    end
    FE->>LD: cria lead
    LD->>DB: grava lead, origem do consentimento e nova linha no histórico append-only
    FE->>PDF: gerar currículo
    PDF->>PDF: redator por IA lapida resumo e bullets (só fatos do rascunho, timeout 25 s)
    PDF->>PDF: diagramação determinística em pdf-lib
    PDF->>DB: upload e URL assinada de 7 dias
    PDF-->>U: download do PDF
    FE-)EN: dispara enriquecimento (sem esperar)
    EN->>DB: só com consentimento efetivo grava o perfil de marketing, sem consentimento apaga
```

## Implantação

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart TB
    subgraph GH["GitHub   "]
        PR["Pull request"] --> CI["CI: lint, typecheck, testes, build"]
        MAIN["Push na main"] --> CD["Workflow de deploy"]
    end
    subgraph AWS["AWS us-west-2   "]
        OIDC["Provedor OIDC + role de deploy restrita ao repositório e à main"]
        ECR["ECR com scan na entrada"]
        subgraph VPC["VPC dedicada, duas AZs   "]
            subgraph PUB["Subnets públicas   "]
                ALB["ALB :80 (origem do CloudFront)"]
                T1["Task Fargate 1 vCPU / 2 GB"]
                T2["Tasks extras (autoscale até 10)"]
            end
        end
        CF["CloudFront: HTTPS, HTTP/2 e HTTP/3, cache só em /assets"]
        LOGS["CloudWatch Logs (30 dias) + alarmes + SNS"]
        BUD["AWS Budgets (limite de alerta e limite máximo)"]
    end
    CD -->|"assume role via OIDC"| OIDC
    CD -->|"build e push da imagem sha + latest"| ECR
    CD -->|"nova revisão da task definition e espera estabilizar"| T1
    ECR --> T1
    CF --> ALB --> T1
    ALB --> T2
    T1 --> LOGS

    class PR canal
    class CI,OIDC seg
    class MAIN destaque
    class CD,ECR,ALB,CF infra
    class T1,T2 app
    class LOGS,BUD obs
    style GH fill:#F1F5F9,stroke:#475569,stroke-width:1.5px,color:#0F172A
    style AWS fill:#F1F5F9,stroke:#475569,stroke-width:1.5px,color:#0F172A
    style VPC fill:#F1F5F9,stroke:#475569,stroke-width:1.5px,color:#0F172A
    style PUB fill:#F0FDF4,stroke:#16A34A,stroke-width:1.5px,color:#14532D
    classDef canal fill:#E0F2FE,stroke:#0284C7,color:#0C4A6E,stroke-width:1.5px
    classDef app fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:1.5px
    classDef infra fill:#E2E8F0,stroke:#475569,color:#0F172A,stroke-width:1.5px
    classDef seg fill:#FEE2E2,stroke:#DC2626,color:#7F1D1D,stroke-width:1.5px
    classDef obs fill:#CCFBF1,stroke:#0D9488,color:#134E4A,stroke-width:1.5px
    classDef destaque fill:#4F46E5,stroke:#312E81,color:#FFFFFF,stroke-width:2px
```

Detalhes de rede, sizing e eficiência de custo em [05](05-infraestrutura-e-deploy.md).

## Decisões estruturais

| Decisão | Motivo |
|---|---|
| Server functions do próprio framework em vez de Edge Functions separadas | Um só deploy, tipagem de ponta a ponta e a mesma camada de middleware para todo RPC |
| RLS habilitado em todas as tabelas; tabelas sensíveis sem nenhuma policy | O navegador só enxerga o que é do próprio usuário; leads, prova de consentimento e perfis de marketing só são acessíveis pelo servidor |
| Convenção de nome de arquivo (`.server`, `.functions`) como fronteira de bundle | Impede que a credencial que ignora RLS vaze para o cliente; o *import protection* do framework reforça a regra |
| Realtime para o chat | A interface reage a mensagens e ao rascunho sem polling |
| PDF diagramado sem IA | Layout previsível, latência baixa e risco zero de conteúdo inventado na diagramação; a IA só redige textos a partir de fatos já coletados |
| Endpoint HTTP próprio para o cron | O agendador externo chama um POST autenticado; o app não depende de recurso de agendamento do runtime |
| App sem estado em memória entre requisições | Permite escalar tasks horizontalmente atrás do ALB sem afinidade de sessão |
