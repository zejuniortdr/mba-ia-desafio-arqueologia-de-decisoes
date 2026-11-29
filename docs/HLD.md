# HLD: Horalis no estado atual

Este documento retrata a Horalis como ela está no HEAD do repositório. Tudo foi conferido no código, na configuração e no `docker-compose.yml`, e o ambiente de desenvolvimento foi subido para confirmar o que o código diz.

O código não descreve a produção. O que este documento diz sobre ela vem dos rastros (`contexto/`, `docs/postmortems/`) e está sinalizado no texto. As escolhas que têm ADR vigente linkam essa ADR, e o índice completo das decisões está em [docs/adrs/README.md](adrs/README.md).

## 1. Objetivo técnico

A Horalis é um SaaS de agendamento para clínicas. O sistema precisa:

- dar à recepção de cada clínica um painel web para a agenda dos profissionais, o cadastro de pacientes, a marcação e o status dos atendimentos, os anexos e a lista de espera;
- expor uma API para o app do paciente ver horários livres, marcar, reagendar, listar e cancelar os próprios agendamentos;
- enviar lembretes automáticos de consulta, por WhatsApp com fallback para SMS, para reduzir faltas;
- manter os dados de cada clínica isolados das outras e proteger os dados sensíveis de saúde (LGPD), num banco compartilhado por centenas de clínicas.

## 2. Arquitetura geral

A Horalis é um **monólito Laravel 10 em PHP 8.2** ([ADR-001](adrs/ADR-001-monolito-laravel-com-blade.md)). A mesma base de código serve o painel em Blade, renderizado no servidor, e a API REST `/api/v1` do app ([ADR-009](adrs/ADR-009-api-rest-versionada-na-url.md)). A mesma imagem roda em três papéis:

- **web:** PHP-FPM atrás do nginx;
- **worker:** consumidor da fila no Redis ([ADR-006](adrs/ADR-006-fila-redis-com-worker-dedicado.md));
- **scheduler:** `schedule:work`, que dispara o `lembretes:enfileirar` a cada 10 minutos.

Os dados ficam num único PostgreSQL, num schema único com `tenant_id` ([ADR-002](adrs/ADR-002-postgresql-como-banco-de-dados.md), [ADR-014](adrs/ADR-014-schema-unico-com-tenant-id.md)). O Redis atende fila, cache e sessão, e os anexos ficam num bucket S3 ([ADR-012](adrs/ADR-012-anexos-no-s3-com-url-pre-assinada.md)).

```mermaid
flowchart LR
    rec[Recepção / profissionais<br/>navegador] -->|HTTPS| nginx
    app_pac[App do paciente] -->|HTTPS JSON /api/v1| nginx
    nginx -->|FastCGI :9000| app[app<br/>Laravel 10 / PHP-FPM]
    scheduler[scheduler<br/>schedule:work] -->|lembretes:enfileirar| redis
    app -->|SQL| pg[(PostgreSQL)]
    app -->|sessão, cache, fila| redis[(Redis)]
    app -->|PUT/GET, URL pré-assinada| s3[(S3)]
    rec -->|GET pela URL pré-assinada| s3
    scheduler -->|SQL| pg
    worker[worker<br/>queue:work redis] -->|consome notificacoes| redis
    worker -->|SQL| pg
    worker -->|HTTPS Graph API| meta[WhatsApp Cloud API]
    worker -->|HTTPS REST| twilio[Twilio SMS]
    app -->|HTTPS| sentry[Sentry]
    worker -->|HTTPS| sentry
```

**Ambientes.**

- **Desenvolvimento**, segundo o `docker-compose.yml` do HEAD: `nginx` (1.27.5, porta 8080), `app`, `worker` e `scheduler` (a mesma imagem `horalis-app:dev`, de `docker/Dockerfile` sobre `php:8.2.34-fpm-bookworm`), `postgres` (16.15), `redis` (7.2.16) e `s3` (`adobe/s3mock` 4.7.0, porta 9090). Na primeira subida, o entrypoint espera o Postgres e roda migrations e seed (`eff7ee9`).
- **Produção** na AWS ([ADR-011](adrs/ADR-011-migracao-para-aws.md)), segundo os rastros: RDS para o PostgreSQL, ElastiCache para o Redis, bucket S3 com bloqueio de acesso público e duas instâncias da aplicação atrás de um balanceador, mais um contêiner de worker (`docs/postmortems/2022-04-12-deploy-travado.md`; `contexto/slack/arquitetura.md`, 2021-08-18). O repositório não tem a definição da infraestrutura de produção nem da pipeline de deploy.

