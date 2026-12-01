# 09 — Decisões e aprendizados

## Decisões (ADRs resumidos)

| # | Decisão | Alternativas | Por quê |
|---|---|---|---|
| 1 | OpenAI direto, por `fetch`, sem gateway nem SDK | Gateway de IA da plataforma de prototipação | Tirar a margem do intermediário, ganhar controle de parâmetros (raciocínio, cache, schema) e independência de fornecedor |
| 2 | Modelos nano com esforço de raciocínio baixo e saída em JSON Schema estrito | Modelos mini ou maiores; JSON livre com parse e retry | Custo bem menor por turno, e a API passa a garantir o formato, eliminando a classe de erro de parse |
| 3 | Prompt caching do prefixo estável e resumo do histórico | Mandar as últimas 40 mensagens cruas | Prefixo em cache sai com preço reduzido; em conversas longas o resumo corta 50 a 60% do input. Os fatos já vivem no rascunho, então o histórico só precisa de tom e contexto |
| 4 | Whisper dedicado para áudio | Modelo multimodal generalista | Mais barato e mais fiel; transcrição literal, sem "corrigir" a fala |
| 5 | Diagramação do PDF sem IA, com redator por IA restrito aos fatos | PDF gerado inteiramente por LLM | Layout estável, cerca de 200 ms, risco zero de inventar na diagramação; o redator melhora o texto sem poder criar cargo ou empresa |
| 6 | Alocação adaptativa de bullets | Teto fixo de bullets por cargo | Aproveitar a página inteira com o conteúdo coletado: o espaço livre é redistribuído entre os cargos, priorizando os recentes |
| 7 | Node em container no lugar de Workers | Manter o runtime do protótipo | Portabilidade para a conta AWS da empresa e controle total do servidor HTTP |
| 8 | ECS Fargate tradicional | App Runner (fechado a novos clientes), ECS Express Mode (muito novo) | Serviço maduro, com rollback nativo e autoscale por requisição; preferência por serviço consolidado em vez de recém-lançado |
| 9 | Subnets públicas com security group fechado | Subnets privadas com NAT | NAT seria um custo fixo relevante sem ganho real: as dependências externas são HTTPS públicas |
| 10 | Região igual à do banco | Região mais próxima do usuário | O usuário já espera segundos pela IA; dezenas de idas ao banco por turno pesam mais |
| 11 | CloudFront na frente do ALB antes do domínio próprio | Esperar o domínio com certificado no ALB | Navegadores móveis com HTTPS-First exigem HTTPS; a borda entregou HTTPS desde o primeiro deploy, sem depender de outro time |
| 12 | Cron por Scheduler → Lambda → endpoint | Scheduler → API destination | A API do Scheduler não aceita a API destination como alvo direto; o padrão com Lambda trouxe log próprio, retry e DLQ com custo desprezível |
| 13 | Prova de consentimento com `SET NULL`, perfil de marketing com `CASCADE` | Mesmo comportamento para os dois | Prova jurídica precisa sobreviver à exclusão; dado derivado precisa morrer com ela |
| 14 | Telemetria anônima por desenho | Eventos ligados à sessão | Medir o funil sem criar novo tratamento de dado pessoal |
| 15 | Autoscale por requisições por task | Autoscale por CPU | A carga é I/O-bound: a task espera a IA, a CPU fica baixa mesmo saturada de conexões |

## Desafios de engenharia resolvidos

