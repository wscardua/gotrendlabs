# Hibernação e retomada do GoTrendLabs

## Referências do encerramento

- Código implantado no host antes do encerramento: `ec91cac25917ecfced9eb520dd49ccd1feac9774`.
- Ponta da `main` antes do encerramento: `fe481f0f7cde222d1c71a1d62ffea354192ce180`.
- Use a revisão implantada como ponto de partida da restauração. Compare migrations, dependências, OpenAPI e apps antes de promover a ponta seguinte da `main`.
- Work in progress, worktrees e stashes ficam no arquivo privado de código. Compare patches com a `main` antes de retomar. A tag da versão implantada identifica o ponto de recuperação e não representa o trabalho local.
- O recibo de encerramento registra verificações, recursos removidos e dependências ainda mantidas.

## Evidência de recuperação de 26/12/2026

- A tag `archive/production-2026-12-26` aponta para a revisão congelada às 10h44 em Brasília. O deploy automático foi desativado antes do congelamento.
- O CMS de produção contém 660.018.578 bytes. SHA-256 `d45143aab2dfe7485f5f00c5c1cf51283f0fe3fccf8651ef38dc4ddda7f07829`.
- O PostgreSQL 16 isolado restaurou objetos, dados, proprietários e ACLs. As 91 contagens por tabela coincidiram e a permissão de atualizar `gotrendlabs_users.password` foi confirmada para FastAPI e negada para Django. No PostgreSQL genérico, a referência de grantor a `rdsadmin` foi traduzida para o administrador local durante a importação das roles; o dump original foi preservado.
- A revisão implantada, executada com Python 3.12, respondeu 200 em health, feed, detalhe de mercado e status de integridade. O verificador do aplicativo aceitou os 107 eventos do ledger usando as chaves públicas restauradas. A chave TOTP abriu um fator histórico ativo. O login com MFA e o acesso autenticado à carteira passaram em uma cópia descartável. Os seis testes do adaptador MCP passaram, incluindo descoberta OAuth, autenticação, erros de capacidade e reenvio do spool.
- O arquivo do Git inclui histórico, 2 stashes, 10 worktrees com mudanças e 414 arquivos não rastreados. Duas worktrees temporárias já estavam ausentes no inventário; as refs disponíveis constam do bundle. As 57 entradas do checkout original foram preservadas sem integrar alterações pendentes à `main`.
- O pacote inclui configuração e chave de upload Android, artefatos de release locais, banco local do desenvolvedor em PGDATA após desligamento limpo do PostgreSQL 16 e inventário da infraestrutura AWS em 17 regiões. Valide o banco local físico com a mesma versão major e arquitetura, em cópia descartável.
- A release privada `backup-2026-12-26` guarda os 10 arquivos criptografados, o manifesto SHA-256 e o certificado público. Os tamanhos e hashes retornados pelo GitHub coincidiram com as cópias locais. A chave criptografada e o arquivo com o código de recuperação foram versionados em repositórios privados separados. Um arquivo CMS foi aberto usando apenas materiais baixados do GitHub, sem os arquivos locais da chave.
- Os registros de distribuição das lojas, os domínios e as contas externas podem ser reaproveitados. Revise as credenciais com os provedores antes de voltar a publicar.

A chave pública histórica de verificação está no próprio dump em `integrity_signing_keys` e segue abaixo. Seu fingerprint SHA-256 do DER é `b971f3baf64555002c200d2d34098aa0566da9a796feffae45e4b6145af5124a`.

```text
-----BEGIN PUBLIC KEY-----
MCowBQYDK2VwAyEADXQrT0VTqEB2oVnq0GpUzh4inTuUOugTRBuW6ffhsaw=
-----END PUBLIC KEY-----
```

## Retirada AWS em 26/12/2026

- Confirmados como removidos a EC2, seu volume EBS, o snapshot EBS do projeto, o RDS, seus 10 snapshots manuais e os backups automáticos associados. A VPC dedicada e os grupos de subnet e parâmetros do RDS também foram eliminados.
- Foram removidos os seis parâmetros SSM, as duas roles de serviço, o usuário SMTP, as identidades SES do projeto e os alarmes. Os logs CloudWatch syslog e auth foram exportados, autenticados nas duas cópias locais e depois removidos. O bucket temporário para transferência foi excluído.
- A chave KMS de assinatura está em `PendingDeletion`; a AWS prevê remoção em 02/01/2027. O segredo de produção também foi programado para exclusão com janela de recuperação de sete dias. A verificação de assinaturas históricas usa a chave pública arquivada.
- Por autorização expressa do titular, o Elastic IP `32.199.120.235` foi liberado em 26/12/2026. A consulta após a liberação confirmou que a alocação saiu da conta. Retire qualquer registro DNS ainda associado ao endereço antigo, que pode ser atribuído a terceiros.
- A consulta nas 17 regiões habilitadas não encontrou reservas EC2 ou RDS ativas ou pendentes. A conta não apresentou Savings Plans ativos ou pendentes. O bucket S3 preexistente armazena backups de outro uso da conta. O provedor OIDC global etiquetado para outro projeto também foi preservado.
- Conferir a atualização do Cost Explorer e a fatura subsequente. A conta AWS contém recursos de outros projetos e pode continuar recebendo cobranças próprias desses usos.

