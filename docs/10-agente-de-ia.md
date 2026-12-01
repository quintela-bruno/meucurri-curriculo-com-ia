# 10 — O agente de IA e a eficiência de custo

O "agente" do MeuCurri não é um modelo único. São componentes especializados, cada um com o menor modelo que resolve
a tarefa, e um renderizador determinístico que não usa IA.

## Componentes

| Componente | Função | Modelo padrão | Parâmetros |
|---|---|---|---|
| Orquestrador conversacional | Conduz a entrevista, decide a próxima pergunta, articula o que a pessoa contou em linguagem profissional, extrai dados para o rascunho, sugere a hora do resumo, detecta menoridade | `gpt-5-nano` | Raciocínio `low`, Structured Outputs estrito, prompt caching |
| Resumidor de histórico | Condensa mensagens antigas em um parágrafo de cerca de 150 tokens | Mesmo modelo do orquestrador | Raciocínio `minimal`, chave de cache própria |
| Extrator visual | OCR e extração fiel de foto ou PDF, sem resumir | `gpt-4.1-mini`, com fallback para `gpt-5-mini` | Raciocínio enviado só a modelos que o aceitam |
| Transcritor de áudio | Transcrição literal em português, sem corrigir gramática | `whisper-1` | Dica de contexto para nomes próprios e vocabulário |
| Redator do currículo | Lapida o resumo profissional e os bullets das experiências no padrão que recrutador e triagem automática leem bem | `gpt-5-nano` | Raciocínio `low`, Structured Outputs estrito, timeout de 25 s, desligável para teste A/B |
| Enriquecimento de marketing | Normaliza escolaridade, área e situação de trabalho de quem autorizou | `gpt-5-nano` | Raciocínio `minimal`, Structured Outputs estrito, uma chamada por sessão |
| Diagramador do PDF | Layout de uma página A4 | Nenhum (`pdf-lib`) | Alocação adaptativa de bullets |

Todos os modelos e esforços de raciocínio são configuráveis por variável de ambiente: trocar de modelo não exige
mudança de código.

## Orquestrador

### Contrato

A cada turno, o modelo devolve um objeto validado por JSON Schema estrito com:

- a mensagem ao usuário e o tipo dela (texto, botões de resposta rápida ou confirmação sim/não);
- os elementos interativos (botões e ações primária e secundária);
- as informações extraídas da fala (dados pessoais básicos, área-alvo, resumo e itens a acrescentar em experiências,
  formação, habilidades e idiomas);
- a ação sugerida: continuar, mostrar o resumo ou bloquear por menoridade, com motivo e evidência.

### Contexto enviado

1. Prompt de sistema estável (cerca de 700 tokens), primeiro na mensagem para aproveitar o cache.
2. Fotografia atual do rascunho, como mensagem de sistema.
3. Resumo das mensagens antigas, quando existe.
4. As **12 mensagens mais recentes** na íntegra, com o texto extraído de anexos anexado à mensagem original.

O resumo só é regenerado quando há pelo menos **6 mensagens novas** fora da janela. Se a geração falhar, o turno
segue sem resumo: a falha nunca bloqueia o usuário.

### Merge no rascunho

| Campo | Estratégia |
|---|---|
| Experiências, formação, idiomas | Concatenação com deduplicação por chave normalizada |
| Habilidades | Concatenação com deduplicação |
| Nome, idade, cidade, UF, área-alvo, resumo | Primeira escrita vence (não sobrescreve o que já foi dito) |

### Regras que vieram dos testes

O agente de teste E2E orientou três regras de condução, incorporadas ao prompt:

- não repetir pergunta já feita, mesmo reformulada;
- parar de pedir experiências depois de duas coletadas e priorizar o fechamento em conversas longas;
- marcar explicitamente mensagens de confirmação para não confundir com a pergunta anterior.

### Caminhos sem IA

As duas primeiras escolhas ("já tenho currículo" e "vou começar do zero") são respondidas por texto fixo, sem chamada
de modelo: menos latência e menos custo no início, quando o roteiro é previsível.

