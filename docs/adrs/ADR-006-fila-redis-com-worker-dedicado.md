# ADR-006: Fila no Redis com worker dedicado para os lembretes

- Status: Accepted
- Data: 2020-02-12
- Relações: supersedes [ADR-005](ADR-005-lembretes-sincronos-por-comando-agendado.md); relates to [ADR-007](ADR-007-interface-canal-lembrete.md)
- Evidências:
  - Commits: `e4cf1d5` (Redis e worker no compose), `2fb26b9` (job de envio do lembrete), `d79772d` (`lembretes:enviar` vira `lembretes:enfileirar`), `8142e75` (evita lembrete duplicado na fila), `6252025` (tabela de failed jobs)
  - Arquivos: `app/Jobs/EnviarLembreteAgendamento.php`, `app/Console/Commands/EnfileirarLembretes.php`, `app/Console/Kernel.php`, `config/queue.php`, `docker-compose.yml`
  - Rastros: `contexto/slack/arquitetura.md` (2020-02-11 a 2020-02-18 e 2024-03-12), `docs/postmortems/2022-04-12-deploy-travado.md`

## Contexto

Em fevereiro de 2020, o `lembretes:enviar` síncrono (ADR-005) levou 14 minutos numa execução. Como o cron chamava o comando a cada 10 minutos, execuções se sobrepunham e pacientes recebiam lembretes duplicados. O envio era síncrono, com uma conexão SMTP por e-mail, e o SMTP da VPS ficava lento à tarde (Slack #arquitetura, 2020-02-11). O `withoutOverlapping` sozinho resolveria a duplicação, mas não o tempo: "a execução seguinte só pula e os lembretes atrasam" (Juliana, 2020-02-11).

## Opções consideradas

1. Fila com driver `database` (tabela `jobs` no Postgres).
2. Fila no Amazon SQS.
3. Fila no Redis, com worker num container separado.

## Decisão

Escolhida a opção 3, Redis com worker dedicado (Slack #arquitetura, 2020-02-12):

- **database:** descartada porque o worker faria polling e lock na tabela `jobs` o tempo todo, pesando no Postgres, "que já fica apertado na VPS de tarde". Havia ainda a dúvida de em qual schema a tabela ficaria.
- **SQS:** Juliana lembrou que "a gente nem tá na aws", e Rafael descartou: "não vou abrir conta na aws só pra ter fila. se um dia a gente for pra lá a gente revê".
- **Redis:** Marcos propôs "sobe um container de redis na VPS e roda o worker num container separado", Juliana topou ("é leve") e Rafael fechou.

Desenho combinado:

- o comando vira `lembretes:enfileirar` e só seleciona o que precisa sair;
- ele despacha um job `EnviarLembreteAgendamento` por lembrete, na fila `notificacoes`, separada da `default`;
- um lock no cache por agendamento evita despacho duplicado;
- o `withoutOverlapping`, combinado em 2020-02-11, entra junto no agendamento.

No HEAD, o worker roda `queue:work redis --queue=notificacoes,default --tries=3 --timeout=60` (`docker-compose.yml`). O job tem `$timeout = 30`, `$tries = 3` e `$backoff = [30, 120, 300]`, ajustados em `83763e2` (Slack #arquitetura, 2024-03-12).

## Consequências

### Positivas

- O enfileiramento passou a rodar em 3 segundos, e as reclamações de duplicado pararam (Slack #arquitetura, 2020-02-17 e 2020-02-18).
- Jobs falhos ficam guardados e podem ser reprocessados com `queue:retry`, o que limitou as perdas no incidente de 2022-04-12 (postmortem, "O que funcionou").
- O Redis ficou disponível para outros usos, como cache e sessão (ADR-012).

### Negativas

- Mais um serviço e mais um processo para operar: o Redis e o worker, com supervisor reiniciando na VPS (Slack #arquitetura, 2020-02-17).
- Os timeouts do job, do worker e o `retry_after` da conexão precisam ficar coerentes entre si. Quando não ficaram, jobs presos voltaram para a fila e alguns SMS saíram repetidos (Slack #arquitetura, 2024-03-12).
- Em deploy com migration, o worker continua consumindo e acumula falhas se não for pausado (postmortem, "O que não funcionou").