## 3. Componentes

| Componente | Onde está | Responsabilidade |
|------------|-----------|------------------|
| Painel (Blade) | `app/Http/Controllers/*Controller.php`, `resources/views/`, `routes/web.php` | Login da equipe, agenda do dia, agendamentos e status, pacientes (com busca por nome e por CPF), profissionais, anexos e lista de espera |
| API v1 | `app/Http/Controllers/Api/V1/`, `app/Http/Resources/AgendamentoResource.php`, `routes/api.php` | Token do paciente, horários livres, listar, criar ou reagendar (`reagendar_de`) e cancelar agendamentos |
| Autenticação | `app/Http/Controllers/Auth/LoginController.php`, `config/auth.php`, `config/sanctum.php` | Sessão para a equipe; token Sanctum para o paciente ([ADR-010](adrs/ADR-010-autenticacao-da-api-com-sanctum.md)) |
| Tenancy | `app/Tenancy/` (`BelongsToTenant`, `TenantScope`, `TenantContext`), `app/Http/Middleware/IdentificarTenant.php` | Escopo global por `tenant_id`, preenchimento na criação, tenant da requisição a partir do usuário ou do dono do token ([ADR-014](adrs/ADR-014-schema-unico-com-tenant-id.md)) |
| Agenda | `app/Agenda/Disponibilidade.php`, `config/feriados.php` | Horários livres, conflito entre agendamentos, bloqueios e feriados; compartilhado entre painel e API (`e3b2252`, `8cd4f7d`) |
| Lembretes | `app/Console/Commands/EnfileirarLembretes.php`, `app/Jobs/EnviarLembreteAgendamento.php`, `app/Lembretes/` | Seleciona os agendamentos das próximas 24h no fuso de cada clínica e enfileira um job por lembrete na fila `notificacoes`, com trava no cache. O job envia pela cadeia de canais ([ADR-006](adrs/ADR-006-fila-redis-com-worker-dedicado.md), [ADR-007](adrs/ADR-007-interface-canal-lembrete.md)) |
| Canais de lembrete | `app/Lembretes/Canais/` (`WhatsAppCloud`, `SmsTwilio`, `LogCanal`), `CanalComFallback`, `FabricaDeCanais`, `config/lembretes.php` | WhatsApp para quem tem `aceita_whatsapp`, senão SMS; driver `log` em desenvolvimento ([ADR-008](adrs/ADR-008-sms-via-twilio.md), [ADR-015](adrs/ADR-015-whatsapp-cloud-api-com-fallback-sms.md)) |
| Anexos | `app/Anexos/ArmazenamentoAnexos.php`, `app/Http/Controllers/AnexoController.php` | Upload para o disco `s3` e download por URL pré-assinada com validade de 10 minutos ([ADR-012](adrs/ADR-012-anexos-no-s3-com-url-pre-assinada.md)) |
| Criptografia | `app/Criptografia/HashCpf.php`, casts `encrypted` em `Paciente` e `Agendamento`, `app/Console/Commands/CriptografarDadosPacientes.php` | CPF e notas clínicas cifrados; `cpf_hash` (HMAC-SHA256 com `CPF_HASH_KEY`) para busca ([ADR-013](adrs/ADR-013-criptografia-de-campos-sensiveis.md)) |
| Eventos de status | `app/Events/AgendamentoStatusAlterado.php`, `app/Listeners/` | Registra a mudança de status no log e, no cancelamento, marca como avisadas as entradas da lista de espera daquele dia |
| Relatórios | `app/Console/Commands/RelatorioFaltas.php` | `relatorios:faltas {clinica} --mes=AAAA-MM`: faltas por profissional, via linha de comando |
| Health check | `routes/web.php` (`/health`) | Responde `{"status":"ok"}` sem tocar no banco |

## 4. Fluxo de requisição

**Painel: criar um agendamento.**

