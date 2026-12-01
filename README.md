<!-- portfolio:topo:inicio -->
<div align="center">

<a href="https://github.com/quintela-bruno"><img src="https://img.shields.io/badge/Portfolio-Bruno%20Quintela-4F46E5?style=flat-square&logo=github&logoColor=white" alt="Portfolio of Bruno Quintela"></a>
<img src="https://img.shields.io/badge/Track%201-Product%20platforms-0284C7?style=flat-square" alt="Track 1: Product platforms">
<img src="https://img.shields.io/badge/project-4%20of%2018-64748B?style=flat-square" alt="Project 4 of 18">
<a href="https://www.linkedin.com/in/bruno-quintela-ai-automation/"><img src="https://img.shields.io/badge/LinkedIn-Bruno%20Quintela-0A66C2?style=flat-square" alt="LinkedIn of Bruno Quintela"></a>

# 📝 MeuCurri

### AI résumé builder: a full résumé from a chat on your phone

🇧🇷 Currículo pronto em minutos, conversando com uma IA pelo celular

<p>
  <img src="https://cdn.simpleicons.org/tanstack" height="40" alt="TanStack Start" title="TanStack Start">&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.16.0/icons/react/react-original.svg" height="40" alt="React" title="React">&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.16.0/icons/typescript/typescript-original.svg" height="40" alt="TypeScript" title="TypeScript">&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.16.0/icons/supabase/supabase-original.svg" height="40" alt="Supabase" title="Supabase">&nbsp;&nbsp;
  <picture><source media="(prefers-color-scheme: dark)" srcset="https://cdn.jsdelivr.net/npm/@lobehub/icons-static-png@1.75.0/dark/openai.png"><img src="https://cdn.jsdelivr.net/npm/@lobehub/icons-static-png@1.75.0/light/openai.png" height="40" alt="OpenAI" title="OpenAI"></picture>&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/awslabs/aws-icons-for-plantuml@v18.0/dist/Containers/Fargate.png" height="40" alt="AWS Fargate" title="AWS Fargate">&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/awslabs/aws-icons-for-plantuml@v18.0/dist/NetworkingContentDelivery/CloudFront.png" height="40" alt="Amazon CloudFront" title="Amazon CloudFront">&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/awslabs/aws-icons-for-plantuml@v18.0/dist/ApplicationIntegration/EventBridge.png" height="40" alt="Amazon EventBridge" title="Amazon EventBridge">&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/awslabs/aws-icons-for-plantuml@v18.0/dist/Compute/Lambda.png" height="40" alt="AWS Lambda" title="AWS Lambda">&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.16.0/icons/githubactions/githubactions-original.svg" height="40" alt="GitHub Actions" title="GitHub Actions">&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.16.0/icons/vitest/vitest-original.svg" height="40" alt="Vitest" title="Vitest">&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.16.0/icons/playwright/playwright-original.svg" height="40" alt="Playwright" title="Playwright">
</p>

<img src="https://img.shields.io/badge/status-built%20and%20tested%20on%20AWS-0284C7?style=for-the-badge" alt="status: built and tested on AWS">
<img src="https://img.shields.io/badge/my%20role-author-4F46E5?style=for-the-badge" alt="my role: author">
<img src="https://img.shields.io/badge/snapshot-Nov%202026-475569?style=for-the-badge" alt="snapshot: Nov 2026">

