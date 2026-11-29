# ADR-013: Criptografia de campo para CPF e notas clínicas, com hash para a busca por CPF

- Status: Accepted
- Data: 2022-05-04
- Evidências:
  - Commits: `1be1d22` (criptografia de CPF e notas clínicas), `98ff77d` (busca de paciente por CPF com hash), `1896d92` (comando para criptografar dados existentes), `0b019de` (testes)
  - Arquivos: `app/Models/Paciente.php`, `app/Models/Agendamento.php`, `app/Criptografia/HashCpf.php`, `app/Console/Commands/CriptografarDadosPacientes.php`, `database/migrations/2022_05_12_110000_add_cpf_hash_to_pacientes_table.php`
  - Rastros: `contexto/emails/2022-05-03-dpo-criptografia.md`, `contexto/atas/2022-05-20-reuniao-tenancy.md` (Condição para a migração)

## Contexto

Depois do incidente de 2022-04-12, o time avaliava deixar o schema por clínica (ADR-003) e guardar os dados de todas as clínicas juntos. Consultada, a DPO Paula Mendes respondeu por escrito em 2022-05-03. A unificação não é proibida pela LGPD, mas "muda o nível de proteção que hoje vem 'de graça' pela separação". A criptografia de disco do RDS "não basta": protege contra alguém levar o disco ou um backup, mas não contra consultas, nem contra uma consulta mal escrita que traga registros de outra clínica.

## Opções consideradas

1. Confiar só na criptografia em repouso do banco gerenciado, já ativa no RDS.
2. Criptografar na aplicação, campo a campo, o CPF e as notas clínicas, com um hash com chave do CPF para a busca.

## Decisão

Escolhida a opção 2. Rafael respondeu à DPO em 2022-05-04: "Vamos fazer a criptografia de CPF e notas clínicas antes de qualquer unificação, com o hash para a busca por CPF do jeito que você descreveu". A opção 1 foi descartada pelos motivos do e-mail da DPO, itens 1 e 2.

O que está implementado:

- **Casts:** `'cpf' => 'encrypted'` em `app/Models/Paciente.php` e `'notas_clinicas' => 'encrypted'` em `app/Models/Agendamento.php`.
- **Hash para a busca:** `cpf_hash` com HMAC-SHA256 (`hash_hmac('sha256', ...)` em `app/Criptografia/HashCpf.php`), com chave própria (`CPF_HASH_KEY`) separada do banco, como a DPO pediu no item 3.
- **Dados existentes:** convertidos pelo comando de `1896d92`.

A DPO recomendou, e a ata de 2022-05-20 confirma, que a unificação dos schemas só começasse depois disso em produção (ADR-014).

## Consequências

### Positivas

- Quem olhar a tabela diretamente vê texto cifrado no CPF e nas notas clínicas; só a aplicação, com a chave, lê.
- A busca por CPF continua funcionando pelo `cpf_hash`, sem expor o número.
- Viabilizou a unificação dos dados das clínicas (ADR-014) com o aval da DPO.

### Negativas

- CPF e notas clínicas não podem mais ser filtrados nem ordenados por SQL; a busca por CPF exige o hash exato.
- Duas chaves para guardar e proteger fora do banco: a `APP_KEY` dos casts e a `CPF_HASH_KEY`. Perder a `APP_KEY` torna os dados ilegíveis.
- Exigiu converter os dados existentes em todos os schemas antes da unificação (ata de 2022-05-20).
