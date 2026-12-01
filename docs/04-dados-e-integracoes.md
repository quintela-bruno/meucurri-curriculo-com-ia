# 04 — Dados e integrações

O pipeline de dados, das fontes aos destinos:

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart LR
    subgraph f_src["Fontes   "]
        chat(["Conversa: texto e botões"])
        anexo(["Foto, PDF ou áudio"])
        gate(["Gate final: contato e consentimento"])
    end
    subgraph f_tr["Transformação no servidor   "]
        stt["Whisper: transcrição literal"]
        extr["Extração multimodal fiel"]
        orq["Orquestrador: saída em JSON estrito"]
        red["Redator: só fatos do rascunho"]
        diag["Diagramação pdf-lib"]
        enr["Enriquecimento: regras + 1 chamada de LLM"]
    end
    subgraph f_dst["Destinos (Supabase)   "]
        msgs[("sessions e messages")]
        draft[("resume_drafts")]
        st[("Storage privado: anexos e PDFs")]
        leads[("leads + histórico de consentimento")]
        mkt[("marketing_profiles")]
        evt[("product_events anônimos")]
    end
    crm["CRM da empresa (planejado)"]

    chat --> orq
    anexo --> st
    st --> stt & extr --> orq
    orq --> msgs
    orq -->|"merge"| draft
    draft --> red --> diag -->|"URL assinada de 7 dias"| st
    gate --> leads
    leads -->|"só com consentimento efetivo"| enr --> mkt
    leads -.-> crm
    chat & gate -.->|"telemetria de etapa"| evt

    class chat,anexo,gate canal
    class stt,extr,red,enr ia
    class orq destaque
    class diag app
    class msgs,draft,st,leads,mkt,evt dados
    class crm ext
    style f_src fill:#F0F9FF,stroke:#0284C7,stroke-width:1.5px,color:#0C4A6E
    style f_tr fill:#FAF5FF,stroke:#9333EA,stroke-width:1.5px,color:#581C87
    style f_dst fill:#FFFBEB,stroke:#D97706,stroke-width:1.5px,color:#78350F
    classDef canal fill:#E0F2FE,stroke:#0284C7,color:#0C4A6E,stroke-width:1.5px
    classDef app fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:1.5px
    classDef dados fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:1.5px
    classDef ia fill:#F3E8FF,stroke:#9333EA,color:#581C87,stroke-width:1.5px
    classDef ext fill:#F5F5F4,stroke:#78716C,color:#1C1917,stroke-dasharray:4 3
    classDef destaque fill:#4F46E5,stroke:#312E81,color:#FFFFFF,stroke-width:2px
