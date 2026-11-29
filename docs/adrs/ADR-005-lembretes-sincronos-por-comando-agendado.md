# ADR-005: Lembretes enviados de forma síncrona por um comando agendado

- Status: Superseded
- Data: 2019-06-03
- Relações: superseded by [ADR-006](ADR-006-fila-redis-com-worker-dedicado.md)
- Evidências:
  - Commits: `2187466` (lembrete de consulta por e-mail), `d79772d` (o comando vira `lembretes:enfileirar`, já sob a ADR-006)
  - Arquivos: `app/Console/Commands/EnviarLembretes.php`, `app/Mail/LembreteConsulta.php`, `app/Console/Kernel.php`
  - Rastros: `contexto/slack/arquitetura.md` (2019-06-03 e 2020-02-11), `contexto/atas/2019-04-02-kickoff-tecnico.md` (seção 2), `docs/ARQUITETURA.md` (Lembretes)

## Contexto

O escopo do MVP incluía o lembrete do atendimento para o paciente por e-mail (ata do kickoff, seção 1). A ata deixou o mecanismo em aberto: "Lembretes: comando agendado no cron (detalhes com a Juliana)". Na época eram três clínicas.

## Opções consideradas

1. Comando agendado que seleciona os agendamentos das próximas 24 horas e envia cada e-mail na hora, de forma síncrona.
2. **Needs Input:** as fontes não registram alternativas avaliadas em 2019, como fila desde o início. Só aparece o "por enquanto síncrono mesmo, são 3 clínicas" (Rafael, Slack #arquitetura, 2019-06-03).

## Decisão

Comando `lembretes:enviar`, agendado no `app/Console/Kernel.php` para rodar a cada 10 minutos, com o cron do servidor chamando o `schedule:run` a cada minuto. O comando percorre as clínicas, busca os agendamentos das próximas 24 horas sem lembrete, envia o e-mail de forma síncrona pelo SMTP do `.env` e grava `lembrete_enviado_em` (`docs/ARQUITETURA.md`, Lembretes; Slack #arquitetura, 2019-06-03).

O motivo registrado é o volume pequeno ("são 3 clínicas"). **Needs Input:** falta saber se o limite dessa escolha foi discutido na época.

## Consequências

### Positivas

- Implementação simples, sem infraestrutura de fila, adequada a três clínicas: rodava em 20 segundos (Juliana, Slack #arquitetura, 2020-02-11).

### Negativas

- O tempo de execução cresce com o volume. Em fevereiro de 2020, o comando levou 14 minutos; como o cron chamava a cada 10, duas execuções pegavam os mesmos agendamentos e pacientes recebiam o lembrete duas ou três vezes (Slack #arquitetura, 2020-02-11).
- O envio dependia da velocidade do SMTP da VPS, com uma conexão por e-mail.
- Foi substituída pela fila (ADR-006).
