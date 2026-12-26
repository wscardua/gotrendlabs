# GoTrendLabs

O GoTrendLabs está em hibernação desde 26/12/2026. A aplicação de produção foi desligada. O [runbook de hibernação](docs/specs/operations/project-hibernation.md) registra o backup, a retirada da infraestrutura e os passos para reativação.

Google Play — acesso à produção (15/11/2026): solicitação recebida pela Google às12:07 de São Paulo, após autorização do titular. Pedido em análise; Production ainda Inactive, sem rollout público. [Recibo e limites](docs/specs/operations/mobile-play-production-access-20261115.md).

Android1.2.6+20 (15/11/2026): AAB assinado da main, testes/CI/deploy/validações aprovados e envio confirmado ao teste fechado Alpha. Estado Google: Changes in review, quick checks em andamento; disponibilidade final e instalação ainda não confirmadas. Faixa Novo por48h desde a publicação; APK direto do site preservado. [Recibo vigente](docs/specs/testing/mobile-new-publication-release-20-20261115.md).

Analyst editorial e faixa Novo (14/11/2026): PR #213 integrada e implantada, com avaliação editorial antes de publicar, auditoria de motivos e janela de 48h contada da publicação. CI/builds/deploy/smoke aprovados; persona/estilo e retenção de auditoria de 30 dias aplicados. Qualidade real do modelo ainda sem avaliação paga; código Flutter integrado com distribuição separada. [Fonte vigente e plano de ativação](docs/specs/testing/analyst-editorial-closeout-20261114.md).

Verificação AdSense (08/11/2026): PR #211 integrada e implantada; `/ads.txt` público e meta única no head compartilhado confirmados por HTTPS, sem script/anúncios. CI completo e deploy aprovados; revisão/aprovação Google ainda pendentes de ação do proprietário. [Spec](docs/specs/features/adsense-verification.md) e [evidências/estado de publicação](docs/specs/testing/adsense-verification-20261108.md).

Convite contextual da grade web (07/11/2026): integrado pela PR #205, implantado e validado em produção; CI/main/deploy e smoke aprovados. Preenche apenas espaços restantes, com cinco recursos da plataforma e estado estável por visita. Branch local `feature/web-market-grid-invite` preservada. [Fonte da verdade e evidências](docs/specs/testing/web-grid-invite-closeout-20261107.md).

Fechamento em 2026-10-25: PRs #177 e #178 integradas, testes/build/deploy web/API aprovados, migrations 0037/0038 e ACL mínima confirmadas em produção. O mercado 35 mostra 100 GT₵, 1 participante e integridade válida. Distribuição Flutter ainda pendente. [Recibo produtivo](docs/specs/testing/resolution-reliability-production-closeout-20261025.md) e [roteiro](docs/specs/operations/resolution-reliability-rollout.md).

Implementação publicada em web/API em 2026-10-25: o ledger informa valor liberado, ganho líquido e total recebido; mercados resolvidos preservam volume/participação final. A versão desta branch simplifica `/wallet/` para priorizar saldo e extrato, enquanto o código Flutter mantém o detalhamento do retorno. Distribuição mobile pendente. [Evidências](docs/specs/testing/resolution-reliability-results.md).

