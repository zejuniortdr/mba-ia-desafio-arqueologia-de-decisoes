# ADR-002: PostgreSQL como banco de dados

- Status: Accepted
- Data: 2019-04-02
- Evidências:
  - Commits: `c5c258b` (projeto inicial com `DB_CONNECTION=pgsql`)
  - Arquivos: `config/database.php`, `.env.example`, `docker-compose.yml`
  - Rastros: `contexto/atas/2019-04-02-kickoff-tecnico.md` (seção 2, "Outros pontos de stack"), `docs/ARQUITETURA.md` (Banco de dados e clínicas)

## Contexto

No kickoff técnico de 2019-04-02, o banco aparece numa lista de "outros pontos de stack" como "Banco: Postgres (o Rafael já deixou configurado)". O commit inicial `c5c258b`, de 2019-04-01, já traz `'default' => env('DB_CONNECTION', 'pgsql')` em `config/database.php`. O banco é o mesmo até o HEAD: `postgres:16.15-alpine` no `docker-compose.yml` e RDS em produção desde a migração para a AWS (ADR-011).

## Opções consideradas

1. PostgreSQL, a opção escolhida.
2. **Needs Input:** as fontes não registram nenhuma alternativa avaliada (MySQL, por exemplo). Falta saber se houve comparação ou se a escolha foi só preferência de quem montou o projeto.

## Decisão

PostgreSQL como banco único da aplicação.

**Needs Input:** a ata registra a escolha como fato consumado ("o Rafael já deixou configurado"), sem motivo. Falta saber por que PostgreSQL foi escolhido. Uma pergunta em aberto é se o suporte a schemas, usado logo depois pelo isolamento por clínica (ADR-003), pesou na escolha. Nenhuma fonte afirma isso.

## Consequências

### Positivas

- O suporte a vários schemas num mesmo banco permitiu o isolamento por clínica com `search_path` (ADR-003), que dependia desse recurso.
- Funciona como serviço gerenciado (RDS) na AWS, sem troca de banco na migração (ADR-011).

### Negativas

- O Postgres roda em UTC, e os horários de agendamento são gravados no fuso da clínica. Na reescrita do `lembretes:enfileirar` durante a unificação de 2022, uma comparação com o `now()` do banco fez os lembretes saírem 3 horas adiantados (Slack #geral, 2022-11-08; correção em `81c9949`). Não é uma consequência registrada da escolha, mas é uma característica do ambiente que o time precisa conhecer.
- **Needs Input:** as fontes não registram consequências negativas que tenham sido previstas na escolha.
