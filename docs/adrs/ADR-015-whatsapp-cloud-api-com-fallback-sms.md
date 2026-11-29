# ADR-015: WhatsApp pela Cloud API da Meta como canal principal, com fallback para SMS

- Status: Accepted
- Data: 2023-09-12
- Relações: amends [ADR-008](ADR-008-sms-via-twilio.md); depends on [ADR-007](ADR-007-interface-canal-lembrete.md)
- Evidências:
  - Commits: `174d1ba` (canal de WhatsApp pela Cloud API), `e1dc55f` (opt-in de WhatsApp no cadastro do paciente), `16d93d2` (WhatsApp como canal principal com fallback para SMS), `0e38e8f` (testes do fallback)
  - Arquivos: `app/Lembretes/Canais/WhatsAppCloud.php`, `app/Lembretes/CanalComFallback.php`, `app/Lembretes/FabricaDeCanais.php`, `config/lembretes.php`, `database/migrations/2023_09_06_104000_add_aceita_whatsapp_to_pacientes_table.php`
  - Rastros: `contexto/slack/geral.md` (2023-09-12), `contexto/slack/arquitetura.md` (2020-03-10)

## Contexto

Desde 2020, as clínicas pediam WhatsApp para os lembretes, que eram por SMS (ADR-008) porque o WhatsApp oficial era burocrático na época (Slack #arquitetura, 2020-03-10). Em julho e agosto de 2023, um piloto com 40 clínicas mediu a queda das faltas de 18% para 11% (Rafael, Slack #geral, 2023-09-12).

## Opções consideradas

1. Continuar só no SMS.
2. WhatsApp por um BSP (Business Solution Provider) intermediário.
3. WhatsApp direto pela Cloud API da Meta.

## Decisão

Escolhida a opção 3, com o WhatsApp como canal principal e o SMS como fallback, anunciada em 2023-09-12 no Slack #geral:

- **Só SMS:** descartado porque "o SMS é o 18% do piloto. é caro por mensagem e paciente lê muito menos que whatsapp" (Rafael).
- **BSP:** descartado porque os dois BSPs avaliados "cobram por mensagem em cima do que a meta já cobra, e seria mais um intermediário guardando dado de paciente" (Juliana).
- **Cloud API direta:** "ficou simples: template aprovado no gerenciador da Meta e uma chamada HTTP por lembrete" (Rafael).

O WhatsApp só vai para pacientes com `aceita_whatsapp` marcado. Sem o aceite, ou se a mensagem falhar, sai SMS. A cadeia está em `CanalComFallback`, com a ordem `['whatsapp', 'sms']` em `config/lembretes.php`, e entrou como mais uma implementação de `CanalLembrete` (ADR-007).

Esta ADR emenda a ADR-008: o SMS via Twilio continua, mas deixa de ser o canal principal e passa a ser o fallback.

## Consequências

### Positivas

- Faltas menores nas clínicas do piloto: de 18% para 11% (Slack #geral, 2023-09-12).
- Sem intermediário guardando dados de pacientes e sem custo de BSP por cima da Meta.
- O job quase não mudou, graças à interface de canal (Slack #geral, 2023-09-12).

### Negativas

- Dependência do template aprovado no gerenciador da Meta e da versão da Graph API (`WHATSAPP_API_VERSION`, padrão `v18.0` em `config/lembretes.php`).
- Dois provedores externos para operar: a Meta e o Twilio.
- O aceite (`aceita_whatsapp`) precisa ser coletado. No início, só no cadastro do painel; no app, "entra na próxima versão" (Beatriz, Slack #geral, 2023-09-12).
