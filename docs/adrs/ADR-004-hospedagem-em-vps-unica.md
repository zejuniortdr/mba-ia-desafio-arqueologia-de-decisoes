# ADR-004: Hospedagem numa VPS única

- Status: Superseded
- Data: 2019-04-02
- Relações: superseded by [ADR-011](ADR-011-migracao-para-aws.md)
- Evidências:
  - Commits: `48fa4b5` (script de deploy na VPS), `e4cf1d5` (supervisor do worker na VPS), `cad4e26` (remoção do deploy da VPS, já sob a ADR-011)
  - Arquivos: `scripts/deploy.sh`, `scripts/crontab`, `scripts/supervisor/horalis-worker.conf`
  - Rastros: `contexto/atas/2019-04-02-kickoff-tecnico.md` (seção 2), `docs/ARQUITETURA.md` (Infraestrutura)

## Contexto

O MVP precisava estar no ar em três meses para três clínicas (ata do kickoff, seção 1). O kickoff registra: "Hospedagem: uma VPS contratada pelo Rafael; ele cuida do servidor e dos backups".

## Opções consideradas

1. Uma VPS única com nginx, PHP-FPM, PostgreSQL e cron no mesmo servidor.
2. **Needs Input:** as fontes não registram alternativas avaliadas, como nuvem gerenciada ou PaaS.

## Decisão

Produção numa única VPS, com nginx, PHP-FPM, PostgreSQL e o cron no mesmo servidor e backup diário do banco feito pelo provedor (`docs/ARQUITETURA.md`, Infraestrutura). O deploy era feito por `scripts/deploy.sh` (`48fa4b5`). A partir de 2020, o worker da fila rodou na mesma VPS sob supervisor (`e4cf1d5`; Slack #arquitetura, 2020-02-17).

**Needs Input:** a ata registra a escolha sem motivo. Falta saber por que uma VPS, e não outra forma de hospedagem.

## Consequências

### Positivas

- Infraestrutura simples, operada por uma pessoa (Rafael), adequada a três clínicas.

### Negativas

- Banco, aplicação e envio de e-mail disputavam o mesmo servidor. O SMTP da VPS ficava lento à tarde, e o Postgres "já fica apertado na VPS de tarde" (Slack #arquitetura, 2020-02-11 e 2020-02-12).
- A operação era manual: limpeza de disco e de dumps antigos feita à mão quando o disco chegou a 85% (Slack #arquitetura, 2020-05-06).
- Foi substituída pela migração para a AWS (ADR-011).
