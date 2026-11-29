# ADR-008: SMS via Twilio como canal dos lembretes

- Status: Accepted
- Data: 2020-03-10
- Relações: depends on [ADR-007](ADR-007-interface-canal-lembrete.md); amended by [ADR-015](ADR-015-whatsapp-cloud-api-com-fallback-sms.md)
- Evidências:
  - Commits: `8aad430` (canal de SMS com Twilio), `ecca671` (config dos lembretes no env, padrão `sms`), `13eb367` (telefone sem DDD no SMS)
  - Arquivos: `app/Lembretes/Canais/SmsTwilio.php`, `config/lembretes.php`, `.env.example`
  - Rastros: `contexto/slack/arquitetura.md` (2020-03-10 a 2020-03-16), `contexto/slack/geral.md` (2023-09-12)

## Contexto

Seis clínicas relataram que pacientes não liam o e-mail de lembrete. Na Odonto Vila Mariana, as faltas subiram para 22% em fevereiro de 2020. As clínicas pediam SMS, e muitas pediam WhatsApp, mas o WhatsApp oficial era "bem burocrático" na época (Slack #arquitetura, 2020-03-10).

## Opções consideradas

1. Continuar só no e-mail, melhorando texto e horário, com envios 24h e 2h antes (proposta do Marcos).
2. WhatsApp.
3. SMS por um provedor externo.

## Decisão

Escolhida a opção 3, com o Twilio:

- **Só e-mail:** descartado porque "o paciente não abre o e-mail, não é questão de horário" (Helena). Rafael concordou: "ficar só no e-mail não resolve as faltas".
- **WhatsApp:** adiado por ser burocrático; SMS "dá pra fazer rápido" (Juliana).
- **Provedor:** Rafael: "provedor externo, não vou inventar nada. olhei o Twilio, API simples e tem número brasileiro".

O SMS foi implementado como uma implementação de `CanalLembrete` (ADR-007), e `ecca671` mudou o canal padrão de `email` para `sms`. O SMS entrou em produção primeiro nas três parceiras, em 2020-03-16.

**Needs Input:** as fontes não registram outros provedores de SMS avaliados nem a comparação de custo. Helena perguntou o preço e Marcos respondeu "uns centavos, te mando a planilha", mas a planilha não está nas fontes.

## Consequências

### Positivas

- O lembrete passou a chegar por um meio que o paciente lê mais que o e-mail.
- Integração por HTTP simples com a API do Twilio (`app/Lembretes/Canais/SmsTwilio.php`).

### Negativas

- Custo por mensagem. Em 2023, o SMS foi descrito como "caro por mensagem" e lido "muito menos que whatsapp" (Rafael, Slack #geral, 2023-09-12).
- Dependência de um provedor externo: em 2024-03-11, a instabilidade do Twilio deixou jobs de lembrete presos e alguns repetidos (Slack #arquitetura, 2024-03-12).
- Emendada pela ADR-015: o SMS deixa de ser o canal principal e vira fallback do WhatsApp.
