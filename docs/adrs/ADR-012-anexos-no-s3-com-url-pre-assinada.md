# ADR-012: Anexos no S3, com download por URL pré-assinada

- Status: Accepted
- Data: 2021-08-10
- Relações: depends on [ADR-011](ADR-011-migracao-para-aws.md)
- Evidências:
  - Commits: `72295a3` (disco S3 e serviço S3 local no compose), `1eec607` (anexos no S3 com URL temporária), `220dd2e` (comando para migrar anexos locais), `4e96d46` (sessões no Redis), `23ac85a` (bucket criado na subida do S3 local)
  - Arquivos: `app/Anexos/ArmazenamentoAnexos.php`, `config/filesystems.php`, `app/Console/Commands/MigrarAnexosParaS3.php`, `docker-compose.yml`
  - Rastros: `contexto/slack/arquitetura.md` (2021-08-10 a 2021-08-19), `docs/ARQUITETURA.md` (Anexos)

## Contexto

Até 2021, os exames e documentos anexados aos agendamentos ficavam no disco local do servidor, no diretório de anexos do storage (`docs/ARQUITETURA.md`, Anexos). Em 2021-08-09, uma segunda instância da aplicação entrou atrás do balanceador (ADR-011). No dia seguinte, a Clínica Movimento relatou que "o anexo sumiu": o upload caía numa instância e o download, na outra. Usuários também eram deslogados porque a sessão ficava em arquivo (Slack #arquitetura, 2021-08-10). A segunda instância foi retirada até a correção.

## Opções consideradas

1. Guardar os anexos no S3, com download por URL pré-assinada e temporária.
2. **Needs Input:** as fontes não registram outras alternativas discutidas, como sessão fixa no balanceador ou disco compartilhado entre as instâncias. A decisão aparece direto, sem comparação.

## Decisão

Anexos no S3, com download por URL pré-assinada (`temporaryUrl`) "expirando em poucos minutos. o arquivo nunca fica público" (Rafael, Slack #arquitetura, 2021-08-10). Thiago criou o bucket com bloqueio de acesso público e criptografia, e uma role da aplicação só com put e get nele. No mesmo movimento, a sessão foi para o Redis que já existia no ElastiCache (`SESSION_DRIVER=redis`, `4e96d46`). Essa parte é um detalhe de configuração e não tem ADR própria (ver o índice).

No HEAD, `ArmazenamentoAnexos` grava no disco `s3` e gera URLs com validade de 10 minutos (`VALIDADE_MINUTOS = 10`). Os cerca de 41 mil arquivos existentes foram copiados com `anexos:migrar-para-s3` e apagados do disco local em 2021-08-19.

## Divergência entre fontes

O Slack de 2021-08-10 diz que o S3 local de desenvolvimento seria "minio no compose", e o `72295a3` de fato subiu minio/minio. No HEAD, o `docker-compose.yml` usa adobe/s3mock:4.7.0. A troca aconteceu em `23ac85a` (2025-07-08, "bucket criado na subida do s3 local"), que remove as imagens minio/minio e minio/mc. **Needs Input:** as fontes não registram por que o MinIO foi trocado. Isso não muda a decisão, que é o S3 em produção. O retrato atual segue o `docker-compose.yml` do HEAD.

## Consequências

### Positivas

- A aplicação deixou de guardar anexos em disco local e voltou a rodar em duas instâncias. Upload e download alternando instância foram testados (Slack #arquitetura, 2021-08-18).
- O arquivo nunca fica público: o acesso é por URL assinada e de curta duração, e a role só tem put e get no bucket.

### Negativas

- Mais uma dependência externa, o S3, e mais um serviço no ambiente de desenvolvimento (`docker-compose.yml`). Esta consequência e a próxima vêm da leitura do código; as fontes não as discutem.
- Uma URL pré-assinada vazada dá acesso ao arquivo enquanto não expira (10 minutos no HEAD).
- Exigiu uma migração única de cerca de 41 mil arquivos, com conferência de contagem (Slack #arquitetura, 2021-08-18 e 2021-08-19).