**[👀 Quick view](#quick-view--visão-rápida)** &nbsp;·&nbsp; **[🛠️ Technical view](#technical-view--visão-técnica)** &nbsp;·&nbsp; **[📚 Docs](#full-documentation--documentação-completa)** &nbsp;·&nbsp; **[🧭 Other projects](#keep-exploring--continue-navegando)**

</div>

> [!NOTE]
> This repository documents the project: what it does, how it was built and what my role was. The source code is
> proprietary and not published; identifiers, secrets and personal data were removed.
>
> 🇧🇷 Este repositório documenta o projeto: o que ele faz, como foi construído e qual foi o meu papel. O código-fonte
> é proprietário e não é publicado; identificadores, segredos e dados pessoais foram removidos.

<!-- portfolio:topo:fim -->
## Quick view · Visão rápida

### What it is · O que é

An AI agent that builds a one-page professional résumé from a mobile chat (text, voice or photo) and delivers a
ready-to-send PDF in minutes. A full-stack product I designed and built at Descomplica, the Brazilian edtech where I
work as Lead AI Engineer, running on AWS (ECS Fargate behind CloudFront) with Supabase and OpenAI.

🇧🇷 Um agente de IA que monta um currículo profissional de uma página a partir de uma conversa no celular (texto, áudio
ou foto) e entrega um PDF pronto para enviar em poucos minutos. Produto full-stack que desenhei e construí na
Descomplica, edtech onde atuo como Lead AI Engineer, rodando na AWS (ECS Fargate atrás de CloudFront)
com Supabase e OpenAI.

### The problem · Que problema resolve

Many 18-to-24-year-olds have never written a résumé, and existing tools rely on long, desktop-first forms. This
audience uses entry-level phones and prefers speaking to typing. MeuCurri replaces the form with a conversation and,
for the business, opens a free, consent-based relationship channel with people who opt in to course offers.

🇧🇷 Muitos jovens de 18 a 24 anos nunca fizeram um currículo, e as ferramentas existentes dependem de formulários longos,
pensados para computador. Esse público usa celulares de entrada e prefere falar a digitar. O MeuCurri troca o
formulário por uma conversa e, para o negócio, abre um canal gratuito de relacionamento, baseado em consentimento, com
quem aceita receber ofertas de cursos.

### How it works · Como funciona

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart LR
    chat["📱 User chats on mobile: text, voice or photo"] --> agt["🤖 AI agent structures the career story"]
    agt --> rev["✅ User reviews and adds contact details"]
    rev --> pdf["📄 One-page PDF résumé"]
    rev -.-> cns["🔒 Marketing contact only with consent"]

    class chat canal
    class agt destaque
    class rev app
    class pdf dados
    class cns seg
    classDef canal fill:#E0F2FE,stroke:#0284C7,color:#0C4A6E,stroke-width:1.5px
    classDef app fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:1.5px
    classDef dados fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:1.5px
    classDef seg fill:#FEE2E2,stroke:#DC2626,color:#7F1D1D,stroke-width:1.5px
    classDef destaque fill:#4F46E5,stroke:#312E81,color:#FFFFFF,stroke-width:2px
```

The user chats as in a messaging app. An LLM orchestrator asks the questions, rewrites the answers in professional
language without inventing facts, transcribes voice with Whisper and reads old résumés sent as photos or PDFs. At the
end, the user confirms the data and downloads a deterministically laid-out PDF. Marketing consent is separate,
optional and stored as legal evidence, as Brazil's data protection law (LGPD) requires.

🇧🇷 A pessoa conversa como num aplicativo de mensagens. Um orquestrador com LLM faz as perguntas, reescreve as respostas
em linguagem profissional sem inventar fatos, transcreve áudio com Whisper e lê currículos antigos enviados por foto ou
PDF. No fim, a pessoa confere os dados e baixa um PDF diagramado de forma determinística. O consentimento para ofertas
é separado, opcional e guardado como prova, como exige a LGPD.

### Results · Resultados

- **Cost per résumé well below the market average for a tool of this kind**: each task uses the smallest model that can handle it, static instructions are prompt-cached and long conversations are summarized.<br>🇧🇷 **Custo por currículo bem abaixo da média de mercado para uma ferramenta desse tipo**: cada tarefa usa o menor modelo que dá conta dela, as instruções fixas ficam em cache de prompt e as conversas longas são resumidas.
- **Nine days from prototype to a full AWS deployment** (May 2026), with automated deploys taking 3 to 4 minutes per change.<br>🇧🇷 **Nove dias do protótipo à implantação completa na AWS** (maio de 2026), com deploy automático de 3 a 4 minutos a cada mudança.
- **E2E tests with LLM-driven simulated users**: in the second round, all five personas behaved as expected; four reached the PDF and the one designed to give up did so at the expected point.<br>🇧🇷 **Testes E2E com usuários simulados por LLM**: na segunda rodada, as cinco personas se comportaram como esperado; quatro chegaram ao PDF e a que devia desistir desistiu no ponto previsto.
- **Data protection and child protection by design**: age verified twice, separate and recorded consent, and account deletion that also removes stored files.<br>🇧🇷 **Proteção de dados e de menores desde o desenho**: idade verificada duas vezes, consentimento separado e registrado, e exclusão de conta que apaga também os arquivos.

### My role · Meu papel

My project, end to end, from product to infrastructure. I generated the first prototype with Lovable and then drove
the evolution myself with Claude Code, both AI-assisted development tools. I designed the agent architecture, cut the
AI cost per turn, built the automated test suite and the persona-based E2E agent, ran the security and compliance
audit, and built, deployed and tested the whole AWS environment.

🇧🇷 Projeto meu, de ponta a ponta, do produto à infraestrutura. Gerei o primeiro protótipo com o Lovable e conduzi a
evolução com o Claude Code, ambos ferramentas de desenvolvimento assistido por IA. Desenhei a arquitetura do agente,
reduzi o custo de IA por turno, construí a suíte de testes automatizados e o agente E2E com personas, fiz a auditoria
de segurança e de conformidade, e construí, implantei e testei todo o ambiente na AWS.

### Skills · Habilidades demonstradas

- Applied generative AI in products (agents, speech, document understanding)<br>🇧🇷 IA generativa aplicada a produto (agentes, voz, leitura de documentos)
- Full-stack web development (React, TypeScript, SSR)<br>🇧🇷 Desenvolvimento web full-stack (React, TypeScript, SSR)
- AWS and containers (ECS Fargate)<br>🇧🇷 AWS e containers (ECS Fargate)
- CI/CD with GitHub Actions and OIDC<br>🇧🇷 CI/CD com GitHub Actions e OIDC
- Application security<br>🇧🇷 Segurança de aplicações
- Data protection (LGPD) and child protection (ECA Digital)<br>🇧🇷 Proteção de dados (LGPD) e de menores (ECA Digital)
- LLM cost optimization<br>🇧🇷 Otimização de custos de IA
- AI-driven automated testing (LLM-as-judge)<br>🇧🇷 Testes automatizados com IA (LLM-as-judge)
- AI-assisted development<br>🇧🇷 Desenvolvimento assistido por IA

### Status · Status

**Built and tested on AWS.** The product was fully built, deployed to an AWS test environment and tested end to end
in May 2026; it was not launched, by a strategic decision of the company. Repository state as of May 2026; snapshot
taken in November 2026.

🇧🇷 **Pronto e testado na AWS.** O produto foi construído por inteiro, implantado na AWS em ambiente de testes e testado
de ponta a ponta em maio de 2026; não foi lançado, por decisão estratégica da empresa. Estado do repositório em maio
de 2026; retrato feito em novembro de 2026.

---

## Technical view · Visão técnica

### Technical summary · Resumo técnico

Full-stack application on TanStack Start (React 19, SSR and zod-typed server functions) served by a custom Node HTTP
entry, packaged as a non-root multi-stage Docker image and run on ECS Fargate behind an ALB and CloudFront, deployed by
GitHub Actions via OIDC with circuit-breaker rollback. Data, convertible anonymous auth, private storage and realtime
live in Supabase, with RLS on every table and sensitive tables reachable only through the service credential. The
agent combines a `gpt-5-nano` orchestrator with strict Structured Outputs, prompt caching and history summarization;
multimodal extraction with a cross-family model fallback; Whisper with anti-hallucination guards; a fact-bound writer;
and deterministic layout with `pdf-lib`. Quality rests on Vitest characterization tests and a Playwright E2E agent with
LLM-driven personas, synthetic audio and LLM-as-judge.

🇧🇷 Aplicação full-stack em TanStack Start (React 19, SSR e server functions tipadas com zod) servida por um entry HTTP
Node próprio, empacotada em imagem Docker multi-stage não-root e executada em ECS Fargate atrás de ALB e CloudFront,
com deploy por GitHub Actions via OIDC e rollback por *circuit breaker*. Dados, autenticação anônima conversível,
storage privado e realtime ficam no Supabase, com RLS em todas as tabelas e tabelas sensíveis acessíveis só pela
credencial de serviço. O agente combina um orquestrador `gpt-5-nano` com Structured Outputs estrito, prompt caching e
resumo de histórico, extração multimodal com fallback para outra família de modelo, Whisper com guardas anti-alucinação, um
redator restrito aos fatos e diagramação determinística em `pdf-lib`. A qualidade é sustentada por testes de
caracterização em Vitest e por um agente E2E em Playwright com personas dirigidas por LLM, áudio sintético e
LLM-as-judge.

### Architecture · Arquitetura completa

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart TB
    subgraph USR["📱 Users   "]
        U["Mobile browser<br/>React 19"]
    end
    subgraph EDGE["🌐 Edge   "]
        CF["CloudFront<br/>HTTPS, HTTP/3"]
        ALB["ALB, 2 AZs"]
    end
    subgraph JOB["⏰ Jobs   "]
        SCH["EventBridge<br/>hourly"]
        LBD["Lambda arm64<br/>+ SQS DLQ"]
    end
    subgraph CICD["🚀 Delivery   "]
        GHA["GitHub Actions<br/>OIDC on main"]
        ECR["ECR, scanned"]
    end
    subgraph SEG["🛡️ Security   "]
        SM["Secrets Manager"]
        SG["SG: ALB only"]
    end
    subgraph APP["🧩 ECS Fargate, 1–10 tasks   "]
        ENTRY["Node HTTP entry<br/>healthz, cron, headers"]
        SSR["SSR + server<br/>functions (zod)"]
        AG["AI agent: orchestrator,<br/>extractor, writer"]
        PDFR["pdf-lib<br/>layout"]
    end
    subgraph DAT["🗄️ Supabase   "]
        AUTH["Anonymous<br/>convertible auth"]
        PG[("Postgres<br/>+ RLS")]
        ST[("Private storage<br/>signed URLs")]
        RT["Realtime"]
    end
    subgraph IA["🤖 OpenAI   "]
        OAI["Chat Completions<br/>strict JSON Schema"]
        WH["Whisper"]
    end
    subgraph OBS["🔔 Observability   "]
        CW["CloudWatch Logs<br/>30 d + alarms"]
        SNS["SNS +<br/>AWS Budgets"]
    end

    USR ==> EDGE ==> APP
    JOB -->|"cron"| APP
    CICD -->|"deploy"| APP
    SEG -.->|"secrets"| APP
    APP ==>|"RLS, files"| DAT
    APP -->|"LLM calls"| IA
    APP -.->|"logs"| OBS

    class U canal
    class CF,ALB,SCH,GHA,ECR infra
    class ENTRY,SSR,PDFR,LBD app
    class AG destaque
    class AUTH,SM,SG seg
    class PG,ST,RT dados
    class OAI,WH ia
    class CW,SNS obs
    style USR fill:#F0F9FF,stroke:#0284C7,stroke-width:1.5px,color:#0C4A6E
    style EDGE fill:#F1F5F9,stroke:#475569,stroke-width:1.5px,color:#0F172A
    style JOB fill:#F1F5F9,stroke:#475569,stroke-width:1.5px,color:#0F172A
    style CICD fill:#F1F5F9,stroke:#475569,stroke-width:1.5px,color:#0F172A
    style SEG fill:#FEF2F2,stroke:#DC2626,stroke-width:1.5px,color:#7F1D1D
    style APP fill:#F0FDF4,stroke:#16A34A,stroke-width:1.5px,color:#14532D
    style DAT fill:#FFFBEB,stroke:#D97706,stroke-width:1.5px,color:#78350F
    style IA fill:#FAF5FF,stroke:#9333EA,stroke-width:1.5px,color:#581C87
    style OBS fill:#F0FDFA,stroke:#0D9488,stroke-width:1.5px,color:#134E4A
    classDef canal fill:#E0F2FE,stroke:#0284C7,color:#0C4A6E,stroke-width:1.5px
    classDef app fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:1.5px
    classDef dados fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:1.5px
    classDef ia fill:#F3E8FF,stroke:#9333EA,color:#581C87,stroke-width:1.5px
    classDef infra fill:#E2E8F0,stroke:#475569,color:#0F172A,stroke-width:1.5px
    classDef seg fill:#FEE2E2,stroke:#DC2626,color:#7F1D1D,stroke-width:1.5px
    classDef obs fill:#CCFBF1,stroke:#0D9488,color:#134E4A,stroke-width:1.5px
    classDef destaque fill:#4F46E5,stroke:#312E81,color:#FFFFFF,stroke-width:2px
```

> [!TIP]
> Detailed diagram: on GitHub, hover over it to use the zoom and pan controls.
> 🇧🇷 Diagrama detalhado: no GitHub, passe o mouse sobre ele para usar os controles de zoom e de movimento.

### Main pipeline · Pipeline principal

The path from a conversation to the PDF: every message goes through the server function (session, lock and per-window
limit), fixed-path buttons answer without AI, the orchestrator merges what it extracted into the draft, and the final
gate leads to the writer and the deterministic layout.

🇧🇷 O caminho de uma conversa até o PDF: toda mensagem passa pela server function (sessão, bloqueio e limite por
janela), os botões de caminho fixo respondem sem IA, o orquestrador funde o que extraiu no rascunho, e o gate final
leva ao redator e à diagramação determinística.

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart TB
    u(["User sends text,<br/>voice or photo"])
    sf["Server function: JWT,<br/>locked session, 60-min limit"]
    fixo{"Fixed-path<br/>button?"}
    subgraph p_ai["🤖 AI agent   "]
        anx["Attachment: Whisper or<br/>multimodal extraction"]
        orq["Orchestrator: last 12<br/>messages + summary + draft"]
        oai["OpenAI: strict JSON<br/>Schema, cached prompt"]
    end
    db[("Supabase Postgres + RLS:<br/>messages and draft")]
    rt["Realtime"]
    bolha(["Reply and buttons<br/>in the chat"])
    gate["Final gate: contact<br/>and consent"]
    red["Writer: only facts<br/>from the draft"]
    pdf["pdf-lib layout"]
    st[("Private storage:<br/>7-day signed URL")]
    out(["PDF downloaded"])

    u --> sf --> fixo
    fixo -->|"yes: canned reply"| db
    fixo -->|"no"| orq
    u -.->|"attachment"| anx --> orq
    orq <--> oai
    orq -->|"merge into draft"| db
    db --> rt --> bolha
    db -->|"enough data"| gate --> red --> pdf --> st --> out

    class u,bolha,out canal
    class sf,fixo,anx,pdf app
    class orq destaque
    class red,oai ia
    class db,st dados
    class rt infra
    class gate seg
    style p_ai fill:#FAF5FF,stroke:#9333EA,stroke-width:1.5px,color:#581C87
    classDef canal fill:#E0F2FE,stroke:#0284C7,color:#0C4A6E,stroke-width:1.5px
    classDef app fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:1.5px
    classDef dados fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:1.5px
    classDef ia fill:#F3E8FF,stroke:#9333EA,color:#581C87,stroke-width:1.5px
    classDef infra fill:#E2E8F0,stroke:#475569,color:#0F172A,stroke-width:1.5px
    classDef seg fill:#FEE2E2,stroke:#DC2626,color:#7F1D1D,stroke-width:1.5px
    classDef destaque fill:#4F46E5,stroke:#312E81,color:#FFFFFF,stroke-width:2px
```

### Stack · Stack

| Layer · Camada | Technologies · Tecnologias | Purpose · Para quê |
|---|---|---|
| Frontend | React 19, TanStack Router and Query, Tailwind v4, shadcn/ui, Radix | Mobile-first UI with SSR and server state<br>🇧🇷 Interface mobile-first com SSR e estado de servidor |
| Backend | TanStack Start (server functions), Node 22, zod | Typed, validated RPC and a custom HTTP entry<br>🇧🇷 RPC tipado e validado, entry HTTP próprio |
| AI<br>🇧🇷 IA | OpenAI `gpt-5-nano`, `gpt-4.1-mini` and `gpt-5-mini` (attachments), `whisper-1` | Conversation, document extraction, transcription, writing and classification<br>🇧🇷 Conversa, extração de documentos, transcrição, redação e classificação |
| PDF | `pdf-lib` + fontkit | One-page résumé with no AI in the layout<br>🇧🇷 Currículo de uma página sem IA na diagramação |
| Data<br>🇧🇷 Dados | Supabase Postgres, Auth, Storage and Realtime | Persistence with RLS, anonymous session, private files and chat push<br>🇧🇷 Persistência com RLS, sessão anônima, arquivos privados e push do chat |
| Cloud<br>🇧🇷 Nuvem | ECS Fargate, ALB, CloudFront, ECR, EventBridge Scheduler, Lambda, SQS, Secrets Manager | Elastic hosting, HTTPS edge, managed cron and secrets<br>🇧🇷 Hospedagem elástica, borda HTTPS, cron gerenciado e segredos |
| Delivery<br>🇧🇷 Entrega | Docker multi-stage, GitHub Actions with OIDC | Reproducible image and deploy without long-lived keys<br>🇧🇷 Imagem reprodutível e deploy sem chave de longa duração |
| Quality<br>🇧🇷 Qualidade | Vitest, Playwright, ESLint, Prettier, Husky + lint-staged | Logic tests, persona-based E2E, style and type gates<br>🇧🇷 Testes de lógica, E2E com personas e gates de estilo e tipo |
| Observability<br>🇧🇷 Observabilidade | CloudWatch Logs and alarms, SNS, AWS Budgets | PII-free JSON logs, operational and cost alerts<br>🇧🇷 Logs JSON sem PII, alertas operacionais e de custo |

### Engineering highlights · Destaques de engenharia

- **Nano models with strict JSON Schema** → the API guarantees the format → much lower cost per turn and no parse retries by design.<br>🇧🇷 **Modelos nano com JSON Schema estrito** → o formato passa a ser garantido pela API → custo bem menor por turno e nenhuma retentativa por parse, por construção.
- **Prompt caching and history summarization** (12-message window, summary regenerated every 6 new messages) → the facts already live in the structured draft → 50 to 60% less input in long conversations.<br>🇧🇷 **Prompt caching e resumo do histórico** (janela de 12 mensagens, resumo regenerado a cada 6 novas) → os fatos já vivem no rascunho estruturado → input de 50 a 60% menor em conversas longas.
- **Content-aware fallback when reading PDFs** → some small models answer 200 with no content for PDFs, so the fallback checks the content, not just the status → reliable import of old résumés.<br>🇧🇷 **Fallback que olha o conteúdo na leitura de PDF** → alguns modelos pequenos respondem 200 sem conteúdo para PDF, então o fallback confere o conteúdo, não só o status → importação confiável de currículos antigos.
- **Fact-bound writer** (job title, company and period re-attached by original index, timeout with fallback) → better copy with no risk of invented experience.<br>🇧🇷 **Redator preso aos fatos** (cargo, empresa e período reatados pelo índice original, timeout com fallback) → textos melhores sem risco de experiência inventada.
- **Consent evidence with `SET NULL` and marketing profile with `CASCADE`** → the legal evidence survives deletion and derived data dies with it → LGPD compliance enforced in the schema, not only in code.<br>🇧🇷 **Prova de consentimento com `SET NULL` e perfil de marketing com `CASCADE`** → a prova jurídica sobrevive à exclusão e o dado derivado morre com ela → conformidade LGPD garantida no esquema, não só no código.
- **Service credential confined by file convention and import protection** → the browser never receives the key that bypasses RLS.<br>🇧🇷 **Credencial de serviço confinada por convenção de arquivo e *import protection*** → o navegador nunca recebe a chave que ignora RLS.
- **Autoscaling on requests per task, not CPU** → the load waits on the LLM and CPU stays low even when saturated → scales on the right signal.<br>🇧🇷 **Autoscale por requisições por task, não por CPU** → a carga espera a IA e a CPU fica baixa mesmo saturada → escala pelo sinal certo.
- **Public subnets with a closed security group instead of NAT** → all dependencies are public HTTPS → no fixed NAT Gateway cost and no extra inbound surface.<br>🇧🇷 **Subnets públicas com security group fechado em vez de NAT** → as dependências são HTTPS públicas → sem o custo fixo de um NAT Gateway e sem abrir superfície de entrada.
- **OIDC deploy with trust restricted to the repository and `main`** → no AWS keys in GitHub, PRs do not deploy → 3 to 4 minutes from push to a stable service, with automatic rollback.<br>🇧🇷 **Deploy por OIDC com trust restrito ao repositório e à `main`** → nenhuma chave AWS no GitHub, PRs não fazem deploy → 3 a 4 minutos do push ao serviço estável, com rollback automático.
- **Runtime migration in 10 phases with a parity baseline** (PDF text hash, SSR HTML, concurrency) → platform switch with no behavioral regression.<br>🇧🇷 **Migração de runtime em 10 fases com baseline de paridade** (hash do texto do PDF, HTML SSR, concorrência) → troca de plataforma sem regressão de comportamento.

### Technical figures · Números técnicos

| Metric · Métrica | Value · Valor |
|---|---|
| Task | 1 vCPU / 2 GB; 70 MiB idle, ~150 MB with 10 parallel requests<br>🇧🇷 1 vCPU / 2 GB; 70 MiB ocioso, cerca de 150 MB com 10 requisições paralelas |
| Autoscaling<br>🇧🇷 Autoscale | 1–10 tasks, target of 75 requests per task per minute<br>🇧🇷 1 a 10 tasks, alvo de 75 requisições por task por minuto |
| Cron | Hourly, EventBridge Scheduler + Lambda arm64 with DLQ<br>🇧🇷 De hora em hora, EventBridge Scheduler + Lambda arm64 com DLQ |
| Deploy | 3–4 min from push to a stable service<br>🇧🇷 3 a 4 minutos do push ao serviço estável |
| Image<br>🇧🇷 Imagem | Pinned Node 22 Alpine, non-root, under 200 MB<br>🇧🇷 Node 22 Alpine pinada, não-root, abaixo de 200 MB |
| Latency<br>🇧🇷 Latência | Chat turn 2–6 s; PDF layout ~200 ms<br>🇧🇷 Turno de chat de 2 a 6 s; diagramação do PDF em cerca de 200 ms |
| Database<br>🇧🇷 Banco | 14 idempotent migrations, RLS on 100% of tables<br>🇧🇷 14 migrations idempotentes, RLS em 100% das tabelas |
| Tests<br>🇧🇷 Testes | 6 Vitest suites (~50 cases) and 6 E2E personas<br>🇧🇷 6 suítes Vitest (cerca de 50 casos) e 6 personas E2E |

### Challenges solved · Desafios resolvidos

- **Hosting service closed to new customers.** The first-choice AWS service stopped accepting new customers during provisioning. The options were re-evaluated, a newly launched alternative gave way to a mature one, and the move to ECS Fargate reused the AWS Budgets alerts and the secret already in place; the environment was ready the next day.<br>🇧🇷 **Serviço de hospedagem fechado a novos clientes.** O serviço da AWS escolhido deixou de aceitar novos clientes durante o provisionamento. As opções foram reavaliadas, a alternativa recém-lançada deu lugar a um serviço maduro e a migração para ECS Fargate reaproveitou os alertas do AWS Budgets e o segredo já criados; o ambiente estava pronto no dia seguinte.
- **HTTPS-First mobile browsers before a custom domain.** Mobile browsers require HTTPS, and the load balancer only had an HTTP URL. A CloudFront distribution with HTTPS went in front without waiting for a custom domain and, since the ALB rewrites the protocol on the internal hop, HSTS is driven by an origin header injected at the edge.<br>🇧🇷 **Navegadores móveis com HTTPS-First antes do domínio próprio.** Os navegadores exigem HTTPS, e o balanceador tinha só uma URL HTTP. Um CloudFront com HTTPS entrou na frente sem esperar o domínio próprio e, como o ALB reescreve o protocolo no salto interno, o HSTS é emitido a partir de um header de origem injetado pela borda.
- **LGPD guarantees proven end to end.** Account deletion spans database, storage and consent evidence, which unit tests do not reach together (storage sits outside foreign-key cascades). An account-deletion smoke test on the deployed environment, explicit removal of the user's files in both buckets and a check of the policy version recorded in the consent evidence became post-deploy verification.<br>🇧🇷 **Garantias de LGPD provadas de ponta a ponta.** A exclusão de conta atravessa banco, storage e prova de consentimento, que o teste unitário não alcança em conjunto (o storage fica fora da cascata de chaves estrangeiras). Um smoke de exclusão de conta no ambiente implantado, a remoção explícita dos arquivos do usuário nos dois buckets e a conferência da versão de Política gravada na prova de consentimento viraram verificação pós-deploy.
- **Reliable voice input on entry-level phones.** Short recordings and silence are edge cases for the browser recorder and for Whisper. Recording in 250 ms slices, discarding header-only files and filtering Whisper's known hallucination on silence.<br>🇧🇷 **Entrada por voz confiável em celulares de entrada.** Gravações curtas e silêncio são casos-limite para o gravador do navegador e para o Whisper. Gravação em fatias de 250 ms, descarte de arquivos só com cabeçalho e filtro da alucinação conhecida do Whisper em silêncio.

## Full documentation · Documentação completa

| Document · Documento | What you will find · O que o especialista encontra |
|---|---|
| [01 — Overview and scope · Visão geral e escopo](docs/01-visao-geral-e-escopo.md) | Problem, audience, goals, in and out of scope, non-functional requirements<br>🇧🇷 Problema, público, objetivos, escopo dentro e fora, requisitos não funcionais |
| [02 — Architecture · Arquitetura](docs/02-arquitetura.md) | Context and component diagrams, sequences for the chat, attachment and gate flows, and deployment<br>🇧🇷 Diagramas de contexto, componentes, sequência dos fluxos de chat, anexo e gate, e implantação |
| [03 — Features · Funcionalidades](docs/03-funcionalidades.md) | Routes, server functions, HTTP endpoints, UI components and pure modules<br>🇧🇷 Rotas, server functions, endpoints HTTP, componentes de interface e módulos puros |
| [04 — Data and integrations · Dados e integrações](docs/04-dados-e-integracoes.md) | Data model with RLS, legal integrity rules, storage, enrichment pipeline, telemetry<br>🇧🇷 Modelo de dados com RLS, regras de integridade legais, storage, pipeline de enriquecimento, telemetria |
| [05 — Infrastructure and deploy · Infraestrutura e deploy](docs/05-infraestrutura-e-deploy.md) | Runtime evolution, AWS service choice, network, autoscaling, image, CI/CD and cost efficiency<br>🇧🇷 Evolução do runtime, escolha do serviço AWS, rede, autoscale, imagem, CI/CD e eficiência de custo |
| [06 — Security and privacy · Segurança e privacidade](docs/06-seguranca-e-privacidade.md) | Authentication, authorization, security audit, secrets, LGPD and ECA Digital<br>🇧🇷 Autenticação, autorização, auditoria de segurança, segredos, LGPD e ECA Digital |
| [07 — Observability and operations · Observabilidade e operação](docs/07-observabilidade-e-operacao.md) | Logs, health check, alarms, graceful shutdown and runbooks<br>🇧🇷 Logs, health check, alarmes, graceful shutdown e runbooks |
| [08 — Quality and engineering · Qualidade e engenharia](docs/08-qualidade-e-engenharia.md) | Characterization tests, E2E agent with personas and LLM-as-judge, CI gates, process<br>🇧🇷 Testes de caracterização, agente E2E com personas e LLM-as-judge, gates de CI, processo |
| [09 — Decisions and lessons · Decisões e aprendizados](docs/09-decisoes-e-aprendizados.md) | 15 summarized ADRs, engineering challenges solved, evolution of cost efficiency, lessons and next steps<br>🇧🇷 15 ADRs resumidos, desafios de engenharia resolvidos, evolução da eficiência de custo, lições e próximos passos |
| [10 — The AI agent and cost efficiency · O agente de IA e a eficiência de custo](docs/10-agente-de-ia.md) | AI components, orchestrator contract, attachments, writer, failure modes and cost efficiency techniques<br>🇧🇷 Componentes de IA, contrato do orquestrador, anexos, redator, modos de falha e técnicas de eficiência de custo |

<!-- portfolio:rodape:inicio -->

---

<div align="center">

## Keep exploring · Continue navegando

<a href="https://github.com/quintela-bruno/zespot-crm-e-analytics">⬅️ 🎯 <b>Zé Spot</b></a> &nbsp;&nbsp;|&nbsp;&nbsp; <a href="https://github.com/quintela-bruno">🏠 <b>Full portfolio · Portfólio completo</b></a> &nbsp;&nbsp;|&nbsp;&nbsp; <a href="https://www.linkedin.com/in/bruno-quintela-ai-automation/">💼 <b>LinkedIn</b></a> &nbsp;&nbsp;|&nbsp;&nbsp; <a href="https://github.com/quintela-bruno/arena-jogo-educacional"><b>Arena</b> 🏆 ➡️</a>

</div>

| 🚀 **Product platforms**<br>🇧🇷 Plataformas de produto | 📊 **Data, BI and governance**<br>🇧🇷 Dados, BI e governança | ⚙️ **Automation and infrastructure**<br>🇧🇷 Automação e infraestrutura | 🤖 **Applied AI and agents**<br>🇧🇷 IA aplicada e agentes |
|:--|:--|:--|:--|
| [💬 DescoFlow](https://github.com/quintela-bruno/descoflow-atendimento-omnichannel-ia) | [🗄️ Dataverse](https://github.com/quintela-bruno/dataverse-plataforma-de-dados) | [☸️ n8n no Amazon EKS](https://github.com/quintela-bruno/n8n-queue-mode-eks) | [📣 HQ Agents](https://github.com/quintela-bruno/agentes-marketing-social) |
| [📈 Desco Business](https://github.com/quintela-bruno/desco-business-plataforma-kpis) | [📊 CLI do Power BI](https://github.com/quintela-bruno/power-bi-cli-e-migracao) | [⚡ Catálogo de automações n8n](https://github.com/quintela-bruno/n8n-automacoes-catalogo) | [🔎 Auditoria SEO, GEO e AEO](https://github.com/quintela-bruno/agentes-auditoria-seo-geo-aeo) |
| [🎯 Zé Spot](https://github.com/quintela-bruno/zespot-crm-e-analytics) | [💸 Lens](https://github.com/quintela-bruno/lens-finops-ia) | [✍️ Blog automático](https://github.com/quintela-bruno/n8n-blog-postagem-automatica) | [🧪 Matrix](https://github.com/quintela-bruno/matrix-simulacao-de-publico) |
| 📍 **📝 MeuCurri** | [🔐 Automação LGPD](https://github.com/quintela-bruno/n8n-lgpd-anonimizacao) | [📱 Agente da Meta](https://github.com/quintela-bruno/meta-business-agente-operacional) | [🧠 AndreIA Analyst](https://github.com/quintela-bruno/andreia-analyst-extensao-chrome) |
| [🏆 Arena](https://github.com/quintela-bruno/arena-jogo-educacional) |   |   | [🎨 Brand kit para IA](https://github.com/quintela-bruno/brand-kit-design-system-para-ia) |

<p align="center"><sub>Portfolio documentation by Bruno Quintela · proprietary source code, publication authorized by the company · snapshot of Nov 2026<br>🇧🇷 Documentação de portfólio de Bruno Quintela · código-fonte proprietário, publicação autorizada pela empresa · retrato de nov/2026</sub></p>

<!-- portfolio:rodape:fim -->
