# Decisões arquiteturais da Horalis

Este índice é a porta de entrada para as decisões que moldaram a Horalis entre 2019 e 2025. As ADRs foram reconstruídas a partir do código, do histórico do git e dos rastros que ficaram: `contexto/`, `docs/ARQUITETURA.md` e `docs/postmortems/`.

Cada ADR segue o MADR e cita os commits, os arquivos e os rastros em que se apoia. Onde as fontes não respondem, a ADR marca **Needs Input**. Onde as fontes discordam sobre o motivo, a ADR registra a divergência e diz qual fonte adotou e por quê.

As ADRs com status **Accepted** descrevem decisões vigentes no HEAD. As **Superseded** ficam como histórico e apontam para a decisão que as substituiu. O rascunho do levantamento, com todos os candidatos avaliados, está em [`_mapeamento.md`](_mapeamento.md).

## Linha do tempo

| # | Título | Status | Data | Link |
|---|--------|--------|------|------|
| 001 | Monólito Laravel com telas Blade renderizadas no servidor | Accepted | 2019-04-02 | [ADR-001-monolito-laravel-com-blade.md](ADR-001-monolito-laravel-com-blade.md) |
| 002 | PostgreSQL como banco de dados | Accepted | 2019-04-02 | [ADR-002-postgresql-como-banco-de-dados.md](ADR-002-postgresql-como-banco-de-dados.md) |
| 003 | Isolamento dos dados por schema por clínica | Superseded | 2019-04-02 | [ADR-003-schema-por-clinica.md](ADR-003-schema-por-clinica.md) |
| 004 | Hospedagem numa VPS única | Superseded | 2019-04-02 | [ADR-004-hospedagem-em-vps-unica.md](ADR-004-hospedagem-em-vps-unica.md) |
| 005 | Lembretes enviados de forma síncrona por um comando agendado | Superseded | 2019-06-03 | [ADR-005-lembretes-sincronos-por-comando-agendado.md](ADR-005-lembretes-sincronos-por-comando-agendado.md) |
| 006 | Fila no Redis com worker dedicado para os lembretes | Accepted | 2020-02-12 | [ADR-006-fila-redis-com-worker-dedicado.md](ADR-006-fila-redis-com-worker-dedicado.md) |
| 007 | Interface CanalLembrete para desacoplar o job do canal de envio | Accepted | 2020-03-10 | [ADR-007-interface-canal-lembrete.md](ADR-007-interface-canal-lembrete.md) |
| 008 | SMS via Twilio como canal dos lembretes | Accepted | 2020-03-10 | [ADR-008-sms-via-twilio.md](ADR-008-sms-via-twilio.md) |
| 009 | API REST versionada na URL (/api/v1), dentro do monólito | Accepted | 2021-02-17 | [ADR-009-api-rest-versionada-na-url.md](ADR-009-api-rest-versionada-na-url.md) |
| 010 | Autenticação da API com Laravel Sanctum, com token opaco por dispositivo | Accepted | 2021-02-17 | [ADR-010-autenticacao-da-api-com-sanctum.md](ADR-010-autenticacao-da-api-com-sanctum.md) |
| 011 | Migração da VPS para a AWS (RDS, ElastiCache e instâncias gerenciadas) | Accepted | 2021-06-07 | [ADR-011-migracao-para-aws.md](ADR-011-migracao-para-aws.md) |
| 012 | Anexos no S3, com download por URL pré-assinada | Accepted | 2021-08-10 | [ADR-012-anexos-no-s3-com-url-pre-assinada.md](ADR-012-anexos-no-s3-com-url-pre-assinada.md) |
| 013 | Criptografia de campo para CPF e notas clínicas, com hash para a busca por CPF | Accepted | 2022-05-04 | [ADR-013-criptografia-de-campos-sensiveis.md](ADR-013-criptografia-de-campos-sensiveis.md) |
| 014 | Schema único com tenant_id e escopo global na aplicação | Accepted | 2022-05-20 | [ADR-014-schema-unico-com-tenant-id.md](ADR-014-schema-unico-com-tenant-id.md) |
| 015 | WhatsApp pela Cloud API da Meta como canal principal, com fallback para SMS | Accepted | 2023-09-12 | [ADR-015-whatsapp-cloud-api-com-fallback-sms.md](ADR-015-whatsapp-cloud-api-com-fallback-sms.md) |

## Grafo de relações

Cada seta corresponde a uma relação declarada nos metadados das ADRs. As ADRs em cinza estão com status Superseded.

```mermaid
flowchart LR
    ADR001["ADR-001<br/>Monólito Laravel + Blade"]
    ADR002["ADR-002<br/>PostgreSQL"]
    ADR003["ADR-003<br/>Schema por clínica"]
    ADR004["ADR-004<br/>VPS única"]
    ADR005["ADR-005<br/>Lembretes síncronos no cron"]
    ADR006["ADR-006<br/>Fila Redis + worker"]
    ADR007["ADR-007<br/>Interface CanalLembrete"]
    ADR008["ADR-008<br/>SMS via Twilio"]
    ADR009["ADR-009<br/>API REST /api/v1"]
    ADR010["ADR-010<br/>Sanctum"]
    ADR011["ADR-011<br/>Migração para AWS"]
    ADR012["ADR-012<br/>Anexos no S3"]
    ADR013["ADR-013<br/>Criptografia de campos"]
    ADR014["ADR-014<br/>Schema único + tenant_id"]
    ADR015["ADR-015<br/>WhatsApp + fallback SMS"]

    ADR003 -->|depends on| ADR002
    ADR014 -->|supersedes| ADR003
    ADR011 -->|supersedes| ADR004
    ADR006 -->|supersedes| ADR005
    ADR006 -.->|relates to| ADR007
    ADR008 -->|depends on| ADR007
    ADR015 -->|amends| ADR008
    ADR015 -->|depends on| ADR007
    ADR009 -.->|relates to| ADR001
    ADR010 -->|depends on| ADR009
    ADR012 -->|depends on| ADR011
    ADR014 -->|depends on| ADR013

    classDef superseded fill:#e0e0e0,stroke:#888,color:#555
    class ADR003,ADR004,ADR005 superseded
```

