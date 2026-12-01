# 07 — Observabilidade e operação

## Logs

- Log estruturado: **uma linha JSON por evento**, com nível e nome do evento, **sem PII**. Adotado primeiro no cron
  de enriquecimento e nos pontos de erro.
- O container escreve em stdout; o driver `awslogs` envia para o CloudWatch Logs, com retenção de **30 dias**.
- Consultas salvas no Logs Insights: erros recentes por nível e execuções do cron por nome de evento.
- O gatilho do cron (Lambda) tem log group próprio, separado do app.

## Health check

`GET /healthz` é a fonte única de saúde, usada em três lugares:

| Consumidor | Configuração |
|---|---|
| Docker `HEALTHCHECK` | A cada 30 s, timeout de 10 s, 30 s de início, 3 tentativas |
| Target group do ALB | A cada 20 s, timeout de 10 s, 1 sucesso para healthy, 3 falhas para unhealthy, só `200` é sucesso |
| ECS | Grace period de 60 s no deploy; o *circuit breaker* reverte se as tasks novas não ficarem saudáveis |

O endpoint confere as variáveis obrigatórias e faz ping ativo no serviço de autenticação do banco (timeout de 3 s).
Responde 503 com o resultado de cada checagem quando algo falha e nunca expõe valores de configuração.

## Alarmes

| Alarme | Destino |
|---|---|
| Taxa de respostas 5xx | Tópico SNS do projeto |
| Uso de memória das tasks | Tópico SNS do projeto |
| Hosts unhealthy no target group | Tópico SNS do projeto |
| Gasto acima do limite de alerta e do limite máximo | AWS Budgets |
| Falha persistente do cron | Mensagem retida na DLQ (SQS) após 3 tentativas |

## Telemetria de produto

Funil anônimo (tela inicial → chat → gate → lead → PDF) gravado em tabela própria, para medir conversão por etapa
sem identificar pessoas.

## Comportamento no ambiente da AWS

- **Graceful shutdown:** ao receber `SIGTERM`, o servidor para de aceitar conexões e encerra em até 25 s, abaixo dos
  30 s que o ECS espera antes de matar o processo. Requisições em voo não são cortadas no deploy.
- **Sem estado local:** qualquer task atende qualquer requisição; escalar é só aumentar o número de tasks.
- **ECS Exec** habilitado para abrir shell numa task em investigação, sem SSH.

## Runbooks

| Situação | Procedimento |
|---|---|
| Deploy | Push na `main`; o workflow faz build, push e atualização do serviço e espera estabilizar (3 a 4 minutos) |
| Deploy manual | Disparo do mesmo workflow pela interface do GitHub Actions |
| Rollback | Automático pelo *circuit breaker*; manual apontando o serviço para a revisão anterior da task definition |
| Verificação pós-deploy de conformidade | Consultar as sessões dos últimos 15 minutos e confirmar que versão de Termos e Política não está vazia; se estiver, bloquear o release |
| Smoke do cron | Invocar a Lambda manualmente com limite pequeno e conferir a resposta do backend (quantas sessões varreu e enriqueceu) |
| Cache da borda | Em geral dispensável: os bundles têm hash no nome e cada deploy gera nomes novos. Invalidação manual quando algo precisa ser purgado |
| Atualizar a distribuição CloudFront | Ler a configuração atual com ETag, editar e aplicar; a configuração fica versionada no repositório |
| Trocar modelo de IA | Alterar a variável de ambiente correspondente e reiniciar; sem mudança de código |

## Checklist pré-deploy

1. Lint verde em ambiente LF.
2. Testes unitários verdes.
3. Build do Vite verde.
4. Build da imagem de produção verde.
5. Container de produção local respondendo em `/`, `/healthz` e no endpoint do cron (com token correto e incorreto).
6. Idealmente, uma rodada do agente de teste E2E sem regressão.
