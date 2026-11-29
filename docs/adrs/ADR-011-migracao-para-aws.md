# ADR-011: Migração da VPS para a AWS (RDS, ElastiCache e instâncias gerenciadas)

- Status: Accepted
- Data: 2021-06-07
- Relações: supersedes [ADR-004](ADR-004-hospedagem-em-vps-unica.md)
- Evidências:
  - Commits: `69b2887` (configuração para rodar atrás do load balancer), `cad4e26` (remove script de deploy da VPS), `d93c79b` (scheduler em contêiner próprio)
  - Arquivos: `app/Http/Middleware/TrustProxies.php`, `scripts/deploy.sh`, `docker-compose.yml`
  - Rastros: `contexto/slack/arquitetura.md` (2021-06-07, 2021-08-10 e 2022-04-12), `docs/postmortems/2022-04-12-deploy-travado.md` (Contexto da infraestrutura), `contexto/emails/2022-05-03-dpo-criptografia.md`

## Contexto

Até 2021, a produção rodava numa VPS única (ADR-004). Em 2021-06-07, Rafael registrou no Slack #arquitetura: "a migração da VPS pra AWS terminou na sexta. RDS, ElastiCache, aplicação e worker rodando lá. a VPS desliga dia 30". Juliana respondeu "finalmente". O commit `69b2887` (2021-05-11) prepara a aplicação para rodar atrás de um load balancer, e o `cad4e26` (2021-06-08) remove o deploy da VPS.

**Needs Input:** as fontes não registram a discussão nem a data da decisão de migrar, só o anúncio de que a migração terminou. A data desta ADR é a do anúncio.

## Opções consideradas

1. Migrar para a AWS, com serviços gerenciados (RDS para o Postgres e ElastiCache para o Redis).
2. **Needs Input:** as fontes não registram alternativas avaliadas, como outra nuvem, uma VPS maior ou PaaS.

## Decisão

Produção migrada para a AWS: Postgres no RDS, Redis no ElastiCache, e a aplicação e o worker em instâncias na AWS. Depois da migração, a infraestrutura descrita no postmortem de 2022 é esta:

- uma instância de RDS;
- duas instâncias da aplicação atrás de um balanceador;
- um contêiner de worker;
- Redis gerenciado para fila e sessões;
- Sentry;
- deploy por pipeline.

O RDS tem criptografia de disco ativada (e-mail da DPO, 2022-05-03).

**Needs Input:** as fontes não registram o motivo da migração. Dois indícios aparecem no histórico, mas nenhuma fonte os liga à decisão, e por isso não foram adotados como motivo:
- em 2020-02-12, Rafael disse que reveria a fila em SQS "se um dia a gente for pra lá";
- a VPS tinha gargalos de recursos à tarde (ADR-004).

## Consequências

### Positivas

- Banco e Redis passam a ser serviços gerenciados, e o RDS tem criptografia de disco ativada (e-mail da DPO, 2022-05-03).
- Abriu espaço para escalar a aplicação horizontalmente: a segunda instância atrás do balanceador entrou em 2021-08-09 (Slack #arquitetura, 2021-08-10).

### Negativas

- Rodar em várias instâncias expôs estado guardado em disco local. Anexos davam 404 e usuários eram deslogados quando a requisição caía em outra instância (Slack #arquitetura, 2021-08-10). Isso levou à ADR-012.
- O limite de conexões do RDS virou preocupação na escolha do modelo de tenancy em 2022 (`contexto/atas/2022-05-20-reuniao-tenancy.md`, opção b).
