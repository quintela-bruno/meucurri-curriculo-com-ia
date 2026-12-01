# 06 — Segurança e privacidade

O produto trata dados pessoais de jovens e capta consentimento de marketing. Por isso a segurança foi tratada em três
frentes: controle de acesso no banco, endurecimento da aplicação e conformidade com LGPD e ECA Digital.

## Autenticação

- **Sessão anônima por padrão.** A tela inicial cria um usuário anônimo no Supabase Auth; toda a jornada funciona sem
  conta.
- **Conversão sem perder dados.** No gate final ou na tela de conta, a sessão anônima vira conta com e-mail e senha
  (ou login social) mantendo o mesmo identificador de usuário. O vínculo de sessões a um perfil exige prova de posse
  (mesmo usuário, ou token de acesso anônimo cujo `sub` é o dono da sessão): conhecer o UUID da sessão não basta.
- **Login social** implementado direto pelo SDK do Supabase e oculto por *feature flag* até as credenciais dos
  provedores serem configuradas.
- **Recuperação de senha** pelo fluxo nativo do Supabase.

## Autorização

| Camada | Controle |
|---|---|
| Banco | RLS em todas as tabelas. Policies de posse nas tabelas do usuário; nenhuma policy nas tabelas sensíveis (só a credencial de serviço acessa) |
| Storage | Buckets privados; caminho prefixado por usuário e sessão; policies de posse; PDFs só por URL assinada de 7 dias |
| Server functions | Middleware valida o JWT em toda chamada e entrega ao handler um cliente do próprio usuário. Checagem explícita de posse antes de ler sessão, rascunho ou anexo |
| Credencial de serviço | Só em arquivos de sufixo `.server`; a convenção de nome e o *import protection* do framework impedem que ela entre no bundle do navegador |
| Endpoint do cron | Token Bearer lido do Secrets Manager pela Lambda |

## Auditoria e endurecimento

Uma auditoria de segurança dedicada, em maio de 2026, consolidou o endurecimento da aplicação num único PR:

| Controle | O que foi aplicado |
|---|---|
| Posse no vínculo de sessão a perfil (contra IDOR) | Exigência de prova de posse da sessão; login social por vínculo de identidade que preserva o uid |
| Proteção dos endpoints de IA pagos | Rate limit por sessão, numa janela de 60 minutos, no chat e nos anexos. Política *fail-open* deliberada: se a contagem não responder, a disponibilidade prevalece |
| Headers de segurança | `X-Content-Type-Options: nosniff`, `Referrer-Policy: strict-origin-when-cross-origin` e HSTS (só quando a requisição chegou por HTTPS) |
| Erros sem detalhe interno | Mensagens de erro de banco e storage expostas como códigos genéricos, com o detalhe só no log do servidor |
| Path traversal | Rejeição de `..` no caminho de anexos e no servidor de estáticos |
| Preservação de evidência | Prova de consentimento que sobrevive à exclusão da conta |

Uma segunda auditoria, focada em arquitetura e velocidade de iteração, criou a rede de testes e a CI (ver
[08](08-qualidade-e-engenharia.md)).

## Segredos

- Na AWS: Secrets Manager, injetado pelo ECS como variável de ambiente; nada em arquivo dentro da imagem.
- Desenvolvimento: `.env` versionado só com valores públicos (URL e chave publicável, feitas para o navegador);
  segredos em `.env.local`, fora do git e fora do contexto de build Docker.
- CI/CD: OIDC, sem chave de longa duração; trust da role restrito ao repositório e à branch `main`.
- A chave da OpenAI é tratada como segredo de produção: vive só no Secrets Manager e no `.env.local` de quem desenvolve.

## Rede

- Tasks aceitam tráfego apenas do security group do ALB; saída limitada a HTTPS e DNS.
- HTTPS na borda pelo CloudFront, com TLS 1.2 ou superior.
- HSTS emitido corretamente atrás de CloudFront e ALB graças a um header de origem que carrega o protocolo original do
  visitante (o ALB reescreve o `x-forwarded-proto` interno).

## LGPD

| Requisito | Como foi atendido |
|---|---|
| Consentimento de marketing específico, separado e opcional | Toggle independente do uso do produto, desligado por padrão; aceite de Termos e Política não é condicionado ao marketing |
| Prova do consentimento | Texto exato apresentado gravado no momento da ação, com IP, user agent, versões de Termos e Política e data |
| Imutabilidade | Histórico append-only: toda mudança gera linha nova; nunca `UPDATE` ou `DELETE` |
| Versionamento de documentos | Versões de Termos e Política gravadas em cada sessão, com fallback que trata variável vazia e verificação pós-deploy de que a versão gravada nunca fica em branco |
| Direito de eliminação | Exclusão de conta apaga sessões, mensagens, rascunhos e PII de leads e remove explicitamente os arquivos do usuário nos dois buckets (o storage fica fora da cascata de chaves estrangeiras), comprovado por smoke de exclusão no ambiente implantado |
| Minimização | Perfil de marketing só para quem autorizou; opt-out apaga o perfil; sem IP cru no perfil; telemetria anônima por desenho |
| Transparência | Transferência internacional (IA hospedada fora do país) declarada na Política |
| Retenção | Links de PDF expiram em 7 dias; política de expiração de anexos prevista |

## ECA Digital

| Requisito | Como foi atendido |
|---|---|
| Aferição de idade além de checkbox | Data de nascimento com validação de 18 anos ou mais no cliente |
| Defesa em profundidade | Revalidação no servidor ao criar a sessão |
| Registro | Cada tentativa de menor fica no log de bloqueios, com motivo |
| Detecção secundária | O orquestrador interrompe a sessão se a conversa indicar menoridade (por exemplo, menção à série escolar); a sessão é bloqueada e a evidência registrada |
| Sem perfilamento agressivo | Sem pixel de rede social nem retargeting cruzado |

## Ameaças consideradas

| Ameaça | Mitigação |
|---|---|
| IA inventa experiência | Princípio editorial no prompt, redator restrito aos fatos do rascunho e reatando cargo, empresa e período pelo índice original |
| Custo de IA disparado por abuso | Rate limit por sessão e modelos nano com esforço de raciocínio baixo |
| Acesso a dados de outro usuário | RLS, checagens de posse, caminhos de storage prefixados e URLs assinadas |
| Menor burlando a aferição | Validação no servidor e detecção na conversa |
| Uso de lead sem consentimento | Consentimento atual viaja junto do lead; o contrato com o CRM exige respeitá-lo |
| Exposição de credencial pelo repositório | Segredos fora do git e da imagem; OIDC no deploy |