## Candidatos avaliados que não viraram ADR

O critério é a regra dos 3 Es. Uma decisão só vira ADR se for:

- **estrutural:** muda como o sistema é construído ou integrado;
- **evidente:** quem chega precisa entender o porquê;
- **estável:** dura meses ou anos, não semanas.

Também ficam de fora os casos que o curso aponta como não sendo matéria de ADR: detalhe de configuração, implementação trivial, processo de time, modelagem de negócio, experimento descartado e manutenção de versão.

| Candidato | Evidência | Por que não vira ADR |
|-----------|-----------|----------------------|
| Busca de pacientes com Laravel Scout + Meilisearch | `a08461f`, `0494bd3`, `8629f57` e os reverts `a9de541`, `307e564`, `c99efbb`; `contexto/slack/geral.md` (2023-05-09 a 2023-06-07) | Falha em **estável**. Foi uma prova de conceito com prazo de duas semanas ("ok, mas é teste"), revertida por inteiro em 2023-06-06. Experimento descartado não é decisão arquitetural, nem como Rejected |
| Troca do php-cs-fixer pelo Pint | `d179407`, `97ab0bf`; `contexto/slack/geral.md` (2023-01-10) | Falha em **estrutural**. É ferramenta de formatação de código e não muda como o sistema é construído nem integrado |
| Sessão no Redis | `4e96d46`; `contexto/slack/arquitetura.md` (2021-08-10: "sessão é só SESSION_DRIVER=redis") | Falha em **estrutural**. É detalhe de configuração que reaproveita o Redis da [ADR-006](ADR-006-fila-redis-com-worker-dedicado.md) e aparece como parte do movimento da [ADR-012](ADR-012-anexos-no-s3-com-url-pre-assinada.md) |
| Timeout, tentativas e backoff do job de lembrete | `83763e2`; `contexto/slack/arquitetura.md` (2024-03-12) | Falha em **estrutural**. São valores de configuração dentro da decisão de fila ([ADR-006](ADR-006-fila-redis-com-worker-dedicado.md)), granulares demais para uma ADR própria |
| Upgrades do Laravel (6, 8, 9, 10) e do PHP | `5f57d55`, `2069974`, `9cae2ef`, `40d1dc9`; `contexto/slack/arquitetura.md` (2023-07-05) | Falha em **estável**. É manutenção de versão: a escolha estrutural do framework está na [ADR-001](ADR-001-monolito-laravel-com-blade.md), e a versão muda a cada ciclo |
| Versões de Postgres e Redis no compose | `ea99585`, `3962b4f`, `c83bd4a` | Falha em **estrutural** e **estável**. Atualização de versão não muda a arquitetura |
| Microsserviço de agenda e app consumindo GraphQL | `fd9a487`, `dd800dc`; `docs/ARQUITETURA.md` ("Próximos passos") | Falha em **evidente**. Era plano, nunca implementado: não há commit que o execute. A API real é REST ([ADR-009](ADR-009-api-rest-versionada-na-url.md)) |
| Sentry para rastreamento de erros | `2bc64ae`, `4e03756` | Falha em **estrutural**. É implementação trivial (um pacote, `config/sentry.php` e 4 linhas no `Handler`), sem rastro de escolha entre alternativas. Está no HLD como componente atual |
| Scheduler em contêiner próprio | `d93c79b` | Falha em **evidente**. É topologia de execução que decorre da migração para a AWS ([ADR-011](ADR-011-migracao-para-aws.md)), sem decisão própria registrada nas fontes |
| Remoção do canal de e-mail dos lembretes | `5b4aca3`, `ecca671` | Falha em **estrutural**. Remove código morto: desde a [ADR-008](ADR-008-sms-via-twilio.md), o canal configurado deixou de ser o e-mail |
| Eventos e listeners de mudança de status do agendamento | `8aad4ed`, `9c5c3ab` | Falha em **estrutural**. É implementação localizada (um evento e dois listeners), sem impacto entre módulos nem em contratos externos |
| Padrão de nome de branch e congelamento de deploy | `contexto/slack/arquitetura.md` (2021-07-14, 2022-12-15); `contexto/slack/geral.md` (2024-12-13) | Falha em **estrutural**. É processo de time, não arquitetura |
| Campos e status de domínio (convênio, faltou e realizado, lista de espera) | `bc6e413`, `fc66a73`, `7af58ab` | Falha em **estrutural**. É modelagem de negócio, que o curso aponta como não sendo matéria de ADR |
| Correção do fuso horário nos lembretes | `81c9949`; `contexto/slack/geral.md` (2022-11-08) | Falha em **estável** como decisão. É correção de bug. O efeito colateral do `now()` em UTC está nas consequências da [ADR-002](ADR-002-postgresql-como-banco-de-dados.md) |
