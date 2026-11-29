# ADR-007: Interface `CanalLembrete` para desacoplar o job do canal de envio

- Status: Accepted
- Data: 2020-03-10
- Relações: relates to [ADR-006](ADR-006-fila-redis-com-worker-dedicado.md)
- Evidências:
  - Commits: `850b301` (interface de canal pros lembretes), `4c4d6a8` (testes dos canais), `16d93d2` (fábrica e cadeia de canais, já com a ADR-015)
  - Arquivos: `app/Lembretes/CanalLembrete.php`, `app/Lembretes/Canais/EmailCanal.php`, `app/Jobs/EnviarLembreteAgendamento.php`, `app/Lembretes/FabricaDeCanais.php`
  - Rastros: `contexto/slack/arquitetura.md` (2020-03-10), `contexto/slack/geral.md` (2023-09-12)

## Contexto

Em março de 2020, clínicas relataram que pacientes não liam e-mail e que as faltas subiam: 22% em fevereiro numa delas. A decisão foi passar a enviar SMS (ADR-008). Helena pediu que o sistema ficasse preparado para um futuro canal de WhatsApp (Slack #arquitetura, 2020-03-10).

## Opções consideradas

1. O job chamar o provedor de SMS diretamente.
2. Uma interface de canal, com cada meio de envio (e-mail, SMS, futuros) como uma implementação.

## Decisão

Escolhida a opção 2. Rafael (Slack #arquitetura, 2020-03-10): "o job não chama o Twilio direto. cria uma interface `CanalLembrete` com `enviar($paciente, $mensagem)`, e o e-mail vira só uma implementação dela". O SMS seria outra implementação e o WhatsApp, quando viesse, "só mais uma". A escolha do canal ficou simples: um canal para todas as clínicas, configurado no `.env`.

No HEAD, a interface tem `nome()`, `aceita(Paciente)` e `enviar(Paciente, string)`. As implementações são `SmsTwilio`, `WhatsAppCloud`, `LogCanal` (dev) e `CanalComFallback`, montadas por `FabricaDeCanais` a partir de `config/lembretes.php`.

## Consequências

### Positivas

- O WhatsApp entrou em 2023 como mais uma implementação, com uma cadeia de fallback, e "quase não mexemos no job" (Marcos, Slack #geral, 2023-09-12). Juliana: "a interface de 2020 se pagou".
- Um canal de log (`8e6ba6a`) permite rodar em desenvolvimento sem enviar mensagens reais.

### Negativas

- Um nível a mais de indireção entre o job e o provedor. Isso vem da leitura do código; as fontes não registram consequências negativas.
- No desenho original, o canal era global (um para todo mundo, no `.env`), sem escolha por clínica (Slack #arquitetura, 2020-03-10).
