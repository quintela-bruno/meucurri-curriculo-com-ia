# 05 — Infraestrutura e deploy

## Evolução do runtime

Toda a evolução aconteceu em maio de 2026, em cerca de nove dias.

| Fase | Runtime | Motivo da mudança |
|---|---|---|
| 1. Protótipo | Cloudflare Workers, herdado do protótipo gerado no Lovable (o gateway de IA da plataforma deu lugar à OpenAI direta logo no início) | Ponto de partida rápido |
| 2. Container | Node 22 em container Docker | Levar o app para a conta AWS da empresa em um runtime portátil |
| 3. AWS | AWS ECS Fargate atrás de ALB e CloudFront | Hospedagem gerenciada, autoscale e deploy por GitHub Actions |

### Migração Workers → Node em 10 fases

A troca de runtime foi conduzida como migração controlada, com um arquivo de controle e critérios de parada:

1. **Baseline:** lint, typecheck, testes, build, HTML SSR de três rotas e uma conversa completa do agente de teste,
   com hash do texto extraído do PDF gerado como critério principal de paridade.
2. **Inventário** do acoplamento ao Workers, das variáveis de ambiente e dos endpoints.
3. Flag de build para alternar entre os dois alvos sem queimar pontes.
4. Entry HTTP Node com `/healthz`.
5. Cron do Workers convertido em endpoint HTTP autenticado.
6. Auditoria de APIs específicas do runtime e servidor de estáticos.
7. `Dockerfile.prod` multi-stage.
8. Smoke de concorrência (10 requisições paralelas, 100% de sucesso).
9. Validação de variáveis e segredos.
10. Suíte de regressão completa contra o baseline, remoção do caminho antigo e encerramento.

Ajustes de produto identificados no caminho foram registrados à parte e tratados em PRs separados, para não misturar
mudança de produto com troca de runtime.

## Escolha do serviço AWS

| Opção | Resultado da análise |
|---|---|
| App Runner | Escolha inicial pela simplicidade. Durante o provisionamento, o console informou que o serviço deixou de aceitar novos clientes a partir de abril de 2026. Substituído durante a execução |
| ECS Express Mode | Descartado por ser recente (GA em novembro de 2025); preferência por serviço consolidado |
| Amplify Hosting | SSR de primeira classe só para Next.js; TanStack Start exigiria adapter próprio |
| Lambda + API Gateway | Cold start hostil a SSR e adapter extra; mantido só para o gatilho do cron |
| Lightsail Containers | Autoscale manual |
| **ECS Fargate + ALB** | **Escolhido.** Serviço maduro, autoscale por requisição, rollback nativo, qualquer imagem Docker |

Recursos do plano anterior foram reaproveitados (alertas do AWS Budgets e segredo) e os específicos do App Runner,
removidos.

## Arquitetura na AWS

| Camada | Configuração |
|---|---|
| Região | `us-west-2`, a mesma do Postgres gerenciado. Cada turno de chat faz dezenas de chamadas ao banco; o usuário já espera segundos pela IA, então a latência extra até o Brasil é imperceptível e a latência app–banco importa mais |
| Rede | VPC dedicada `/16` em duas AZs, isolada das demais cargas da conta. Subnets públicas com IP público nas tasks e **security group que só aceita tráfego do ALB**. NAT Gateway descartado: seria um custo fixo relevante sem ganho real, porque todas as dependências externas são HTTPS públicas |
| Borda | CloudFront na frente do ALB: redirect HTTP→HTTPS, TLS 1.2+, HTTP/2 e HTTP/3, IPv6, compressão, `PriceClass_200` (inclui borda na América do Sul). Cache desligado para SSR e ligado só em `/assets/*` (arquivos com hash). Header de origem customizado informa ao app o protocolo original do visitante |
| Balanceador | ALB internet-facing em duas AZs, target group tipo `ip`, health check em `/healthz` a cada 20 s (1 sucesso para healthy, 3 falhas para unhealthy), deregistration delay de 30 s |
| Compute | ECS Fargate, task de 1 vCPU e 2 GB (medido: 70 MiB ocioso, pico de cerca de 150 MB com 10 requisições paralelas; margem de cerca de 4x para PDF concorrente) |
| Autoscale | Target tracking em `ALBRequestCountPerTarget`, alvo de 75 requisições por task por minuto, mínimo 1 e máximo 10, cooldown de 60 s para subir e 180 s para descer. CPU não serve de métrica: a carga é I/O-bound (espera de IA) |
| Deploy | Rolling com mínimo de 100% e máximo de 200%, *circuit breaker* com rollback automático, grace period de 60 s, ECS Exec habilitado para depuração |
| Registry | ECR com scan na entrada |
| Segredos | Secrets Manager; a task definition referencia três chaves de um JSON por ambiente e o ECS injeta como variável de ambiente |
| IAM | Execution role (puxar imagem, gravar log, ler o segredo exato) separada da task role (vazia, preparada para o futuro); role de deploy assumida por OIDC |
| Cron | EventBridge Scheduler de hora em hora → Lambda Node 22 arm64 (256 MB, 30 s) → POST no endpoint de varredura. Três tentativas, idade máxima de 1 h e DLQ em SQS |
| Governança | Tag de projeto em 100% dos recursos; AWS Budgets com um limite de alerta e um limite máximo, criados antes de qualquer outro recurso |