1. O navegador envia `POST /agendamentos`. O nginx repassa por FastCGI ao PHP-FPM.
2. O grupo `web` carrega a sessão do Redis e valida o CSRF. O `auth` exige um usuário logado.
3. O middleware `tenant` (`IdentificarTenant`) carrega o `Tenant` do usuário e o grava no `TenantContext`. A partir daí, toda consulta de model com `BelongsToTenant` filtra por `tenant_id`, e toda criação recebe o `tenant_id`.
4. O `AgendamentoController` valida os dados e usa `Disponibilidade` para checar conflito e bloqueio. Depois grava o agendamento: `notas_clinicas` vai cifrada pelo cast `encrypted`.
5. A resposta é uma view Blade renderizada no servidor.

**API: marcar pelo app.**

1. `POST /api/v1/auth/token` com e-mail, senha, slug da clínica e dispositivo. O `AuthController` define o tenant pelo slug, confere a senha do paciente e devolve um token Sanctum.
2. Nas chamadas seguintes, o `auth:sanctum` resolve o paciente pelo token. O `tenant` define o tenant pelo dono do token, e o limite `throttle:api` é de 60 por minuto por usuário ou IP.
3. `POST /api/v1/agendamentos` valida o horário com `Disponibilidade` e devolve 409 se o horário já foi ocupado (`7be0a67`). Com `reagendar_de`, o controller substitui um agendamento ativo do próprio paciente.

**Lembrete.**

1. O `scheduler` roda `lembretes:enfileirar` a cada 10 minutos, com `withoutOverlapping`. Para cada clínica, ele calcula o "agora" no fuso dela (`Tenant::agora()`, depois de `81c9949`).
2. O comando seleciona os agendamentos com status agendado ou confirmado, sem `lembrete_enviado_em` e nas próximas 24h. Para cada um que ainda não tem a trava no cache (`Cache::add`, 1 hora), despacha `EnviarLembreteAgendamento` na fila `notificacoes`.
3. O `worker` (`queue:work redis --queue=notificacoes,default --tries=3 --timeout=60`) executa o job, com `$timeout` 30, `$tries` 3 e `$backoff` de 30, 120 e 300 segundos. O job recarrega o agendamento e envia pela `CanalComFallback`: WhatsApp se o paciente aceitou e o envio funcionou, senão SMS. Por fim, grava `lembrete_enviado_em`.

## 5. Modelo de dados

Um único banco PostgreSQL, com todas as tabelas no schema `public` ([ADR-014](adrs/ADR-014-schema-unico-com-tenant-id.md)). As migrations estão em `database/migrations/`.

| Tabela | Conteúdo | Observações |
|--------|----------|-------------|
| `tenants` | Clínicas: nome, slug, fuso (`timezone`) | Raiz do isolamento |
| `users` | Equipe da clínica (papéis admin, recepção e profissional) | Tem `tenant_id` |
| `profissionais`, `servicos` | Quem atende e o quê (com duração) | Têm `tenant_id` |
| `disponibilidades`, `bloqueios` | Faixas de atendimento por dia da semana; folgas e férias (`data_fim` para vários dias) | Têm `tenant_id` |
| `pacientes` | Cadastro, `cpf` cifrado, `cpf_hash`, `senha` do app, `aceita_whatsapp` | Têm `tenant_id` |
| `agendamentos` | Paciente, profissional, serviço, início, fim e status (agendado, confirmado, cancelado, faltou, realizado); `notas_clinicas` cifradas, `convenio`, `link_teleconsulta`, `lembrete_enviado_em` | Têm `tenant_id` |
| `anexos` | Metadados do arquivo e caminho no S3 | Têm `tenant_id` |
| `lista_espera` | Pacientes à espera de vaga numa data, com profissional opcional, e `avisado_em` | Têm `tenant_id` |
| `personal_access_tokens` | Tokens Sanctum dos pacientes (com `expires_at`) | Revogar é apagar a linha |
| `failed_jobs`, `password_resets` | Padrão do Laravel | — |

A fila, o cache e a sessão não usam tabelas: ficam no Redis.

## 6. Interfaces públicas

**API REST v1** (`routes/api.php`; JSON; prefixo `/api/v1`; [ADR-009](adrs/ADR-009-api-rest-versionada-na-url.md)):

