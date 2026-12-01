# 03 — Funcionalidades

Catálogo do que cada parte do sistema faz. Nomes de rotas e módulos são os do projeto; o código não é publicado.

## Rotas da interface

| Rota | O que faz |
|---|---|
| `/` | Tela inicial: data de nascimento com máscara e validação de 18 anos ou mais, opt-in de marketing desligado por padrão e aceite tácito de Termos e Política. Cria a sessão anônima. Usuário logado é redirecionado para a área dele |
| `/conta/criar` | Convite opcional para criar conta (pode pular sem perder nada). Login social preparado e oculto por *feature flag* até as credenciais existirem |
| `/conta/cadastro` | Cadastro com e-mail e senha |
| `/conta/recuperar` e `/conta/redefinir` | Esqueci a senha: dispara o e-mail e recebe o link para definir a senha nova |
| `/login` e `/auth/callback` | Login por e-mail e senha e retorno do login social |
| `/chat/:sessionId` | O produto: conversa multimodal, barra de progresso, resumo do que foi coletado e gate final embutido |
| `/meus-curriculos` | Lista de currículos salvos; "novo currículo" cria sessão direto no chat, sem repetir a tela de idade |
| `/minha-conta` | Perfil, consentimento de marketing (ligar e desligar) e exclusão de conta |
| `/novidades` | Página de novidades para usuários logados |
| `/privacidade` e `/termos` | Documentos legais |

## Server functions (RPC do servidor)

| Módulo | Funções | O que fazem |
|---|---|---|
| Sessões | criar sessão; criar sessão para usuário logado | Revalida a idade no servidor, registra IP, user agent e versões de Termos e Política, cria sessão e rascunho. Menor de idade vai para o log de bloqueios. A variante logada herda data de nascimento e consentimento da última sessão |
| Boas-vindas | iniciar conversa | Insere as três mensagens iniciais (estatística, dicas de uso, escolha de caminho). Idempotente |
| Chat | enviar mensagem | Roteia a mensagem: dois caminhos fixos sem IA ("já tenho currículo" e "vou começar do zero") e, nos demais casos, o orquestrador. Aplica rate limit por sessão |
| Anexos | processar anexo | Valida posse do arquivo, normaliza o MIME, chama transcrição (áudio) ou extração multimodal (imagem e PDF) com fallback, e entrega o texto ao orquestrador |
| Leads | criar lead | Grava o lead, calcula a origem do consentimento (manteve sim, manteve não, mudou para sim no gate, mudou para não no gate), gera token de double opt-in para quem não autorizou e encerra a sessão |
| PDF | gerar PDF; obter link assinado | Redige o texto final com IA restrita aos fatos, diagrama o PDF de uma página, sobe no storage privado e devolve URL assinada de 7 dias. Para quem tem conta, marca o currículo como salvo |
| Conta | atualizar perfil; ler e alterar consentimento; excluir conta | A exclusão apaga a PII, anonimiza leads, remove arquivos do storage e o usuário de autenticação, preservando apenas a prova de consentimento |
| Perfis | criar perfil a partir do auth; vincular sessão ao perfil | Upsert após cadastro e vínculo de sessão anônima ao perfil, exigindo prova de posse da sessão |
| Enriquecimento | enriquecer sessão; varredura em lote | Gera o perfil de marketing de quem autorizou (ver [04](04-dados-e-integracoes.md)). Em tempo real após o PDF e, de hora em hora, para quem autorizou e abandonou |
| Telemetria | registrar evento | Grava etapas do funil de forma anônima, com allowlist de eventos e de chaves de contexto |

## Rotas HTTP próprias do servidor

| Rota | O que faz |
|---|---|
| `GET /healthz` | Confere variáveis obrigatórias e faz ping no serviço de autenticação do Supabase com timeout de 3 s. Responde 200 ou 503 com o detalhe de cada checagem, sem expor valores |
| Rota da varredura de enriquecimento | Varredura de enriquecimento disparada pelo cron. Exige token Bearer; aceita limite de sessões por chamada |
| Estáticos | Servidos do build com `cache-control` imutável para arquivos com hash no nome e bloqueio de path traversal |

## Componentes de interface relevantes

| Componente | Comportamento |
|---|---|
| Gravador de áudio | Padrão "segurar para falar": grava no `pointerdown`, envia no `pointerup`, cancela na lixeira. Usa *pointer capture* para não perder o soltar do dedo, mínimo de 600 ms, limite de 2 minutos, medidor de nível em tempo real, cancelamento de eco e supressão de ruído |
| Botões de resposta rápida | O agente devolve opções clicáveis; botões já usados ficam desabilitados para não confundir o histórico |
| Barra de progresso | Calculada a partir dos campos preenchidos no rascunho, atualizada em tempo real |
| Anexos | Foto, PDF ou áudio de até 25 MB, com pré-visualização |
| Banner de salvar progresso | Sugere criar conta para guardar o currículo |
| Tema claro e escuro | Paleta escura calibrada para contraste AA |

## Etapas da conversa

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart TD
    A["Boas-vindas: 3 mensagens + 2 botões"] --> B{"Escolha"}
    B -->|"Já tenho currículo"| C["Pede o anexo (sem IA)"]
    B -->|"Vou começar do zero"| D["Pergunta o nome (sem IA)"]
    C --> E["Anexo processado e comentado pelo agente"]
    D --> F["Turnos com o orquestrador"]
    E --> F
    F -->|"dados suficientes"| G["Resumo e gate final"]
    F -->|"sinal de menoridade"| H["Sessão bloqueada e registrada"]
    G --> I["PDF de uma página + link assinado"]
    I --> J["Enriquecimento só com consentimento"]

    class A canal
    class B,C,D app
    class E,J ia
    class F destaque
    class G,H seg
    class I dados
    classDef canal fill:#E0F2FE,stroke:#0284C7,color:#0C4A6E,stroke-width:1.5px
    classDef app fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:1.5px
    classDef dados fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:1.5px
    classDef ia fill:#F3E8FF,stroke:#9333EA,color:#581C87,stroke-width:1.5px
    classDef seg fill:#FEE2E2,stroke:#DC2626,color:#7F1D1D,stroke-width:1.5px
    classDef destaque fill:#4F46E5,stroke:#312E81,color:#FFFFFF,stroke-width:2px
```

## Módulos puros (sem I/O, com testes)

| Módulo | O que faz |
|---|---|
| Normalização do currículo | Chave normalizada, merge e deduplicação de experiências, formação e idiomas, formatação de telefone. Fonte única usada pelo orquestrador e pelo PDF |
| Alocação de bullets | Reserva espaço para formação, habilidades e idiomas e distribui o restante da página entre os cargos em round-robin, com teto por recência (cargo atual até 5 bullets, antigos até 1) |
| Classificação geográfica | UF para macro-região, faixa etária e aderência à oferta (pré-vestibular ou pós-graduação) |
| Detecção de erro SSR | Reconhece quando o servidor HTTP do framework devolve um erro como JSON, para trocar por página de erro |
| Log estruturado | Uma linha JSON por evento, sem PII |
| Sanitização de telemetria | Allowlist de eventos e de chaves, só valores primitivos curtos |