Atualização 2026-10-17: participantes públicos humanos + bots distintos e ações de posição web implantados pela [PR #168](https://github.com/wscardua/gotrendlabs/pull/168), com CI/build/deploy e smoke produtivo aprovados. [Evidências e limites](docs/specs/testing/participants-closeout-20261017.md). O código Flutter está validado; distribuição aos apps instalados exige próxima release mobile.

GoTrendLabs e uma rede social de previsoes com moeda educativa, reputacao publica e resolucao auditavel de mercados. O produto combina uma interface web server-rendered em Django com uma API de dominio em FastAPI e persistencia em PostgreSQL.

## MCP editorial — implantação ativa e piloto

OAuth interativo e credenciais de serviço implementados, com FastAPI autoritativa, MCP sem banco e gestão/revisão no Admin Ops. Novas publicações humanas/MCP exigem parecer atual e configuração de fechamento completa. PR #136/Actions aprovados; MCP habilitado em produção com configuração isolada. Primeiras reinstalações permanecem desligadas até ativação explícita. Consulte o [runbook do piloto](docs/guides/mcp-editorial-pilot.md), [fechamento/evidências](docs/specs/testing/mcp-closeout-20261007.md), [aceite](docs/specs/testing/mcp-editorial-results.md) e [prompt de radar Dot](docs/guides/dot-editorial-radar.md). [HTTPS/isolamento/grants produtivos conferidos](docs/specs/testing/mcp-production-rollout-20261007.md); Dot/piloto autenticado permanecem pendentes.

## Stack

- Django 4.2 para paginas publicas, areas autenticadas e Admin Ops customizado.
- FastAPI para contratos de dominio, autenticacao, mercados, previsoes, comentarios, filas e operacoes administrativas.
- PostgreSQL 16 para usuarios, sessoes, mercados, opcoes, previsoes, wallet, comentarios e trilha operacional.
- HTMX e JavaScript leve em `apps/web/static/js/gotrendlabs.js` para interacoes parciais e estado local simples.
- CSS proprio em `apps/web/static/css/gotrendlabs.css`, com suporte a dark mode via `localStorage`.

## Estrutura

### Estrutura vigente

- `config/`: settings, URLs e WSGI/ASGI do Django.
- `apps/api/backend_api/`: app FastAPI, schemas Pydantic, seguranca e conexao Postgres.
- `apps/web/django/`: apps Django (`accounts`, `markets`, `core`, `admin_ops`, `wallet`, `profiles`, `agents`, `communications` e `system_logs`) com labels historicos preservados.
- `apps/web/templates/`: templates compartilhados da camada web Django.
- `apps/web/static/`: assets compartilhados da camada web Django.
- `packages/contracts/openapi/gotrendlabs-api.json`: snapshot OpenAPI versionado da FastAPI.
- `docs/specs/`: fonte principal de arquitetura, features, fluxos e criterios de aceite.
- `.agents/skills/`: skills locais, descobertas automaticamente pelo Codex, usadas para orientar implementacao por camada.

### Estrutura alvo do monorepo

A reorganizacao esta sendo feita em etapas para reduzir risco. FastAPI, operacao, apps Django, templates e assets web ja vivem nos caminhos novos; os labels Django historicos continuam preservados para nao renomear tabelas nem quebrar migrations.

- `apps/api/`: casa da FastAPI e da autoridade de dominio do produto.
- `apps/web/`: casa da web Django, incluindo apps em `apps/web/django/`, templates compartilhados e assets.
- `apps/mobile/`: reserva para o futuro frontend mobile; nenhum projeto Flutter ou spec tecnica mobile e criado nesta fase.
- `packages/contracts/`: snapshot OpenAPI versionado e futura casa de clientes gerados quando houver consumidor real.
- `ops/`: deploy de producao, scripts operacionais e estado Docker local ignorado pelo Git.
- `docs/audits/`: relatorios de auditoria e seguranca.
- `tools/`: ferramentas de desenvolvimento do repositorio inteiro.
- `.agents/skills/`: skills versionadas e descobertas pelo Codex para todo o repositorio.

Guardrail arquitetural: FastAPI concentra dominio, inteligencia, IA, wallet, reputacao, badges, resolucao, auditoria e integracoes. Django web/Admin Ops e o futuro mobile sao clientes desses contratos e nao devem duplicar regra critica.

## Setup local

Crie e ative um ambiente Python:

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Suba o Postgres:

```bash
docker compose --env-file .env.db-admin.local up -d postgres
```

Execute as migrations:

```bash
python manage.py migrate
python -m ops.scripts.setup_local_auth_boundary
```

Depois da separacao de roles, execute migrations seguintes com `python -m ops.scripts.migrate_with_role` e reaplique `python -m ops.scripts.auth_db_boundary apply`. O script de setup local cria a credencial de migracao em `.env.migrate.local` (ignorada pelo Git), separa o proprietario da tabela de usuarios e verifica que Django nao pode atualizar `password`.

Em dois terminais, rode a API e o Django:

```bash
python -m uvicorn apps.api.backend_api.main:app --reload --port 8001 --env-file .env.api.local
python manage.py runserver 127.0.0.1:8000
```

Antes de iniciar, copie `.env.db-admin.example` para `.env.db-admin.local` e defina a senha do PostgreSQL local; use esse arquivo apenas no comando Docker acima. Copie `.env.api.example` para `.env.api.local`, preencha `FASTAPI_POSTGRES_PASSWORD`, gere `GOTRENDLABS_PASSWORD_PEPPER` com Base64 de 32 bytes aleatorios (`python -c 'import base64,secrets; print(base64.b64encode(secrets.token_bytes(32)).decode())'`) e gere a chave dedicada do TOTP com `python -c 'from cryptography.fernet import Fernet; print(Fernet.generate_key().decode())'`, atribuindo o resultado a `GOTRENDLABS_TOTP_ENCRYPTION_KEY`. Os dois arquivos sao ignorados pelo Git e devem ter permissao `0600`. A API recebe a credencial FastAPI, o pepper e a chave TOTP; Django e daemon recebem somente a credencial Django. Para definir a senha de um administrador existente, rode `.venv/bin/python -m apps.api.backend_api.bootstrap_admin_password --username admin` e digite a senha no prompt.

Acesse:

- App web: `http://127.0.0.1:8000/`
- Login: `http://127.0.0.1:8000/login/`
- Admin Ops: `http://127.0.0.1:8000/admin-ops/`
- FastAPI: `http://127.0.0.1:8001/docs`

## Configuracao

Variaveis relevantes:

```bash
POSTGRES_DB=gotrendlabs
POSTGRES_HOST=127.0.0.1
POSTGRES_PORT=5432
DJANGO_POSTGRES_DB=gotrendlabs
DJANGO_POSTGRES_USER=gotrendlabs_django
DJANGO_POSTGRES_PASSWORD=gotrendlabs_django_password
DJANGO_POSTGRES_HOST=127.0.0.1
DJANGO_POSTGRES_PORT=5432
BACKEND_API_URL=http://127.0.0.1:8001
GOTRENDLABS_RUNTIME_CONFIG_PATH=.runtime/platform_config.json
GOTRENDLABS_SMTP_PASSWORD=
GOTRENDLABS_SMTP_API_KEY=
GOTRENDLABS_RESEND_API_KEY=
GOTRENDLABS_PUSH_ENABLED=0
GOTRENDLABS_PUSH_PROVIDER=none
GOTRENDLABS_PUSH_DRY_RUN=1
GOTRENDLABS_FCM_CREDENTIALS_JSON=
RECAPTCHA_ENABLED=0
RECAPTCHA_SITE_KEY=
RECAPTCHA_SECRET_KEY=
```

O `.env` compartilhado contem apenas a credencial Django. A credencial FastAPI fica em `.env.api.local`; a de bootstrap do container fica em `.env.db-admin.local` e nunca e carregada pela aplicacao. O arquivo `.env.example` e apenas modelo versionado; a aplicacao le o `.env` local ou variaveis ja exportadas no ambiente.

O modo manutencao do Admin Ops e salvo em `GOTRENDLABS_RUNTIME_CONFIG_PATH` para continuar funcionando sem conexao com o banco. Configuracoes nao sensiveis de email ficam no banco; senha/API key SMTP devem ficar somente em `GOTRENDLABS_SMTP_PASSWORD` ou `GOTRENDLABS_SMTP_API_KEY`, e a API key Resend deve ficar somente em `GOTRENDLABS_RESEND_API_KEY`. Push mobile nasce desligado com provider `none`/dry-run; credencial FCM futura deve ficar apenas em `GOTRENDLABS_FCM_CREDENTIALS_JSON` ou secret manager, nunca no Git/Admin Ops.

Para ativar o reCAPTCHA v2 checkbox no cadastro e nos envios públicos de sugestão/feedback, preencha `RECAPTCHA_SITE_KEY`, `RECAPTCHA_SECRET_KEY` e use `RECAPTCHA_ENABLED=1`. A site key é pública; a secret key deve ficar apenas no ambiente do servidor.

Para usar SQLite em tarefas rapidas de Django:

```bash
GOTRENDLABS_USE_SQLITE=1 python manage.py migrate
```

## Testes

Rode a suite principal:

```bash
python manage.py test
```

Os testes cobrem contratos de API, renderizacao web, fallback local de desenvolvimento, Admin Ops, wallet, comentarios, previsoes e fluxos autenticados.

Valide o snapshot OpenAPI versionado:

```bash
python packages/contracts/export_openapi.py --check
```

Quando alterar endpoints, payloads ou schemas da FastAPI, regenere o contrato no mesmo PR:

```bash
python packages/contracts/export_openapi.py
```

## Deploy MVP em EC2

O deploy de producao fica em `ops/deploy/production/` e usa Docker Compose na EC2 para subir Caddy, Django, FastAPI e o daemon operacional. O PostgreSQL de producao deve ser gerenciado fora do Compose, por exemplo em Amazon RDS.

A base AWS de producao foi provisionada em `us-east-1` com EC2 ARM gerenciada por SSM, RDS PostgreSQL privado, CloudWatch minimo, Secrets Manager/Parameter Store e role OIDC para GitHub Actions. O deploy automatico ainda depende da criacao segura de `.env.prod` fora do Git na EC2.

Arquivos principais:

- `Dockerfile`: imagem da aplicacao.
- `.env.prod.example`: modelo de variaveis de producao sem segredos reais.
- `ops/deploy/production/docker-compose.yml`: servicos de producao.
- `ops/deploy/production/Caddyfile`: HTTPS automatico e proxy reverso.
- `ops/deploy/production/deploy.sh`: fluxo de deploy na EC2.
- `.github/workflows/deploy.yml`: testes em `main` e deploy futuro via SSM.

Consulte `ops/deploy/production/README.md` para a instalacao inicial e os comandos de deploy.

## Specs e skills

Antes de alterar comportamento, consulte:

- `docs/specs/architecture/frontend-web.md`
- `docs/specs/architecture/backend-api.md`
- `docs/specs/architecture/admin-ops.md`
- `docs/specs/architecture/database.md`
- `docs/specs/features/`
- `docs/specs/testing/`

Skills locais uteis:

- `.agents/skills/gotrendlabs-architecture-guard/SKILL.md`
- `.agents/skills/gotrendlabs-django-web/SKILL.md`
- `.agents/skills/gotrendlabs-fastapi-domain/SKILL.md`
- `.agents/skills/gotrendlabs-test-strategy/SKILL.md`
- `.agents/skills/gotrendlabs-postgres-modeling/SKILL.md`
- `.agents/skills/gotrendlabs-software-architect/SKILL.md`
- `.agents/skills/gotrendlabs-review-branch-impact/SKILL.md`

## Regras atuais importantes

- Analytics próprio: `/admin-ops/analytics/` apresenta navegação, retenção e saúde da medição. A v0.7, implantada e validada tecnicamente em produção pela PR #166, compara sessões/participação de Web e App mobile com eventos existentes, sem exigir atualização do Flutter; Web inclui navegador de celular. Filtros de navegação, retenção global de 90 dias e recepção operacional por plataforma têm escopos explícitos. Configure `GOTRENDLABS_GEOLITE_CITY_PATH` com uma base GeoLite City local para estado/cidade aproximados; sem ela a coleta continua, mas geografia fica desconhecida. Django e FastAPI compartilham `GOTRENDLABS_ANALYTICS_PROXY_SECRET` para o proxy da web. Apenas proxies configurados em `GOTRENDLABS_ANALYTICS_TRUSTED_PROXY_CIDRS` autorizam uso de `X-Forwarded-For`. Consulte a [spec](docs/specs/features/first-party-analytics.md), o [contrato](docs/specs/contracts/analytics-events.md) e o [aceite de usabilidade](docs/specs/testing/analytics-usability-acceptance.md) para definições, evidências e limites. Evidências e limites no [recibo produtivo](docs/specs/testing/analytics-production-20261012.md) e em `WFLOW-20261012-ANALYTICS-CLOSEOUT`.

- Handles publicos sao canonicos no formato `@nome`, nascem automaticamente do nome publico e preservam unicidade com sufixo.
- Os cards de destaque do feed priorizam ate dois mercados publicados nao cancelados com mais visualizacoes; empate usa o mercado mais novo.
- Marcacoes editoriais de destaque continuam existindo para curadoria, mas nao superam a ordenacao por visualizacoes no card principal da home.
- Os filtros da home sao ordenacoes/recortes client-side: tendencia, novos, aberto, encerrado, resolvidos, volume, mais curtidas, favoritos pessoais autenticados e minhas previsoes.
- O dashboard do Admin Ops consome o resumo staff da FastAPI (`/admin/dashboard-summary`) e acompanha saúde operacional; criação de mercados fica concentrada na área `Mercados`.
- GTL Credits sao educativos e nao representam dinheiro real.

## Operação editorial

Para criar e revisar mercados, consulte o [manual editorial](docs/editorial/manual-editorial.md) e use a [ficha de mercado](docs/editorial/ficha-de-mercado.md) como modelo do documento único do parecer; o [checklist de publicação](docs/editorial/checklist-de-publicacao.md) orienta a conferência humana sem criar campos adicionais. O documento reúne fontes, URLs e evidências. Staff encontra esses materiais em `/admin-ops/editorial/` e atalhos no editor de mercados. A [spec editorial](docs/specs/features/editorial-governance.md) define o escopo; a FastAPI bloqueia a publicação sem aprovação humana atual e configuração válida de fechamento.

## Exclusão de mercados em preparação/revisão

No Admin Ops, `Excluir mercado` leva à confirmação para drafts em preparação ou revisão. A FastAPI exige staff/MFA e revisão atual, bloqueia mercados publicados/com previsões/provas e remove fisicamente mercado, opções, parecer e revisões. As migrations `editorial_integrations.0006_prepublication_deletion` e `admin_ops.0026_deleted_market_thumbnail_receipts` devem ser aplicadas antes do novo runtime. [Contrato e regras](docs/specs/contracts/market-lifecycle.md), [aceite](docs/specs/testing/market-deletion-acceptance.md). Implantado pela PR #156, com migrations/grants e smoke técnico aprovados; [recibo produtivo](docs/specs/testing/prepublication-editorial-production-20261011.md). Aprovar e confirmar o parecer registra responsabilidade humana sem exigir frases específicas no documento.

## Thumbnails IA no Admin Ops

Rascunhos existentes possuem **Gerar thumbnail**, **Gerar outra** e **Desfazer troca**, com seleção para o salvamento existente. Worker dedicado: `python -m apps.api.backend_api.thumbnail_worker`. Desligado por default; modelos/cotas/retenção em Configurações do Sistema, Bedrock Core default e credencial Bedrock do executor. [Runbook completo](docs/guides/admin-ai-thumbnails-runbook.md), [spec](docs/specs/features/ai-market-thumbnails.md), [aceite](docs/specs/testing/ai-thumbnails-acceptance.md). Duas gerações reais Core concluídas no DEV; rollout/habilitação produtiva concluídos pela PR #143, com executor/grants/mounts e health verificados. Smoke humano/MFA e inferência/qualidade visual produtivos pendentes; estado atual no workflow de fechamento.

### Imagens de badges por IA

Criar/editar badge permite gerar um par 1:1 (tema claro e escuro), regenerar e desfazer, confirmando ambos no salvamento existente. O editor informa Gerando/Aguarde e recupera trabalhos ativos na recarga, na mesma sessão. Executor e parâmetros compartilhados com thumbnails; habilitação própria off por default. Limites globais/operador contam 2 imagens por par e 1 por thumbnail; limite por item conta solicitações. [Spec](docs/specs/features/ai-badge-images.md), [runbook](docs/guides/admin-ai-badge-images-runbook.md), [testes](docs/specs/testing/ai-badge-images-acceptance.md). Implementação local; publicação/homologação produtiva pendentes.

No DEV com worktrees, `GOTRENDLABS_MEDIA_ROOT` pode apontar Django para a mídia existente; mantenha `GTL_THUMB_PUBLIC_ROOT` e `GTL_BADGE_PUBLIC_ROOT` alinhados para os produtores de arquivos. Não substitua o diretório `media/` versionado por um symlink.

Agenda estruturada: [spec](docs/specs/features/market-resolution-agenda.md), [runbook](docs/operations/resolution-agenda-runbook.md) e [aplicação produtiva vigente](docs/operations/resolution-agenda-application-20261018.md). O Painel de contratos diferencia estado real, horários previstos e registros efetivos; apresenta Hoje, intervalos, etapas sem data e identificação acessível por mercado. Correção da interface implantada pela PR #173, CI/build/deploy Actions 39136374800 e smoke técnico produtivo aprovados: [fechamento e limites](docs/specs/testing/contracts-timeline-closeout-20261018.md). As notas de preparação/rollout abaixo são históricas e não substituem esses recibos.


## 17/10/2026 — Preparação do fechamento da resolução prevista

Contrato final e evidências consolidados em [fechamento da agenda](docs/specs/testing/resolution-agenda-closeout-20261017.md). Branch feature/structured-resolution-agenda preservada; implementação validada localmente e fechamento GitHub/produção em preparação, condicionado à aprovação prévia da descrição da PR solicitada pelo usuário. Não declarar dados migrados ou release mobile distribuída por deploy web/API. Workflow WFLOW-20261017-RESOLUTION-AGENDA-CLOSEOUT.


### 17/10/2026 — Rollout e correção MCP da agenda

PR #170 integrada; migrations da agenda aplicadas. Serviço MCP restaurado após falha na imagem isolada; correção permanente/CI em preparação. Fonte vigente e recibo: [fechamento da agenda](docs/specs/testing/resolution-agenda-closeout-20261017.md). O backfill das agendas segue revisão explícita; deploy web/API não distribui Flutter.

## Confiabilidade da resolução — implementação local de 25/10/2026

Resolução administrativa passa a exigir identidade do mercado e chave UUID, com consulta de confirmação após timeout e proteção de concorrência/replay. A janela de revisão começa no instante registrado pelo servidor; verificações de previsões/resultado são exibidas antes da selagem final. Migrations `markets.0037_market_resolution_request` e `markets.0038_limit_resolution_request_privileges` criam recibos imutáveis e restringem a ACL efetiva. [Contrato](docs/specs/contracts/market-lifecycle.md), [decisão](docs/specs/decisions/ADR-0018-resolution-reliability.md) e [validação/limites](docs/specs/testing/resolution-reliability-results.md). Ainda não implantado por esta entrega.


### MCP: resolver, cancelar e excluir drafts

Implantado pela [PR #182](https://github.com/wscardua/gotrendlabs/pull/182), com [CI/build/deploy aprovados](https://github.com/wscardua/gotrendlabs/actions/runs/41464155882) e [smoke produtivo conferido](docs/specs/testing/mcp-market-lifecycle-production-closeout-20261102.md). Catálogo completo: 21 ferramentas; inclui resolve_market, cancel_market e delete_market_draft, com scopes independentes markets:resolve, markets:cancel e drafts:delete. Recibos, auditoria e efeitos são transacionais; exclusão física só de draft próprio preparation/in_review elegível, sem publicação/previsões/provas. Cancelar não desfaz resolução.

Migration editorial_integrations.0007 e ACL mínima confirmadas. Novos scopes não são concedidos automaticamente: configurar a integração por staff/MFA e obter novo consentimento OAuth/token de serviço. [Operação e habilitação](docs/guides/mcp-market-lifecycle.md), [contrato](docs/specs/contracts/agent-integrations.md), [rollout/recuperação](docs/specs/operations/mcp-market-lifecycle-rollout.md). A recuperação de sessão revogada no consentimento está implantada; homologação humana do cliente externo permanece separada do smoke técnico. Branch local preservada.

### MCP: opção vencedora na consulta do mercado

`get_market` retorna `winning_option_id` obrigatório (`integer | null`), com o ID persistido da vencedora relacionado a `options[].id`, inclusive em resolved/sealed. `status` continua indicando o estado do mercado; sem vencedora registrada, o novo campo retorna `null`. Mesmo scope `catalog:read`, sem migration, novas permissões ou mudança dos snapshots editoriais. Implantado pela [PR #184](https://github.com/wscardua/gotrendlabs/pull/184), com CI/build/deploy e [smoke produtivo aprovados](docs/specs/testing/mcp-winning-option-production-closeout-20261103.md): [contrato](docs/specs/contracts/agent-integrations.md), [evidências](docs/specs/testing/mcp-winning-option-results.md) e [roteiro de implantação](docs/specs/operations/mcp-winning-option-rollout.md).

### Desempenho web

Página autenticada `/desempenho/`, integrada pela [PR #207](https://github.com/wscardua/gotrendlabs/pull/207) e implantada em produção, acessível pelo menu após Perfil e badges: placar atual, impactos recentes, conquistas com imagens e atalhos de perfil/ranking. Reutiliza o contrato existente da FastAPI. [Spec](docs/specs/features/reputation-and-ranking.md#página-web-desempenho-2026-11-07) e [recibo de implantação e limites de validação](docs/specs/testing/web-performance-closeout-20261107.md).