## Pacote privado de recuperação

- `source-worktrees.tar.cms` contém o bundle Git, inventário de refs e worktrees, patches e arquivos locais não ignorados. Verifique o checksum e execute `git bundle verify` antes de recuperar uma branch. Use o `head` registrado em cada pasta de worktree ao aplicar seus patches.
- `production.tar.cms` contém o dump PostgreSQL em formato custom, roles sem senhas, inventário do dump, contagens por tabela, ambientes privados, export do Secrets Manager/Parameter Store, estado do host e volumes Docker. Restrinja o acesso a operadores autorizados. O arquivo contém dados pessoais e credenciais históricas.
- A chave privada criptografada `archive-private.encrypted.pem` fica no repositório privado de backup. O arquivo `recovery-passphrase.txt` fica no repositório privado de recuperação. O índice privado do backup identifica os dois repositórios. A conta GitHub autorizada precisa manter acesso a ambos.
- As cópias locais no Mac e na pasta ignorada do checkout são cópias adicionais. A release privada e os arquivos de recuperação no GitHub permitem recuperar o projeto após a perda ou formatação do Mac.

## Rotina de backup e publicação

1. Identifique o corte com data, SHA implantado, SHA da `main` e refs relevantes. Preserve código e trabalho local pendente, banco, mídias, logs necessários, inventário de infraestrutura, dependências e materiais de assinatura na medida em que se apliquem à recuperação.
2. Gere a cópia criptografada e um manifesto SHA-256. Registre a versão do plano, as instruções de retorno, o que mudou e o resultado da restauração de teste.
3. Em cada execução, publique uma cópia dos artefatos novos ou alterados em uma release identificável do repositório **privado** de backup no GitHub. Versione no Git o manifesto, o inventário e a cópia atualizada destes procedimentos. Preserve os pontos de recuperação já publicados, com suas tags e checksums.
4. Mantenha a chave criptografada no Git do repositório privado de backup e o arquivo com o código no Git de um repositório privado separado. Confira que ambos permanecem privados e com acesso restrito ao titular e aos operadores autorizados. O repositório público recebe o plano e evidências adequadas para publicação.
5. Confira nome, tamanho e SHA-256 dos anexos publicados. Faça um download autenticado e abra ao menos um arquivo criptografado usando a chave e o código recuperados do GitHub. Antes de desligar produção, restaure também o banco, compare as contagens e rode o smoke da aplicação conforme a seção seguinte. Anote a release, o SHA de origem, os resultados e qualquer verificação pendente.

## Recuperação após formatar ou perder o Mac

Em outro computador, acesse o GitHub com a conta autorizada e baixe o pacote, o certificado público e o manifesto da release privada. Recupere a chave criptografada do repositório de backup e o arquivo com o código do repositório de recuperação. Use um diretório privado e uma versão do OpenSSL com suporte a CMS AES-256-GCM.

```sh
umask 077
shasum -a 256 -c SHA256SUMS
openssl cms -decrypt -binary -inform DER \
  -in production.tar.cms \
  -recip archive-cert.pem -inkey archive-private.encrypted.pem \
  -passin file:recovery-passphrase.txt -out production.tar
tar -tf production.tar
```

Confira o resultado do OpenSSL antes de extrair. Repita a abertura para os arquivos necessários, use um ambiente isolado e remova as cópias temporárias dos dados abertos quando terminar.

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

1. Bloqueie deploys e escritas, identifique o SHA implantado, produza o arquivo final, publique a cópia privada no GitHub e confira o teste de restauração com o material baixado.
2. Retire os DNS públicos do IP da EC2 antes de liberá-lo. Preserve domínios e DNS independentes da AWS conforme a decisão de renovação. Revise canais de distribuição, automações, webhooks e credenciais de conectores de terceiros.
3. Exclua a instância, EBS/AMIs exclusivos, Elastic IP, RDS e backups/snapshots exclusivos, infraestrutura de rede, logs/monitoramento, IAM, Secrets Manager e parâmetros depois da restauração. Trate a chave KMS depois do teste de verificação histórica e da análise de dependências de criptografia. Revise recursos globais e outras regiões e deixe os recursos compartilhados identificados.
4. Confira no Cost Explorer a cobrança diária por serviço, região e tipo de uso e reconcilie a fatura posterior. Recursos de outras aplicações, despesas anteriores e eventuais compromissos da conta devem ser identificados separadamente.