| Desafio | Restrição | Solução |
|---|---|---|
| Leitura confiável de PDF de currículo antigo | Os modelos nano aceitam o PDF mas respondem 200 com "sem conteúdo legível"; o parâmetro de raciocínio varia por família de modelo | Modelo de anexos que lê PDF, fallback para outra família disparado por erro **e** por resposta vazia, parâmetro de raciocínio enviado só a modelos que o aceitam. Comportamento confirmado chamando a API diretamente |
| Captura de áudios curtos | O gravador do navegador entrega os bytes só no fim, e gravações curtas podem sair só com o cabeçalho | Gravação com fatias de 250 ms, pedido explícito dos dados antes de parar e descarte no servidor de arquivos menores que 3 KB |
| Silêncio no áudio | O Whisper, diante de silêncio, devolve uma frase típica de legenda de vídeo vinda do treino | Filtro pós-transcrição para essa alucinação conhecida, trocada por um aviso que o orquestrador trata com naturalidade |
| HTTPS no mobile antes do domínio próprio | Navegadores móveis com HTTPS-First exigem HTTPS, e o ALB tinha só HTTP | CloudFront com HTTPS na frente do ALB |
| HSTS atrás de CloudFront e ALB | O ALB reescreve `x-forwarded-proto` como `http` no salto interno | Header customizado injetado pelo CloudFront com o protocolo original, lido antes do `x-forwarded-proto` |
| Exclusão de conta completa | O storage fica fora da cascata de chaves estrangeiras do banco | Remoção explícita dos arquivos do usuário nos dois buckets antes de apagar o usuário, comprovada por smoke de ponta a ponta |
| Versão de documentos na prova de consentimento | Variáveis de ambiente podem chegar vazias, não só nulas | Fallback que trata string vazia e verificação pós-deploy da versão gravada |
| Variáveis de ambiente entre Docker local e ECS | `docker run --env-file` preserva aspas literais | Convenção documentada; na AWS o ECS injeta sem aspas |
| Rede do agente de teste E2E | TLD `.app` tem HSTS pré-carregado no Chrome e o Vite bloqueia hosts desconhecidos | Hostname de contêiner sem esse TLD e `allowedHosts` explícito |

## Evolução da eficiência de custo de IA

| Etapa | Configuração | O que mudou |
|---|---|---|
| 1 | Gateway da plataforma de prototipação | Ponto de partida, com a margem do intermediário e pouco controle de parâmetros |
| 2 | OpenAI direto com modelos mini | Sai o intermediário; entram controle de raciocínio, cache e schema |
| 3 | Nano + raciocínio controlado + Structured Outputs | Maior salto: o menor modelo que resolve, menos tokens de raciocínio e nenhuma retentativa por parse |
| 4 | + prompt caching + resumo do histórico | Ajuste fino: prefixo estável com preço reduzido e input menor em conversas longas |

O resultado foi um custo por currículo bem abaixo do ponto de partida (detalhes das técnicas em
[10](10-agente-de-ia.md)).

## Lições

- **Medir antes de otimizar, e otimizar o que pesa.** O maior ganho de custo veio de escolher o modelo e o esforço
  de raciocínio certos, não de micro-otimizações.
- **Fallback olha o conteúdo, não só o status.** Um 200 com conteúdo vazio também é falha; chamar a API real confirma
  o comportamento de cada modelo antes de definir a regra.
- **Garantia de LGPD se prova de ponta a ponta.** O smoke de exclusão de conta no ambiente implantado cobre banco,
  storage e prova de consentimento juntos, o que o teste unitário não alcança; por isso virou verificação pós-deploy.
- **Decisão registrada barateia a mudança de plano.** Quando o serviço escolhido fechou para novos clientes, o
  registro das decisões e o reaproveitamento de recursos levaram ao ECS Fargate no dia seguinte.
- **Harness de teste também é software.** O agente E2E tem versão, ambiente e calibração próprios e evolui junto com o
  produto.

## Próximos passos (registrados no repositório em maio de 2026)

- Anexar o domínio próprio à distribuição CloudFront existente.
- Templates adicionais de PDF, envio por e-mail transacional e double opt-in.
- Integração formal com o CRM consumindo o perfil de marketing.
- Estender os testes à lógica de conformidade.
- Geolocalização pelo header de país da borda.
- Contrato de erro tipado entre servidor e cliente.
