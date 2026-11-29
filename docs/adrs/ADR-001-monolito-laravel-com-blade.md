# ADR-001: Monólito Laravel com telas Blade renderizadas no servidor

- Status: Accepted
- Data: 2019-04-02
- Relações: relates to [ADR-009](ADR-009-api-rest-versionada-na-url.md)
- Evidências:
  - Commits: `c5c258b` (projeto inicial, Laravel 5.8), `92b00f0` ("remove frontend do skeleton, vamos de blade puro")
  - Arquivos: `composer.json`, `resources/views/layouts/painel.blade.php`, `public/css/painel.css`
  - Rastros: `contexto/atas/2019-04-02-kickoff-tecnico.md` (seção 2), `docs/ARQUITETURA.md` (Visão geral)

## Contexto

O MVP tinha três meses para entrar em produção em três clínicas parceiras, porque a primeira mensalidade começava a contar em julho de 2019. O time era de duas pessoas, Rafael (CTO) e Juliana (desenvolvedora). As telas do MVP eram formulários e listagens: agenda, cadastro de pacientes, marcação e relatório (ata do kickoff, seções 1 e 2).

## Opções consideradas

1. Monólito PHP com Laravel e telas renderizadas no servidor em Blade, sem front-end separado.
2. Back-end em Node com uma SPA em React.

## Decisão

Escolhida a opção 1. A ata registra três motivos:

- o time domina PHP e Laravel e já entregou projetos assim;
- o prazo de três meses não deixa espaço para aprender uma stack nova nem para manter dois projetos (API e front);
- as telas do MVP não pedem interface muito dinâmica.

A opção 2 foi descartada porque ninguém do time tinha experiência real com essa combinação e o prazo não comportava a curva de aprendizado. Rafael comentou que podia valer rever no futuro, se houvesse app ou front mais rico.

O commit `92b00f0` remove do skeleton o `package.json`, o `webpack.mix.js` e os assets de Vue e Sass: não há build de JavaScript.

## Consequências

### Positivas

- Um único projeto para desenvolver, testar e publicar, com o time trabalhando na stack que já conhecia.
- Sem build de front-end. O visual vem de um CSS simples em `public/css/painel.css` (`docs/ARQUITETURA.md`).
- Quando o app do paciente chegou, a API pôde morar no mesmo monólito (ver ADR-009).

### Negativas

- Qualquer interface mais dinâmica exige trabalho no servidor ou JavaScript avulso, sem estrutura de front-end. A própria ata deixa a revisão em aberto para quando houvesse front mais rico.
- Painel e API compartilham o mesmo deploy e a mesma base de código (`routes/web.php` e `routes/api.php` no mesmo projeto), então publicar um é publicar o outro. Isso vem da leitura do código; as fontes não discutem essa consequência.
