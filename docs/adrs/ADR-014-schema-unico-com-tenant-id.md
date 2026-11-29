# ADR-014: Schema único com `tenant_id` e escopo global na aplicação

- Status: Accepted
- Data: 2022-05-20
- Relações: supersedes [ADR-003](ADR-003-schema-por-clinica.md); depends on [ADR-013](ADR-013-criptografia-de-campos-sensiveis.md)
- Evidências:
  - Commits: `396964c` (escopo global de tenant nos models), `e75b0d0` (middleware `IdentificarTenant`), `08fab1a` (tabelas da clínica no `public` com `tenant_id`), `f60eb60` (comando para copiar os dados dos schemas), `f61f605` (testes de isolamento), `827b1b7` (remove o schema por clínica)
  - Arquivos: `app/Tenancy/BelongsToTenant.php`, `app/Tenancy/TenantScope.php`, `app/Tenancy/TenantContext.php`, `app/Http/Middleware/IdentificarTenant.php`, `database/migrations/2022_06_09_162000_add_tenant_id_to_tabelas_da_clinica.php`, `database/migrations/2022_06_28_113000_remove_schema_from_tenants_table.php`
  - Rastros: `contexto/atas/2022-05-20-reuniao-tenancy.md`, `docs/postmortems/2022-04-12-deploy-travado.md`, `contexto/emails/2022-05-03-dpo-criptografia.md`, `contexto/slack/arquitetura.md` (2022-06-27), `contexto/slack/geral.md` (2023-10-17)

## Contexto

Em 2022-04-12, o `tenants:migrate` levou cerca de 5h30 para passar por 380 schemas, e as clínicas não migradas ficaram com erro 500 (postmortem). A primeira ação do postmortem foi "Avaliar o modelo de multi-tenancy". Na reunião de 2022-05-20, Rafael listou os dois problemas que qualquer opção precisava resolver (ata, Contexto):

1. o tempo de migration cresce com o número de clínicas: eram 380, com previsão de passar de 600 até o fim de 2023;
2. o deploy passa por um estado misto entre schemas migrados e não migrados.

## Opções consideradas

1. **(a)** Manter um schema por clínica, rodando as migrations em paralelo.
2. **(b)** Um banco por clínica.
3. **(c)** Schema único com Row Level Security (RLS) do Postgres.
4. **(d)** Schema único com coluna `tenant_id` e escopo global na aplicação.

## Decisão

Escolhida a opção (d) (ata de 2022-05-20):

- todas as tabelas da clínica passam a ter `tenant_id`;
- a trait `BelongsToTenant` aplica um escopo global que filtra por `tenant_id` e preenche o campo na criação;
- o middleware identifica a clínica do usuário logado (ou do token, na API);
- os jobs carregam o `tenant_id` no payload;
- o `tenants:migrate` deixa de existir, e volta o `php artisan migrate` normal.

Num ponto, o HEAD diverge da ata: o `EnviarLembreteAgendamento` carrega só o `agendamentoId`, sem `tenant_id` no payload (`app/Jobs/EnviarLembreteAgendamento.php`). O efeito disso está no risco 1 do [HLD](../HLD.md#10-riscos).

Motivo: a migration roda uma vez só, qualquer que seja o número de clínicas, e o deploy deixa de ter estado misto.

Descartes registrados na ata:

- **(a)** Só reduz o tempo (de 5h30 para cerca de 50 minutos com 8 processos). O tempo continua crescendo, o estado misto continua e o paralelismo é limitado pela carga do banco.
- **(b)** Piora a migração e a gestão de conexões, e o limite de conexões do RDS já era uma preocupação.
- **(c)** Conflita com o pool de conexões, pelo risco de uma requisição herdar a variável de sessão da anterior e ver outra clínica. E ninguém do time dominava RLS. Rafael registrou que a ideia "pode ser revisitada se o time ganhar experiência".

Condição: a unificação só começaria depois da criptografia de campos em produção (ADR-013). A janela de migração foi num sábado e terminou com as contagens batendo (Slack #arquitetura, 2022-06-27). O `827b1b7` (2022-06-28) remove o schema por clínica.

## Divergência entre fontes

- **Ata de 2022-05-20:** o motivo é o deploy. A economia é citada como "efeito colateral bem-vindo" (menos conexões e metadados, provavelmente um RDS menor), e o texto diz explicitamente: "**Não foi motivo da escolha**; Rafael pediu para não vender a mudança internamente como economia, porque o motivo é o deploy".
- **Slack #geral, 2023-10-17:** Helena, montando a apresentação para o conselho, escreve que "a unificação do banco foi pra economizar no RDS", e Thiago responde "sim, a conta caiu bastante depois disso".

**Fonte adotada: a ata.** É o registro da própria reunião de decisão, escrito no dia por um participante (Marcos), e já antecipa e rejeita essa leitura. A mensagem de Helena foi escrita um ano e meio depois, por quem não estava na reunião, e a resposta do Thiago fala do efeito (a conta caiu). Na própria ata, foi o Thiago quem levantou a economia como "efeito colateral bem-vindo". O postmortem também põe a avaliação do modelo como ação do incidente de deploy ("Avaliar o modelo de multi-tenancy").

## Consequências

### Positivas

- Uma migration roda uma vez para todas as clínicas, sem estado misto no deploy.
- Menos conexões e metadados no banco. A conta de infraestrutura caiu depois da mudança (Slack #geral, 2023-10-17), mas esse foi um efeito, não o motivo.
- O isolamento entre clínicas é coberto por testes (`f61f605`), como a DPO recomendou.

### Negativas

- A separação física deixa de existir. Uma consulta que fuja do escopo global (SQL cru, `DB::table`, `withoutGlobalScopes`) pode trazer dados de outra clínica. A mitigação registrada na ata é testes de isolamento e revisão obrigatória desses usos.
- Os dados sensíveis passam a depender da criptografia de campo (ADR-013).
- Exigiu uma migração única de todos os schemas `clinica_<slug>`, com janela fora do horário comercial e verificação de contagem.