### Detecção de menoridade

Se a conversa indicar menoridade, o orquestrador devolve a ação de bloqueio com a evidência. O servidor marca a
sessão como bloqueada, registra a evidência no log de bloqueios e grava a mensagem de encerramento; a interface trava
o campo de entrada. Mensagens futuras naquela sessão recebem resposta fixa.

## Anexos

- Tipos aceitos: JPEG, PNG, WebP, HEIC/HEIF, PDF e os formatos comuns de áudio (WebM, Ogg, MP3, MP4/M4A, WAV, AAC).
  MIME é normalizado (sem parâmetros de codec) e, se desconhecido, deduzido pelo prefixo.
- Limite de 25 MB, igual ao do Whisper.
- **Fallback de PDF:** dispara em erro explícito **e** em resposta vazia (200 dizendo que não há conteúdo legível),
  retentando com um modelo de outra família.
- **Guardas de áudio:** arquivos minúsculos (só cabeçalho) não vão ao Whisper; a alucinação típica em silêncio é
  filtrada e trocada por um aviso.
- Erros viram mensagens amigáveis por tipo: limite de taxa, crédito ou chave inválida, falha genérica.

## Redator do currículo

Roda uma vez, na geração do PDF, sobre o rascunho final:

- usa **apenas** os fatos do rascunho;
- cargo, empresa e período são reatados pelo índice do rascunho original, então a IA não consegue criar nem trocar
  empregador;
- se a IA esvaziar um cargo, volta aos bullets originais (nunca deixa um cargo mais pobre);
- timeout, falha ou JSON inválido renderizam o rascunho cru, preservando o comportamento anterior.

## Modos de falha

| Falha | Comportamento |
|---|---|
| Resposta fora do schema | Não ocorre em modo estrito; erro do servidor cai numa mensagem amigável pedindo para repetir |
| Limite de taxa da API | Mensagem pedindo para tentar em alguns segundos |
| Sem crédito ou chave inválida | Mensagem de serviço indisponível |
| Falha do resumo de histórico | Turno segue só com a janela recente |
| Falha do redator | PDF com o rascunho cru |
| Falha no enriquecimento | Não afeta o usuário (disparo sem espera); o cron de hora em hora tenta de novo |

## Eficiência de custo

O custo por currículo, somando IA e banco, ficou **bem abaixo da média de mercado para uma ferramenta desse tipo**. O
maior ganho veio de escolher o modelo e o esforço de raciocínio certos para cada componente; as demais técnicas
atacam o que sobra em conversas longas.

| Técnica | O que reduz | Onde rende mais |
|---|---|---|
| Modelo nano em vez de mini no orquestrador, no redator e no enriquecimento | Preço por token de entrada e de saída | Todas as conversas |
| Esforço de raciocínio baixo ou mínimo | Tokens de raciocínio no output | Todas as conversas |
| Structured Outputs estrito | Retentativas por JSON inválido | Todas as conversas |
| Prompt caching do prefixo estável | Preço do input repetido a cada turno | Conversas curtas, em que o prefixo pesa mais no total |
| Resumo do histórico com janela de 12 mensagens | Volume de input (50 a 60% menor em conversas longas) | Conversas com mais de 20 turnos |
| Caminhos fixos sem IA nas duas primeiras escolhas | Chamadas de modelo no início previsível do roteiro | Início de toda conversa |
| Whisper dedicado para áudio | Custo da transcrição frente a um modelo multimodal generalista | Conversas com áudio |
| Supabase no plano gratuito | Custo fixo de banco, storage e banda | Até cerca de 1.000–2.000 currículos por mês |

Exceção consciente: a leitura de anexos usa um modelo mini, porque os modelos nano não leem PDF de fato (ver
[09](09-decisoes-e-aprendizados.md)). A hospedagem na AWS e suas técnicas de economia estão em
[05](05-infraestrutura-e-deploy.md).
