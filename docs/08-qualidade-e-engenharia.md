# 08 — Qualidade e engenharia

## Estratégia de testes

| Nível | Ferramenta | O que cobre |
|---|---|---|
| Unitário | Vitest, ambiente Node, configuração isolada dos plugins do framework | Lógica pura: normalização e merge do currículo, alocação de bullets no PDF, classificação geográfica, detecção de erro SSR, log estruturado, sanitização da telemetria. Seis suítes, cerca de 50 casos |
| End-to-end | Agente de teste próprio (Playwright + Chromium em contêiner) | Jornada completa em navegador real: tela inicial, conta, chat por texto e por áudio, anexo de PDF, gate e PDF gerado |
| Avaliação de qualidade | LLM-as-judge | Nota de 1 a 5 da conversa em cinco critérios |
| Paridade de migração | Baseline + hash | Troca de runtime validada contra o comportamento anterior |

Os testes unitários são **de caracterização**: foram escritos antes de consolidar a lógica em módulos de fonte única,
para garantir que a refatoração não mudasse comportamento.

## Agente de teste E2E

Um contêiner separado simula pessoas reais conversando com o produto.

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart LR
    P["Persona em JSON (perfil e comportamento)"] --> DEC["Decisor LLM (gpt-5-nano): escolhe a próxima ação"]
    DEC -->|"digitar, clicar, anexar, falar, desistir"| PW["Playwright + Chromium"]
    TTS["TTS gera o áudio da fala"] --> MIC["Microfone falso do Chromium"]
    MIC --> PW
    PW --> APP["MeuCurri rodando"]
    APP --> PW
    PW --> REL["Relatório HTML e JSON, timeline e screenshots"]
    REL --> JUD["LLM-as-judge: tom, não inventar, regras, completude, fluidez"]

    class P,REL dados
    class DEC,TTS,JUD ia
    class PW,MIC app
    class APP destaque
    classDef app fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:1.5px
    classDef dados fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:1.5px
    classDef ia fill:#F3E8FF,stroke:#9333EA,color:#581C87,stroke-width:1.5px
    classDef destaque fill:#4F46E5,stroke:#312E81,color:#FFFFFF,stroke-width:2px
```

- **Seis personas** cobrem perfis típicos: concisa só com texto, verbosa com áudio, com currículo antigo em PDF,
  insegura e confusa, que desiste no meio, e uma dedicada a validar áudio.
- **Áudio de verdade:** o texto da persona vira áudio por TTS e entra pelo microfone falso do navegador; o produto
  transcreve com Whisper como faria com um usuário.
- **Resiliência:** erro de ação não aborta o teste; só três falhas seguidas encerram a rodada.
- **Custo baixo por rodada:** o decisor das personas usa o modelo nano, o mesmo do orquestrador do produto.
- **Subproduto:** o mesmo runner captura um tour de telas em mobile e desktop e monta apresentações do produto a
  partir de capturas reais, não de mockups.

### Resultado das rodadas de maio de 2026

| Rodada | Testes | Resultado |
|---|---|---|
| 1ª | 10 | Rodada de calibração: ajustou o ambiente do agente de teste (versões do Playwright, rede do Docker, `allowedHosts` do Vite, TLD com HSTS pré-carregado, seletores, hidratação do React) e apontou três ajustes na condução da conversa |
| Ajustes no produto | — | O prompt do orquestrador ganhou critérios objetivos de "suficiente" e de fechamento, regra contra perguntas repetidas e marcação explícita de confirmações |
| 2ª | 5 | Todas as personas se comportaram como esperado: 4 concluíram até o PDF e a que devia desistir desistiu no turno configurado. Notas do judge subiram de 3,0–3,4 para 3,4–4,2 |

## Gates de CI

| Etapa | Política |
|---|---|
| Lint (ESLint + Prettier) | Bloqueante. `no-explicit-any` é erro; tipos frouxos são resolvidos com narrowing, não com `any` |
| Typecheck (`tsc --noEmit`) | Visível no CI, em adoção gradual sobre o código gerado no protótipo (o build com esbuild não checa tipos) |
| Testes | Bloqueante |
| Build | Bloqueante |

Complementos locais:

- **Pre-commit** com lint-staged (Prettier e ESLint com correção automática).
- **Fim de linha LF forçado** no repositório, para lint consistente entre Windows e Linux.
- **Quarentena de dependências:** versões publicadas há menos de 24 horas não são instaladas, salvo exceção explícita
  (mitigação de supply chain).

## Processo

- **Desenvolvimento assistido por IA.** O protótipo foi gerado no Lovable; a evolução seguinte foi feita com apoio
  do Claude Code, sob um `CLAUDE.md` que é a fonte de verdade técnica do repositório (stack real, convenções,
  armadilhas, regras de conformidade que não podem ser quebradas).
- **Auditorias com escopo fechado.** Uma de segurança e uma de arquitetura (velocidade de iteração), cada achado com
  código, severidade e decisão registrada.
- **Backlog técnico** em checklist único, com link para o PR de cada item.
- **Mudança fora de escopo não entra no diff.** Durante a migração de runtime, ajustes de produto identificados no
  caminho foram registrados à parte e tratados em PRs separados.
- **PRs pequenos e temáticos**: normalização de formatação isolada de qualquer mudança de lógica, correção de tipos
  isolada, workflow de deploy isolado.
- **Checkpoints humanos obrigatórios** em passos sensíveis da infraestrutura: revisão do trust da role OIDC antes de
  commitar o workflow, acompanhamento do primeiro deploy até ficar saudável e smoke do health check.

## Convenções

- Alias `@/` para imports; kebab-case em arquivos, PascalCase em componentes.
- Sufixo `.server` para código exclusivamente de servidor; sufixo `.functions` para server functions.
- Arquivos gerados (árvore de rotas, componentes de UI, tipos do banco) nunca editados à mão.
- Cores só por tokens de design; verde e vermelho reservados a ação principal e a botões de sim e não.
- Textos ao usuário em PT-BR informal, centralizados em um módulo de copy.
- Texto de consentimento é constante auditada: mudar exige guardar a versão anterior e incrementar a versão.