```

## Modelo de dados

Postgres gerenciado pelo Supabase, schema `public`, **RLS habilitado em todas as tabelas**. As tabelas acessadas pelo
navegador têm policies de posse (`auth.uid()` igual ao dono da linha, direto ou via a sessão). As tabelas sensíveis
têm RLS **sem nenhuma policy**: só o servidor, com a credencial de serviço, lê e escreve.

```mermaid
erDiagram
    PROFILES ||--o{ SESSIONS : "possui (opcional)"
    SESSIONS ||--o{ MESSAGES : "contém"
    SESSIONS ||--|| RESUME_DRAFTS : "tem um rascunho"
    SESSIONS ||--o{ LEADS : "gera no gate"
    RESUME_DRAFTS |o--o{ LEADS : "referenciado por"
    SESSIONS |o--o{ MARKETING_CONSENT_HISTORY : "prova de consentimento"
    LEADS |o--o{ MARKETING_CONSENT_HISTORY : "prova de consentimento"
    LEADS ||--o{ DOUBLE_OPTIN_TOKENS : "token de confirmação"
    SESSIONS ||--o| MARKETING_PROFILES : "perfil derivado"
    SESSIONS |o--o{ ACCESS_BLOCKED_LOG : "tentativas bloqueadas"
```

| Tabela | Conteúdo | Acesso | Ao excluir a conta |
|---|---|---|---|
| `sessions` | Sessão de uso: idade declarada, IP, user agent, versões de Termos e Política, status (ativa, bloqueada, concluída), resumo do histórico e quantas mensagens ele cobre | Dono via RLS | Apagada |
| `messages` | Mensagens com tipo (texto, resposta rápida, sim/não, pedido de anexo), botões interativos, texto extraído de anexo ou transcrição | Dono via RLS | Apagadas em cascata |
| `resume_drafts` | Rascunho estruturado: dados pessoais básicos, área-alvo, resumo e listas JSONB de experiências, formação, habilidades e idiomas | Dono via RLS | Apagado em cascata |
| `profiles` | Conta opcional: nome, celular, avatar, método de cadastro | Dono via RLS | Apagado |
| `leads` | Contato do gate final, consentimento inicial e final, origem do consentimento, UTMs | Só servidor | PII removida |
| `marketing_consent_history` | **Append-only.** Cada mudança de consentimento (entrada, gate, double opt-in, revogação) com valor, texto exato apresentado, IP, user agent, versões e data | Só servidor | **Permanece**, com a referência à sessão anulada (`ON DELETE SET NULL`) |
| `marketing_profiles` | Perfil de marketing derivado, uma linha por sessão, só de quem autorizou | Só servidor | Apagado em cascata |
| `double_optin_tokens` | Token único para confirmar marketing depois do PDF, com validade de 30 dias | Só servidor | Apagado |
| `email_sends` | Auditoria de e-mails enviados | Só servidor | — |
| `access_blocked_log` | Tentativas de menores de idade bloqueadas, com motivo e evidência | Só servidor | Referência anulada |
| `product_events` | Telemetria de funil **anônima**, sem vínculo com sessão, lead ou conta | Só servidor | Não se aplica |

### Regras de integridade que carregam requisito legal

- **Prova de consentimento sobrevive à exclusão.** A chave para a sessão é `SET NULL`, não `CASCADE`. O registro é
  autocontido (valor, texto, versões, IP, data) e continua válido como prova sem a sessão.
- **Dado derivado morre com a origem.** O perfil de marketing é `CASCADE`: excluir a conta limpa o perfil
  automaticamente.
- **Separação de papéis.** O perfil de marketing guarda só um sinal operacional de autorização; a prova jurídica fica
  exclusivamente no histórico append-only.

### Storage

| Bucket | Conteúdo | Regras |
|---|---|---|
| Anexos do chat | Fotos, PDFs e áudios enviados | Privado; caminho prefixado por usuário e sessão; policies de posse; limite de tamanho e tipos MIME permitidos |
| PDFs gerados | Currículos | Privado; entrega só por URL assinada de 7 dias; caminho separado para anônimos e para contas |

### Migrations

- 14 migrations, todas *forward-only* e idempotentes (`IF NOT EXISTS`, `DROP ... IF EXISTS`), o que permite
  reaplicar sem quebrar.
- As dez primeiras vieram do protótipo; as seguintes (resumo de histórico, preservação da prova de consentimento,
  perfil de marketing, telemetria) foram escritas à mão com nome descritivo.
- Tipos TypeScript do schema são regenerados a partir do banco depois de cada mudança.

## Pipeline de enriquecimento de marketing

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart LR
    A["Gatilho: PDF gerado (tempo real) ou cron de hora em hora (abandonos)"] --> B{"Consentimento efetivo?"}
    B -->|"não"| C["Apaga perfil existente (honra opt-out)"]
    B -->|"sim"| D["Denormaliza contato do lead ou da conta"]
    D --> E["Deriva região, faixa etária e aderência à oferta (regras determinísticas)"]
    E --> F["1 chamada gpt-5-nano em JSON estrito: escolaridade, área, situação de trabalho"]
    F --> G["Upsert do perfil de marketing"]

    class A infra
    class B,C seg
    class D,E app
    class F ia
    class G dados
    classDef app fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:1.5px
    classDef dados fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:1.5px
    classDef ia fill:#F3E8FF,stroke:#9333EA,color:#581C87,stroke-width:1.5px
    classDef infra fill:#E2E8F0,stroke:#475569,color:#0F172A,stroke-width:1.5px
    classDef seg fill:#FEE2E2,stroke:#DC2626,color:#7F1D1D,stroke-width:1.5px
```

- **Consentimento efetivo:** o do lead, quando existe; senão, o da sessão. Quem autorizou na tela inicial e abandonou
  o currículo também entra na lista.
- **Minimização:** sem IP cru (só cidade, UF e macro-região); sem cópia da prova de consentimento.
- **Consumo medido:** cerca de 726 tokens por chamada, com o modelo nano e raciocínio mínimo.

## Telemetria de funil

- Eventos de etapa (tela inicial, chat, gate, lead, PDF) gravados com um `visit_id` aleatório do navegador, sem
  vínculo com qualquer tabela de pessoa.
- Allowlist de nomes de evento e de chaves de contexto; só valores primitivos curtos.
- Objetivo declarado: contar **quantos** passam por cada etapa, não **quem**. Desligável por variável de ambiente.

## Integrações externas

| Serviço | Uso | Como integra |
|---|---|---|
| OpenAI Chat Completions | Orquestrador, extração de imagem e PDF, resumo do histórico, redator do currículo, enriquecimento | `fetch` direto, sem SDK; saída em Structured Outputs estrito; modelo e esforço de raciocínio configuráveis por variável de ambiente |
| OpenAI Whisper | Transcrição de áudio | Endpoint dedicado, multipart, idioma fixado em português |
| Supabase Auth | Sessão anônima, e-mail e senha, recuperação de senha, OAuth (preparado) | SDK no cliente; validação do JWT no servidor |
| Supabase Postgres, Storage e Realtime | Persistência, arquivos e push de mensagens | SDK com dois clientes: o do usuário (RLS) e o de serviço (somente servidor) |
| CRM da empresa | Destino dos leads segmentados | Planejado. O contrato prevê envio de contato, consentimento atual e inicial com histórico, tags de perfil e UTMs, com a regra de que o CRM só usa em campanha quem tem consentimento atual |
| E-mail transacional | Envio do PDF e do double opt-in | Planejado; o token de double opt-in já é gerado |