Topologia de implantação:

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart LR
    usr(["Jovem no celular"])
    cf["CloudFront: HTTPS, HTTP/3, cache só em /assets"]
    subgraph k_vpc["VPC dedicada /16, duas AZs, subnets públicas   "]
        alb["ALB em 2 AZs, health check em /healthz"]
        subgraph k_svc["Serviço ECS Fargate: 1 a 10 tasks   "]
            task["Task 1 vCPU / 2 GB: Node 22, não-root"]
        end
    end
    sg["SG da task só aceita o ALB"]
    asc["Target tracking: 75 requisições por task por minuto"]
    ecr[("ECR com scan")]
    sm["Secrets Manager: 3 chaves injetadas"]
    sch["EventBridge Scheduler: de hora em hora"]
    lbd["Lambda arm64: gatilho do cron"]
    dlq[["SQS DLQ"]]
    supa[("Supabase: Postgres, Auth, Storage, Realtime")]
    oai["OpenAI"]
    cw["CloudWatch Logs 30 d + alarmes + SNS"]
    bud["AWS Budgets"]

    usr --> cf --> alb --> task
    sg -.-> task
    asc -.-> k_svc
    ecr --> task
    sm -.-> task & lbd
    sch --> lbd -->|"POST autenticado"| task
    lbd -.-> dlq
    task --> supa
    task --> oai
    task --> cw
    bud -.-> cw

    class usr canal
    class cf,alb,asc,ecr,sch,dlq infra
    class task destaque
    class lbd app
    class sg,sm seg
    class supa dados
    class oai ia
    class cw,bud obs
    style k_vpc fill:#F1F5F9,stroke:#475569,stroke-width:1.5px,color:#0F172A
    style k_svc fill:#F0FDF4,stroke:#16A34A,stroke-width:1.5px,color:#14532D
    classDef canal fill:#E0F2FE,stroke:#0284C7,color:#0C4A6E,stroke-width:1.5px
    classDef app fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:1.5px
    classDef dados fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:1.5px
    classDef ia fill:#F3E8FF,stroke:#9333EA,color:#581C87,stroke-width:1.5px
    classDef infra fill:#E2E8F0,stroke:#475569,color:#0F172A,stroke-width:1.5px
    classDef seg fill:#FEE2E2,stroke:#DC2626,color:#7F1D1D,stroke-width:1.5px
    classDef obs fill:#CCFBF1,stroke:#0D9488,color:#134E4A,stroke-width:1.5px
    classDef destaque fill:#4F46E5,stroke:#312E81,color:#FFFFFF,stroke-width:2px
