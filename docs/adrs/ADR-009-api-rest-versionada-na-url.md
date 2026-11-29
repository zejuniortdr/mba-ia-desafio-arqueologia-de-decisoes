# ADR-009: API REST versionada na URL (/api/v1), dentro do monólito

- Status: Accepted
- Data: 2021-02-17
- Relações: relates to [ADR-001](ADR-001-monolito-laravel-com-blade.md)
- Evidências:
  - Commits: `e75f608` (login do paciente por token), `c1f87bc` (horários livres), `5d1b376` (agendamentos do paciente), `b267361` (cancelamento pelo app), `4f09b9c` (testes da v1)
  - Arquivos: `routes/api.php`, `app/Http/Controllers/Api/V1/AgendamentoController.php`, `app/Http/Controllers/Api/V1/HorarioController.php`, `app/Http/Resources/AgendamentoResource.php`
  - Rastros: `contexto/slack/arquitetura.md` (2021-02-17, 2021-03-24 e 2023-08-01), `docs/ARQUITETURA.md` (Próximos passos)

## Contexto

Em 2021, o escopo da primeira versão do app do paciente ficou fechado: ver horários livres, marcar, ver os próprios agendamentos e cancelar. Até então tudo era Blade (ADR-001), e o app precisava de uma API. App de loja não permite forçar atualização, então "tem paciente que vai ficar meses com a versão velha instalada" (Beatriz, Slack #arquitetura, 2021-02-17).

## Opções consideradas

1. REST com a versão na URL (/api/v1/...).
2. REST com a versão em header.
3. GraphQL, planejado no `docs/ARQUITETURA.md` de 2019 ("App do paciente em React Native, consumindo uma API GraphQL").

## Decisão

REST com a versão na URL, servido pelo mesmo monólito em `routes/api.php` (Rafael e Beatriz, Slack #arquitetura, 2021-02-17):

- o contrato não pode quebrar: uma mudança grande vira /api/v2, e a `v1` continua viva até os usuários atualizarem o app;
- versão na URL contra versão em header: Marcos achava o header "mais correto", mas Beatriz argumentou que a URL "é mais fácil de enxergar no log e de rotear. e no app é só a base url". Rafael fechou: "vai de URL. simples".

A /api/v1 entrou em produção em 2021-03-24.

## Divergência entre fontes

O `docs/ARQUITETURA.md` (julho de 2019) prevê uma API GraphQL para o app. O Slack de 2021-02-17 registra a decisão por REST, e é REST que está implementado em `routes/api.php`. Adotei o Slack: é o registro da decisão efetivamente tomada, com os participantes, e o código confirma. O `docs/ARQUITETURA.md` era um plano de próximos passos e nunca foi atualizado. **Needs Input:** as fontes não dizem se GraphQL chegou a ser discutido em 2021 nem por que foi abandonado.

## Consequências

### Positivas

- O contrato estável permitiu que o app 3.0 continuasse na /api/v1, sem precisar de `v2` (Beatriz, Slack #arquitetura, 2023-08-01).
- A versão fica visível nos logs e no roteamento.
- Reaproveita models, regras e o serviço de disponibilidade do painel (`8cd4f7d`), sem um segundo projeto.

### Negativas

- Toda mudança na API precisa preservar a compatibilidade da `v1` enquanto houver apps antigos instalados.
- API e painel compartilham deploy e base de código (ver ADR-001).
