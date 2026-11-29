# ADR-003: Isolamento dos dados por schema por clínica

- Status: Superseded
- Data: 2019-04-02
- Relações: depends on [ADR-002](ADR-002-postgresql-como-banco-de-dados.md); superseded by [ADR-014](ADR-014-schema-unico-com-tenant-id.md)
- Evidências:
  - Commits: `3b304c1` (wip tenancy), `7a4da6a` (migrations da clínica separadas e `search_path` no middleware), `797ec44` (`tenants:migrate`), `47031f4` (`tenants:criar`), `827b1b7` (remoção, já sob a ADR-014)
  - Arquivos: `app/Http/Middleware/DefinirSchemaTenant.php`, `app/Console/Commands/TenantsMigrate.php`, `app/Console/Commands/CriarTenant.php`, `database/migrations/2019_05_06_140000_create_tenants_table.php`
  - Rastros: `contexto/atas/2019-04-02-kickoff-tecnico.md` (seção 3), `docs/ARQUITETURA.md` (Banco de dados e clínicas), `contexto/slack/arquitetura.md` (2019-05-14)

## Contexto

O sistema ia guardar dados de saúde de pacientes, que a LGPD trata como dados sensíveis. O advogado da empresa recomendou que os dados de cada clínica ficassem isolados "da forma mais forte que for viável", para que um erro de programação não expusesse pacientes de uma clínica para outra (ata do kickoff, seção 3).

## Opções consideradas

1. Um schema por clínica (`clinica_<slug>`) no mesmo banco, com as mesmas tabelas em cada um.
2. Banco único com uma coluna `clinica_id` em cada tabela, filtrando por ela nas consultas.

## Decisão

Escolhida a opção 1. Cada clínica ganha seu próprio schema, e a aplicação aponta para o schema certo em cada requisição. A opção 2 foi descartada pelo risco de vazamento: "basta uma consulta sem o filtro para mostrar dados de outra clínica" (ata, seção 3).

O que foi implementado (`docs/ARQUITETURA.md` e os commits citados):

- o middleware `DefinirSchemaTenant` troca o `search_path` para `clinica_<slug>, public`;
- as migrations das tabelas da clínica ficam em `database/migrations/tenant` e rodam em todos os schemas com `php artisan tenants:migrate`;
- `php artisan tenants:criar` cria a clínica, o schema e o usuário admin;
- o schema `public` guarda `tenants` e `users`.

## Consequências

### Positivas

- Uma consulta sem filtro não enxerga dados de outra clínica: a separação vem do banco, não do código.
- O isolamento físico atendia à orientação jurídica sem depender de disciplina em cada consulta.

### Negativas

- O tempo de migration cresce com o número de clínicas. Em 2022-04-12, o `tenants:migrate` levou cerca de 5h30 para passar por 380 schemas, e as clínicas ainda não migradas ficaram com erro 500 (`docs/postmortems/2022-04-12-deploy-travado.md`).
- Todo deploy com migration passa por um estado misto, com parte das clínicas no schema novo e parte no antigo (postmortem, causa raiz, item 2).
- Exige disciplina: uma migration de tabela da clínica criada na pasta errada vai só para o `public` e a tela quebra (`docs/ARQUITETURA.md`).
- Esses problemas levaram à substituição pela ADR-014.
