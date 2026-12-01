# 01 — Visão geral e escopo

## Contexto

O MeuCurri é um gerador de currículo **conversacional**. Em vez de um formulário longo, a pessoa conversa com um
agente de IA por texto, áudio, foto ou PDF e, em poucos minutos, recebe um currículo de uma página em PDF.

O produto nasceu dentro da unidade de graduação da empresa, como porta de entrada gratuita: o currículo é entregue
sem custo e, ao final, a pessoa pode autorizar (de forma separada e opcional) o contato com ofertas educacionais.

## O problema

- Boa parte dos jovens de 18 a 24 anos das classes C, D e E nunca fez um currículo ou tem uma versão mal
  estruturada.
- As ferramentas de currículo do mercado partem de formulários extensos, pensados para desktop e para quem já domina
  edição de documentos.
- Esse público usa smartphone de entrada como único dispositivo, com pacote de dados limitado, e prefere **falar** a
  digitar.

## Objetivos

| Objetivo | Como foi tratado |
|---|---|
| Currículo pronto em minutos, pelo celular | Conversa guiada com botões de resposta rápida, áudio com o mesmo destaque do teclado, PDF de uma página |
| Não inventar conteúdo | Princípio editorial "a IA articula, não inventa": todo bullet tem origem nas mensagens; faltou dado, o agente pergunta de novo |
| Custo de IA baixo por currículo | Menor modelo que resolve cada tarefa, raciocínio controlado, prompt caching e resumo do histórico (ver [10](10-agente-de-ia.md)) |
| Conformidade com LGPD e ECA Digital | Aferição de idade em duas camadas, consentimento de marketing separado e versionado, prova de consentimento imutável (ver [06](06-seguranca-e-privacidade.md)) |
| Operar sem time dedicado | Deploy automático, rollback automático, alarmes e cron gerenciado (ver [05](05-infraestrutura-e-deploy.md) e [07](07-observabilidade-e-operacao.md)) |

## Público

- **Principal:** jovens de 18 a 24 anos, classes C, D e E, em busca do primeiro emprego, recolocação ou mudança de
  área.
- **Restrição:** uso limitado a maiores de 18 anos, decisão de produto para simplificar a conformidade com o ECA
  Digital (Lei 15.211/2025).
- **Fora do público:** profissionais sêniores, candidaturas internacionais e quem precisa de otimização avançada para
  sistemas de triagem de RH.

## Escopo

### Dentro

- Tela inicial com aferição de idade por data de nascimento e opt-in de marketing desligado por padrão.
- Conta opcional (anônima por padrão; e-mail e senha; login social preparado atrás de *feature flag*).
- Chat multimodal: texto, áudio gravado no estilo "segurar para falar", foto e PDF de currículo antigo.
- Extração de dados de anexos (OCR e transcrição literal) e preenchimento incremental de um rascunho estruturado.
- Barra de progresso e resumo do que já foi coletado.
- Gate final com nome, WhatsApp e e-mail; conversão de sessão anônima em conta no mesmo passo.
- Geração do PDF de uma página, com redação final das descrições por IA restrita aos fatos coletados.
- Área logada: "meus currículos", "minha conta", alteração de consentimento e exclusão de conta.
- Enriquecimento de perfil de marketing **apenas** de quem autorizou, para direcionar a oferta (pré-vestibular ou
  pós-graduação).
- Telemetria de funil anônima.

### Fora (no retrato de maio de 2026)

- Múltiplos templates de PDF (o design previa três; um está implementado).
- Envio do PDF e do double opt-in por e-mail transacional (o token de double opt-in já é gerado; o envio não).
- Painel administrativo de conformidade.
- Integração formal com o CRM da empresa (o perfil de marketing já é produzido para esse consumo).
- Analytics de produto completo, testes A/B, tradução do currículo e versão para 16–17 anos com supervisão parental.

## Requisitos não funcionais

| Requisito | Decisão |
|---|---|
| Mobile-first | Layout desenhado a partir de 360 px, áreas de toque de pelo menos 44 px, interações principais no terço inferior da tela |
| Linguagem | PT-BR informal na voz da marca; o agente nunca corrige a gramática do usuário |
| Latência | Turno de chat de 2 a 6 s (sem streaming); diagramação do PDF em cerca de 200 ms |
| Conta não obrigatória | A conta é benefício, não barreira; a sessão anônima pode virar conta sem perder dados |
| PDF de uma página | A densidade tipográfica se ajusta ao conteúdo; nada é inventado para preencher espaço |
| Privacidade | Sem pixels de retargeting, sem perfilamento de quem não consentiu, IP cru fora do perfil de marketing |
