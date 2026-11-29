# ADR-010: Autenticação da API com Laravel Sanctum, com token opaco por dispositivo

- Status: Accepted
- Data: 2021-02-17
- Relações: depends on [ADR-009](ADR-009-api-rest-versionada-na-url.md)
- Evidências:
  - Commits: `4381c6b` (instala Sanctum), `e75f608` (login do paciente por token), `9356b12` (tenant identificado pelo dono do token)
  - Arquivos: `config/sanctum.php`, `app/Http/Controllers/Api/V1/AuthController.php`, `database/migrations/2019_12_14_000001_create_personal_access_tokens_table.php`, `app/Models/Paciente.php`
  - Rastros: `contexto/slack/arquitetura.md` (2021-02-17 e 2021-02-18)

## Contexto

A API do app do paciente (ADR-009) precisava de autenticação. Um requisito apareceu na discussão: poder revogar o acesso quando "paciente perde o celular, clínica bloqueia o paciente" (Juliana, Slack #arquitetura, 2021-02-17).

## Opções consideradas

1. JWT com tymon/jwt-auth, que a Beatriz já usava no emprego anterior.
2. Laravel Sanctum, com token opaco guardado no banco.

## Decisão

Escolhida a opção 2, com um token por dispositivo (Slack #arquitetura, 2021-02-17):

- **JWT:** Juliana apontou que o JWT stateless é difícil de revogar. As saídas propostas (blacklist no cache ou token curto com refresh) foram descartadas por Rafael: "aí a gente reinventa sessão em cima de jwt".
- **Sanctum:** "token opaco guardado no banco, revogar é apagar a linha" (Rafael). Beatriz acrescentou que "é oficial do laravel, menos uma dependência de terceiro".

No HEAD, o paciente faz login em POST /api/v1/auth/token, e o token é criado com o nome do dispositivo (`createToken($dados['dispositivo'] ?? 'app')`). As rotas protegidas usam `auth:sanctum`.

## Consequências

### Positivas

- Revogar o acesso é apagar uma linha de `personal_access_tokens`.
- Dependência oficial do framework, sem biblioteca de terceiros.
- O tenant da requisição é identificado pelo dono do token (`9356b12`).

### Negativas

- Cada requisição autenticada consulta o banco para validar o token. Esse é o comportamento do Sanctum com token opaco; as fontes não discutem esse custo.
- Em 2021, a tabela de tokens ficava no schema de cada clínica, e o app precisava mandar o slug da clínica no login e no header `X-Clinica` (Slack #arquitetura, 2021-02-18). Com a ADR-014, a tabela foi para o schema único e esse header deixou de existir (`9356b12`).
- No HEAD, `config/sanctum.php` tem `'expiration' => null`, ou seja, tokens sem expiração por padrão. A coluna `expires_at` existe desde `database/migrations/2023_07_11_140500_add_expires_at_to_personal_access_tokens_table.php`, mas as fontes não dizem se foi decidido usá-la. O risco está no HLD.