| Método e rota | Autenticação | Uso |
|---------------|--------------|-----|
| `POST /api/v1/auth/token` | — | Login do paciente (`email`, `senha`, `clinica`, `dispositivo`) e emissão do token Bearer |
| `GET /api/v1/horarios` | Sanctum | Horários livres de um profissional e serviço numa data, sem aceitar data no passado (`9b91cf8`) |
| `GET /api/v1/agendamentos` | Sanctum | Agendamentos do paciente, paginados |
| `POST /api/v1/agendamentos` | Sanctum | Marcar; com `reagendar_de`, reagendar. Devolve 409 se o horário foi ocupado |
| `DELETE /api/v1/agendamentos/{id}` | Sanctum | Cancelar; devolve 404 para agendamento de outro paciente (`c982411`) |

**Painel web** (`routes/web.php`): HTML, sessão e CSRF, acesso só da equipe: `/login`, `/agenda`, `/agendamentos`, `/anexos/{id}`, `/pacientes`, `/profissionais` e `/lista-espera`.

**Rota técnica:** `GET /health`.

**Interfaces de saída:**

- WhatsApp Cloud API da Meta: `graph.facebook.com/{versão}/{phone_number_id}/messages`, com template aprovado;
- Twilio: `api.twilio.com/2010-04-01/Accounts/{sid}/Messages.json`;
- S3 (API compatível);
- Sentry.

## 7. Escalabilidade

