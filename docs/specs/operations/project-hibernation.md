# Hibernação e retomada do GoTrendLabs

## Referências do encerramento

- Código implantado no host antes do encerramento: `ec91cac25917ecfced9eb520dd49ccd1feac9774`.
- Ponta da `main` antes do encerramento: `fe481f0f7cde222d1c71a1d62ffea354192ce180`.
- Use a revisão implantada como ponto de partida da restauração. Compare migrations, dependências, OpenAPI e apps antes de promover a ponta seguinte da `main`.
- Work in progress, worktrees e stashes ficam no arquivo privado de código. Compare patches com a `main` antes de retomar. A tag da versão implantada identifica o ponto de recuperação e não representa o trabalho local.
- O recibo de encerramento registra verificações, recursos removidos e dependências ainda mantidas.

## Pacote privado de recuperação

- `source-worktrees.tar.cms` contém o bundle Git, inventário de refs e worktrees, patches e arquivos locais não ignorados. Verifique o checksum e execute `git bundle verify` antes de recuperar uma branch. Use o `head` registrado em cada pasta de worktree ao aplicar seus patches.
- `production.tar.cms` contém o dump PostgreSQL em formato custom, roles sem senhas, inventário do dump, contagens por tabela, ambientes privados, export do Secrets Manager/Parameter Store, estado do host e volumes Docker. Restrinja o acesso a operadores autorizados. O arquivo contém dados pessoais e credenciais históricas.
- O certificado de arquivo e a chave privada correspondente são necessários para abrir o CMS. Guarde a chave e uma forma de recuperar seu acesso em local separado. O GitHub público guarda referências, procedimentos e somente material próprio para publicação.
- As cópias locais autorizadas ficam no Mac do operador e na pasta ignorada do checkout. São duas cópias locais. Uma perda do dispositivo pode atingir ambas. Use SHA-256 do recibo para conferir qualquer cópia antes de abrir. Se transferir ou extrair, use armazenamento criptografado com permissão restrita e elimine o material temporário ao terminar.

Valide a integridade e abra o arquivo usando OpenSSL compatível com CMS AES-256-GCM:

```sh
shasum -a 256 /caminho/production.tar.cms
umask 077
openssl cms -decrypt -binary -inform DER \
  -in /caminho/production.tar.cms \
  -recip /cofre/archive-cert.pem -inkey /cofre/archive-private.pem \
  -out /diretorio-protegido/production.tar
tar -tf /diretorio-protegido/production.tar
```

Confira a saída bem-sucedida do OpenSSL antes de extrair. Abra somente em ambiente autorizado e isolado.

## Restauração e teste

1. Crie uma cópia da revisão implantada e um PostgreSQL isolado da série 16. Confira UTF-8, extensões, timezone, schema e roles no inventário do dump. As roles gerenciadas do RDS serão criadas pelo serviço em um RDS novo. Para ensaio em PostgreSQL genérico, recrie apenas as roles específicas necessárias e mapeie as roles administradas pela plataforma. Revise memberships e ownership antes de aplicar as ACLs.
2. Verifique `pg_restore --list database.dump`. Restaure em um banco vazio com `pg_restore --exit-on-error`. Compare a contagem de cada tabela com `table-counts.tsv`, confira o conjunto de migrations, extensões e as fronteiras de escrita de senha com `ops.scripts.auth_db_boundary`. Valide o ledger e os recibos históricos por chave pública. Se o ensaio usar `--no-owner --no-privileges`, isso valida a cópia dos objetos e dos dados. O ensaio de deploy ainda deve aplicar e testar os owners e grants de produção.
3. Restaure as mídias, runtime, spool MCP e arquivos privados do worker de miniaturas em volumes do Compose com ownership e modos compatíveis. Confira os arquivos de mídia e de configuração referenciados no banco. Os estáticos podem ser regenerados. Em produção, gere certificados novos para os domínios.
4. Recupere o pepper, a chave TOTP e os segredos de compromisso do ledger e de pseudonimização de analytics. Preserve seus valores quando forem dependências de dados históricos. Emita novas credenciais de fornecedores, acesso a banco e tokens de serviço onde a rotação for compatível. Restrinja os arquivos de ambiente aos workloads descritos no [runbook do deploy](../../../ops/deploy/production/README.md).
5. Com e-mail, push, agentes externos, scheduler e integrações MCP mutáveis pausados, valide health, home, feed, detalhe, login de teste com MFA, carteira, consistência do ledger, catálogos MCP, grants, OAuth e idempotência dos replays. Use staging e credenciais de teste. Nenhum grant MCP decorre do acesso humano ao Admin Ops.
6. Registre os resultados antes de abrir o tráfego. Reative jobs e webhooks um por vez e revise as filas antigas para evitar reenvio de mensagens, repetição de operações ou execução de prazos históricos.

## Reprovisionamento

1. Use uma conta AWS autorizada e uma VPC dedicada. Recrie as sub-redes, rotas e security groups do [deploy de produção](../../../ops/deploy/production/README.md). Mantenha PostgreSQL privado e `5432` acessível somente pelo workload autorizado. Use SSM para operação da EC2 ARM64, com entrada pública restrita ao proxy HTTP/HTTPS e sem porta SSH pública. Recrie o fluxo de acesso aos segredos e parâmetros pelo menor privilégio e separe a role OIDC do GitHub da role da EC2.
2. Crie um RDS PostgreSQL 16 com proteção contra exclusão, backups e logs adequados à operação. Restaure os dados e as roles de migração, Django e FastAPI. Aplique a fronteira de autenticação antes de disponibilizar escrita. Os IDs de instância, IPs, endpoints e ARNs do deploy anterior são históricos.
3. Crie uma nova chave regional de assinatura quando a chave anterior tiver sido retirada. Preserve a identidade e a chave pública históricas. A chave privada KMS antiga não pode ser recuperada do CMS. Valide a nova identidade de assinatura em staging e siga o [roteiro de integridade](market-integrity-deploy.md) para ativá-la.
4. Prepare o host, volumes, ambientes e Compose principal mais override MCP. Use a configuração e o `deploy.sh` da revisão restaurada. Confira migrações, secrets de workloads, preflight, proxy e health. Restaure os registros DNS e valide HTTPS após o ensaio. Reconfigure Cloudflare, e-mail, Firebase, OAuth, provedores de IA e credenciais de lojas conforme o uso.
5. Configure novamente os parâmetros do workflow GitHub e habilite `ENABLE_PROD_DEPLOY=1` apenas depois de o novo deploy manual e o smoke passarem. Atualize a documentação com os recursos efetivos e registre o SHA implantado.

## Ordem de desligamento

1. Bloqueie deploys e escritas, identifique o SHA implantado, produza o arquivo final e confira o teste de restauração.
2. Retire os DNS públicos do IP da EC2 antes de liberá-lo. Preserve domínios e DNS independentes da AWS conforme a decisão de renovação. Revise canais de distribuição, automações, webhooks e credenciais de conectores de terceiros.
3. Exclua a instância, EBS/AMIs exclusivos, Elastic IP, RDS e backups/snapshots exclusivos, infraestrutura de rede, logs/monitoramento, IAM, Secrets Manager e parâmetros depois da restauração. Trate a chave KMS depois do teste de verificação histórica e da análise de dependências de criptografia. Revise recursos globais e outras regiões e deixe os recursos compartilhados identificados.
4. Confira no Cost Explorer a cobrança diária por serviço, região e tipo de uso e reconcilie a fatura posterior. Recursos de outras aplicações, despesas anteriores e eventuais compromissos da conta devem ser identificados separadamente.
