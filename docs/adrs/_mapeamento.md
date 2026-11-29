# Mapeamento de candidatos a ADR

Rascunho de trabalho, que fica fora da contagem de ADRs. Cada candidato saiu do cruzamento entre o `git log` (163 commits, de 2019-04-01 a 2025-11-18 no recorte da Horalis), o código no HEAD e os rastros: `contexto/`, `docs/ARQUITETURA.md` e `docs/postmortems/`.

Critério de corte, a regra dos 3 Es:

- **Estrutural:** muda como o sistema é construído ou integrado.
- **Evidente:** quem chega precisa saber o porquê.
- **Estável:** dura meses ou anos.

Um candidato que falha em qualquer um dos três não vira ADR. Também ficam de fora os casos que o curso aponta como não sendo matéria de ADR: detalhe de configuração, implementação trivial, processo de time, experimento descartado e manutenção de versão.

## Candidatos que viram ADR

Todas as datas seguem o formato AAAA-MM-DD.

| # | Data | Decisão | Fontes principais | Status | Relações | Lacunas e divergências |
|---|------|---------|-------------------|--------|----------|------------------------|
| 001 | 2019-04-02 | Monólito Laravel com telas Blade renderizadas no servidor | ata kickoff §2; `c5c258b`, `92b00f0` | Accepted | — | — |
| 002 | 2019-04-02 | PostgreSQL como banco de dados | ata kickoff §2 ("o Rafael já deixou configurado"); `c5c258b` | Accepted | — | **Needs Input:** motivo e alternativas, que a ata não registra |
| 003 | 2019-04-02 | Isolamento por schema por clínica (`clinica_<slug>`) | ata kickoff §3; `ARQUITETURA.md`; `7a4da6a`, `797ec44`, `47031f4` | Superseded | depends on 002; superseded by 014 | — |
| 004 | 2019-04-02 | Hospedagem numa VPS única | ata kickoff §2; `ARQUITETURA.md`; `48fa4b5` | Superseded | superseded by 011 | **Needs Input:** motivo e alternativas |
| 005 | 2019-06-03 | Lembretes enviados de forma síncrona por um comando agendado no cron | Slack #arquitetura 2019-06-03; `2187466` | Superseded | superseded by 006 | **Needs Input:** alternativas; o "por enquanto síncrono" foi decidido sem discussão registrada |
| 006 | 2020-02-12 | Fila no Redis com worker dedicado para os lembretes | Slack #arquitetura 2020-02-11/12; `e4cf1d5`, `2fb26b9`, `d79772d`, `8142e75` | Accepted | supersedes 005 | — |
| 007 | 2020-03-10 | Interface `CanalLembrete` para desacoplar o job do canal de envio | Slack #arquitetura 2020-03-10; `850b301` | Accepted | relates to 006 | — |
| 008 | 2020-03-10 | SMS via Twilio como canal dos lembretes | Slack #arquitetura 2020-03-10; `8aad430`, `ecca671` | Accepted | depends on 007; amended by 015 | **Needs Input:** outros provedores de SMS; só o Twilio foi olhado |
| 009 | 2021-02-17 | API REST versionada na URL (`/api/v1`), dentro do monólito | Slack #arquitetura 2021-02-17; `e75f608`, `c1f87bc`, `routes/api.php` | Accepted | relates to 001 | Divergência: `ARQUITETURA.md` planejava GraphQL; adotado o Slack, que é a decisão tomada e implementada |
| 010 | 2021-02-17 | Laravel Sanctum, com token opaco por dispositivo, na autenticação da API | Slack #arquitetura 2021-02-17; `4381c6b`, `e75f608` | Accepted | depends on 009 | — |
| 011 | 2021-06-07 | Migração da VPS para a AWS (RDS, ElastiCache, instâncias da aplicação e do worker) | Slack #arquitetura 2021-06-07; `69b2887`, `cad4e26`, `d93c79b` | Accepted | supersedes 004 | **Needs Input:** motivo, alternativas e data da decisão; só o anúncio do fim da migração foi registrado |
| 012 | 2021-08-10 | Anexos no S3, com download por URL pré-assinada | Slack #arquitetura 2021-08-10; `72295a3`, `1eec607`, `220dd2e` | Accepted | depends on 011 | **Needs Input:** alternativas, como sticky session ou disco compartilhado. Divergência de fato: o Slack fala em MinIO no dev, e o HEAD usa `adobe/s3mock` (`23ac85a`) |
| 013 | 2022-05-04 | Criptografia de campo para `cpf` e `notas_clinicas`, com `cpf_hash` (HMAC-SHA256) para a busca | e-mail da DPO 2022-05-03 e resposta 2022-05-04; `1be1d22`, `98ff77d`, `1896d92` | Accepted | — | — |
| 014 | 2022-05-20 | Schema único com `tenant_id` e escopo global (`BelongsToTenant`) | ata tenancy 2022-05-20; postmortem 2022-04-12; `396964c`, `e75b0d0`, `08fab1a`, `f60eb60`, `827b1b7` | Accepted | supersedes 003; depends on 013 | **Divergência de motivo:** Helena (#geral 2023-10-17) diz "foi pra economizar no RDS"; a ata diz "não foi motivo da escolha". Adotada a ata |
| 015 | 2023-09-12 | WhatsApp pela Cloud API da Meta como canal principal, com fallback para SMS | Slack #geral 2023-09-12; `174d1ba`, `e1dc55f`, `16d93d2` | Accepted | amends 008; depends on 007 | — |

## Candidatos avaliados que não viram ADR

| Candidato | Evidência | Por que fica de fora (3 Es e critérios do curso) |
|-----------|-----------|--------------------------------------------------|
| Busca de pacientes com Laravel Scout + Meilisearch | `a08461f`, `0494bd3`, `8629f57` e os reverts `a9de541`, `307e564`, `c99efbb`; #geral 2023-05-09 a 2023-06-06 | Não é **estável**: foi uma prova de conceito de duas semanas, revertida inteira. Experimento descartado não é decisão arquitetural vigente nem histórica |
| Troca do php-cs-fixer pelo Pint | `d179407`, `97ab0bf`; #geral 2023-01-10 | Não é **estrutural**: é ferramenta de formatação e não muda como o sistema é construído nem integrado |
| Sessão no Redis | `4e96d46`; #arquitetura 2021-08-10 ("sessão é só SESSION_DRIVER=redis") | Detalhe de **configuração** que reaproveita o Redis da ADR-006. Fica como consequência na ADR-012, sem decisão própria |
| `$timeout`, `$tries` e `$backoff` do job de lembrete | `83763e2`; #arquitetura 2024-03-12 | Detalhe de **configuração** e granular demais: são valores dentro da decisão de fila (ADR-006) |
| Upgrades do Laravel (6, 8, 9, 10) e do PHP | `5f57d55`, `2069974`, `9cae2ef`, `40d1dc9` | Manutenção de versão. A escolha estrutural (Laravel) já está na ADR-001; a versão não é **estável** como decisão |
| Versões de Postgres e Redis no compose | `ea99585`, `3962b4f`, `c83bd4a` | Manutenção de versão, sem mudança de arquitetura |
| Microsserviço de agenda e app consumindo GraphQL | `docs/ARQUITETURA.md` ("Próximos passos") | Não é **evidente**: era plano, nunca implementado. A API real é REST (ADR-009) |
| Sentry para erros | `2bc64ae` | Implementação trivial: um pacote e 4 linhas no `Handler`, trocável sem cruzar módulos. Sem rastro de escolha. Aparece no HLD como componente atual |
| Scheduler em contêiner próprio | `d93c79b` | Detalhe de topologia de execução (`d93c79b` só altera o `docker-compose.yml`), sem rastro de discussão nem de motivo |
| Remoção do canal de e-mail dos lembretes | `5b4aca3` | Limpeza de código morto: desde a ADR-008, o canal era um só, configurado no `.env`, e o e-mail deixou de ser usado. Não há decisão nova |
| Eventos e listeners de mudança de status | `8aad4ed`, `9c5c3ab` | Implementação localizada, em 2 classes e sem impacto entre módulos |
| Padrão de nome de branch e congelamento de deploy | #arquitetura 2021-07-14 e 2022-12-15; #geral 2024-12-13 | Processo de time, não arquitetura |
| Campos e status de domínio (convênio, faltou/realizado, lista de espera) | `bc6e413`, `fc66a73`, `7af58ab` | Modelagem de negócio, que o curso aponta como não sendo ADR |
| Correção do fuso nos lembretes | `81c9949`; #geral 2022-11-08 | Correção de bug, não decisão |