```

## Imagem de produção

- Multi-stage: build com dependências completas; runtime só com dependências de produção.
- Base Node 22 Alpine com versão exata pinada nos dois estágios.
- Usuário não-root, `tini` como PID 1 para repassar `SIGTERM` e permitir graceful shutdown.
- `HEALTHCHECK` nativo em `/healthz`.
- Nenhum `.env` na imagem (bloqueado no `.dockerignore`); varredura confirmou zero segredos embutidos.
- Imagem final abaixo de 200 MB; build em cerca de 2 minutos.

## CI/CD

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart LR
    subgraph CI["CI (todo PR e push na main)   "]
        L["Lint (bloqueante)"] --> T["Typecheck (gate em adoção gradual)"] --> V["Vitest"] --> B["Build"]
    end
    subgraph CD["Deploy (push na main ou manual)   "]
        O["Assume role por OIDC"] --> E["Login no ECR"] --> D["docker build + push sha e latest"]
        D --> R["Baixa a task definition atual e troca só a imagem"]
        R --> S["Atualiza o serviço e espera estabilizar"]
    end
    CI -.-> CD

    class L,T,V,B,O seg
    class E,D,R infra
    class S app
    style CI fill:#FEF2F2,stroke:#DC2626,stroke-width:1.5px,color:#7F1D1D
    style CD fill:#F1F5F9,stroke:#475569,stroke-width:1.5px,color:#0F172A
    classDef app fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:1.5px
    classDef infra fill:#E2E8F0,stroke:#475569,color:#0F172A,stroke-width:1.5px
    classDef seg fill:#FEE2E2,stroke:#DC2626,color:#7F1D1D,stroke-width:1.5px
```

- **Sem chave AWS no GitHub.** A role de deploy confia no provedor OIDC com condição de `audience` e de `subject`
  restrito a este repositório e à branch `main`: PRs e outras branches não conseguem assumir a role.
- A role de deploy tem permissões mínimas: push no repositório ECR do projeto, registrar e descrever task definition,
  atualizar o serviço e `iam:PassRole` apenas para as duas roles da task, condicionado ao ECS.
- A nova revisão da task definition preserva variáveis e segredos; o workflow só troca a imagem.
- Tempo observado do push ao serviço estável: **3 a 4 minutos**.
- Rollback: automático pelo *circuit breaker*; manual apontando o serviço para a revisão anterior da task definition
  (imagens antigas ficam no ECR, marcadas pelo hash do commit).

## Ambientes

| Ambiente | Como roda |
|---|---|
| Desenvolvimento | Docker Compose com bind mount e hot reload; `node_modules` em volume nomeado para evitar conflito de binários Windows–Linux; HTTPS local opcional (necessário para microfone fora de `localhost`) |
| Teste E2E | Contêiner separado do agente de teste, ativado por *profile* do Compose |
| Imagem final, local | Compose que sobe a imagem de produção (build final) para smoke antes do deploy |
| AWS, ambiente de testes (maio de 2026) | ECS Fargate, publicado por CloudFront com certificado padrão, onde o produto foi testado de ponta a ponta; não foi lançado, por decisão estratégica da empresa; domínio próprio planejado como simples alias na distribuição existente, dependente de delegação de DNS por outro time |

## Eficiência de custo

| Técnica | Efeito |
|---|---|
| Task dimensionada pela medição (1 vCPU / 2 GB, pico medido de cerca de 150 MB) | Uma única task atende o cenário de carga baixa, com margem de cerca de 4x para PDF concorrente |
| Autoscale por requisições, de 1 a 10 tasks | Paga-se uma task fora de pico; as extras sobem com a demanda e descem depois de 180 s |
| Subnets públicas com security group fechado, sem NAT Gateway | Elimina um custo fixo que não trazia ganho, já que as dependências são HTTPS públicas |
| Cache da borda só em `/assets/*` | Arquivos com hash saem do CloudFront, sem chegar às tasks |
| Cron por EventBridge Scheduler + Lambda arm64 | Custo desprezível, com log próprio, retry e DLQ |
| Supabase no plano gratuito | Cobre até cerca de 1.000–2.000 currículos por mês (cerca de 20 KB de dados e 50 KB de PDF por currículo) |
| AWS Budgets criado antes de qualquer recurso | Alerta e teto de gasto desde o primeiro dia |

O custo de IA por currículo e as técnicas que o reduziram estão em [10](10-agente-de-ia.md).