- **Web:** a aplicação não guarda estado em disco local, porque a sessão fica no Redis e os anexos no S3 ([ADR-012](adrs/ADR-012-anexos-no-s3-com-url-pre-assinada.md)). Por isso ela escala horizontalmente atrás do balanceador; os rastros registram duas instâncias em produção. `TrustProxies` está configurado para rodar atrás do load balancer (`69b2887`).
- **Lembretes:** o comando só seleciona e enfileira, e o envio é assíncrono no worker ([ADR-006](adrs/ADR-006-fila-redis-com-worker-dedicado.md)). A capacidade de envio cresce com mais workers na fila `notificacoes`.
- **Banco:** com o schema único, uma migration roda uma vez para todas as clínicas, qualquer que seja o número delas, sem o estado misto do modelo antigo. A ata previa menos conexões, e o Slack de 2023-10-17 registra queda de custo depois da mudança ([ADR-014](adrs/ADR-014-schema-unico-com-tenant-id.md)). O banco é uma instância única (RDS) e continua sendo o ponto central de carga.
- **Volume citado nos rastros:** 900 clínicas ativas em 2025-02 (`contexto/slack/geral.md`). A maior clínica tinha cerca de 30 mil pacientes em 2023, e a busca por nome direto no banco foi considerada suficiente (Slack #geral, 2023-06-06).

## 8. Segurança

- **Isolamento entre clínicas:** feito na aplicação, com o escopo global `TenantScope` e o middleware `IdentificarTenant` ([ADR-014](adrs/ADR-014-schema-unico-com-tenant-id.md)). Há testes de isolamento em `tests/Feature/Tenancy/`.
- **Dados sensíveis:** `cpf` e `notas_clinicas` são cifrados na aplicação com o cast `encrypted` (chave `APP_KEY`). A busca por CPF usa `cpf_hash`, um HMAC-SHA256 com `CPF_HASH_KEY` separada do banco ([ADR-013](adrs/ADR-013-criptografia-de-campos-sensiveis.md)). Segundo o e-mail da DPO, o RDS tem criptografia de disco.
- **Autenticação:**
  - equipe: sessão no Redis, CSRF e senha com hash;
  - paciente: token Sanctum opaco por dispositivo, revogável apagando a linha ([ADR-010](adrs/ADR-010-autenticacao-da-api-com-sanctum.md)), com limite de 60 requisições por minuto na API.
- **Anexos:** nunca públicos. O download é por URL pré-assinada de 10 minutos, e segundo os rastros o bucket tem bloqueio de acesso público e uma role só com put e get ([ADR-012](adrs/ADR-012-anexos-no-s3-com-url-pre-assinada.md)).
- **Segredos:** os tokens de WhatsApp, Twilio, S3 e Sentry vêm do `.env`. O `.env.example` traz só valores de desenvolvimento.

## 9. Observabilidade

- **Logs:** `LOG_CHANNEL=stderr` no `.env.example`, ou seja, logs na saída dos contêineres. Os envios de lembrete, as mudanças de status (`RegistrarMudancaDeStatus`) e os avisos da lista de espera vão para o log.
- **Erros:** Sentry (`sentry/sentry-laravel` 4, `config/sentry.php`), reportado pelo `Handler`. O `SENTRY_TRACES_SAMPLE_RATE` é 0, então não há tracing de performance. Segundo o postmortem de 2022, o Sentry detectou o incidente em dois minutos.
- **Health check:** `GET /health` responde 200 sem checar dependências.
- **Fila:** jobs falhos vão para `failed_jobs` e podem ser reprocessados com `queue:retry`.
- **Métricas:** não há métricas de aplicação nem de fila no repositório.

## 10. Riscos

Cada risco aponta para a evidência no código ou nos rastros. Nenhum foi corrigido aqui: o escopo deste trabalho é documentação.

1. **Escopo de tenant que libera tudo sem contexto.** O `TenantScope` só filtra quando o `TenantContext` está ativo (`app/Tenancy/TenantScope.php`). Em comando, job ou qualquer código sem tenant definido, uma consulta via model devolve dados de todas as clínicas. O `EnviarLembreteAgendamento` carrega só o `agendamentoId`, sem `tenant_id` no payload como a ata de 2022-05-20 previa para os jobs, e roda sem contexto. Hoje ele busca por id, o que funciona, mas a proteção depende de cada novo job ou comando lembrar de filtrar.
2. **Consultas fora do escopo global.** `DB::table`, SQL cru e `withoutGlobalScopes` não passam pelo `TenantScope`. A mitigação registrada na ata é revisão obrigatória e testes de isolamento, ou seja, depende de processo (ver [ADR-014](adrs/ADR-014-schema-unico-com-tenant-id.md)).
3. **Tokens da API sem expiração.** `config/sanctum.php` tem `'expiration' => null`. A coluna `expires_at` existe, mas a emissão em `AuthController` não a preenche. Um token de celular perdido vale até ser revogado manualmente.
4. **Chaves de criptografia.** Perder ou trocar a `APP_KEY` sem procedimento torna `cpf` e `notas_clinicas` ilegíveis. Trocar a `CPF_HASH_KEY` quebra a busca por CPF até recalcular os hashes. O repositório não descreve rotação.
5. **Banco único.** Todas as clínicas dependem de uma instância de PostgreSQL. Uma migration pesada ou uma consulta lenta afeta todas. A janela de manutenção do RDS citada nos rastros foi de cerca de 10 minutos de indisponibilidade (Slack #arquitetura, 2024-02-07).
6. **Acoplamento de timeouts da fila.** O job tem 30 segundos, o worker 60 e o `retry_after` 90. Se esses valores perderem a coerência, jobs voltam à fila durante a execução e o paciente recebe mensagem duplicada, como já aconteceu (Slack #arquitetura, 2024-03-12). A trava de cache do enfileiramento dura 1 hora e o job confere `lembrete_enviado_em`, mas um envio que dá certo e falha antes de gravar ainda pode repetir.
7. **Fuso horário.** Os horários são gravados no fuso da clínica e o Postgres roda em UTC. Qualquer comparação nova com `now()` do banco repete o bug de 2022-11-08 (`81c9949`).
8. **Dependência de provedores de mensagem.** O WhatsApp depende do template aprovado e da versão da Graph API (padrão `v18.0`); o SMS depende do Twilio. Instabilidade do provedor gera retries e atrasos.
9. **Lista de espera só registra.** O `AvisarListaEspera` marca `avisado_em` e escreve no log, mas não envia mensagem ao paciente. Quem lê o nome pode assumir um aviso que não acontece.
10. **Health check raso.** `/health` não verifica banco, Redis nem S3, então um balanceador pode manter no ar uma instância que não consegue atender.
11. **Documentação desatualizada no repositório.** O `docs/ARQUITETURA.md`, de 2019, ainda descreve schema por clínica, VPS, e-mail síncrono e anexos em disco local, tudo já substituído (ver as ADRs Superseded no [índice](adrs/README.md)). Este HLD e as ADRs são a referência do estado atual.
12. **Infraestrutura de produção fora do repositório.** Não há IaC nem pipeline versionados. O que se sabe da produção vem de mensagens de chat e do postmortem.
