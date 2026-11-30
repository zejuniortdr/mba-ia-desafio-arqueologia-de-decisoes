# Arqueologia de Decisões: Horalis

Reconstrução das decisões arquiteturais da Horalis (2019 a 2025) e do retrato da arquitetura de hoje, a partir de três fontes: o código, o histórico do git e os rastros que sobraram (atas, e-mails, Slack, `docs/ARQUITETURA.md` e o postmortem de 2022). Tudo foi produzido com IA, e cada afirmação foi conferida contra as fontes antes de entrar.

O enunciado original do desafio está no repositório base: [devfullcycle/mba-ia-desafio-arqueologia-de-decisoes](https://github.com/devfullcycle/mba-ia-desafio-arqueologia-de-decisoes).

## Como navegar a entrega

| Parte | Onde está | O que tem |
|-------|-----------|-----------|
| Índice das decisões | [docs/adrs/README.md](docs/adrs/README.md) | Linha do tempo das 15 ADRs, grafo Mermaid das relações e os 14 candidatos que não viraram ADR, com a regra dos 3 Es |
| ADRs | [docs/adrs/](docs/adrs/) (`ADR-001` a `ADR-015`) | Uma decisão por arquivo, em MADR, com status, data, relações, evidências (commits, arquivos e rastros), Needs Input e divergências |
| Mapeamento | [docs/adrs/_mapeamento.md](docs/adrs/_mapeamento.md) | Rascunho de trabalho com todos os candidatos avaliados |
| HLD | [docs/HLD.md](docs/HLD.md) | A Horalis no HEAD: objetivo, arquitetura, componentes, fluxos, dados, interfaces, escalabilidade, segurança, observabilidade e riscos |
| C4 | [docs/c4/](docs/c4/) (`horalis-c1.puml`, `horalis-c2.puml`, `horalis-c3.puml`) | Contexto, containers e componentes da aplicação, em C4-PlantUML |

**Ordem de leitura sugerida:**

1. este README;
2. o [índice das ADRs](docs/adrs/README.md), pela linha do tempo e pelo grafo;
3. as ADRs na ordem numérica. As Superseded contam a história; as Accepted descrevem o que vale hoje;
4. o [HLD](docs/HLD.md), que é o retrato atual e linka as ADRs vigentes;
5. os diagramas C4, de C1 a C3, que mostram o mesmo sistema do HLD.

Para compilar os diagramas:

```
java -jar plantuml.jar -checkonly "docs/c4/*.puml"
```

## Ferramentas de IA e o papel de cada uma

| Ferramenta | Papel |
|------------|-------|
| **Claude Code** (modelo Claude Opus 5.5), no VS Code | Agente principal. Leu os rastros, rodou `git log`, `git show` e `rg` no histórico e no código, subiu o ambiente com Docker para conferir o comportamento, escreveu o mapeamento, as ADRs, o índice, o HLD e o C4, e rodou as checagens |
| **Plugins do professor** ([devfullcycle/claude-mkt-place](https://github.com/devfullcycle/claude-mkt-place)): `adrs-management` e `diagrams-generator` | Não foram instalados. Os prompts deles (`adr-analyzer`, `adr-generator`, `adr-linker`, `c4-diagram-generator`) foram lidos e adaptados. Deles vieram o filtro de "red flags", a regra dos 3 Es, o MADR e a detecção de supersedes |
| **Script de verificação** (Python stdlib, escrito pela IA, fora do repositório) | Repete os comandos do fluxo do avaliador e marca cada critério como OK ou FALHA. Ficou fora do repo porque o enunciado limita o que pode mudar. A saída dele foi usada como evidência em cada etapa |

PlantUML 1.2026.10 (release oficial) e Docker Compose foram usados para checagem. Não são ferramentas de IA.

## Como o trabalho foi organizado

O trabalho seguiu uma regra fixa: **o histórico prova o que mudou e quando; só os rastros dizem por quê.** Quando nenhuma fonte dava o porquê, a resposta virou Needs Input, mesmo quando a IA tinha um palpite plausível.

1. **Contrato do enunciado.** Antes de tudo, a IA listou cada critério de aceite com a linha do enunciado de onde ele saiu, e eu decidi as ambiguidades, uma por vez:
   - seguir o enunciado à risca: nada de Makefile, CI ou testes, porque qualquer arquivo fora de `docs/adrs/`, `docs/HLD.md`, `docs/c4/` e `README.md` reprova a entrega;
   - texto em pt-BR, com status e Needs Input literais em inglês;
   - plugins lidos e adaptados, não instalados.
2. **Script de verificação primeiro.** O script foi escrito e rodado contra o repositório vazio. Tudo falhou, menos R2 e R3. Esse foi o "RED".
3. **Rastros.** Comecei pelo `contexto/LEIA-ME.md`, como o enunciado pede. Depois li inteiros as duas atas, o e-mail da DPO, os dois canais do Slack, o `docs/ARQUITETURA.md` e o postmortem.
4. **Histórico.** Li o `git log --reverse` com os 163 commits. Os commits não têm corpo de mensagem, e isso confirmou que o porquê só existe nos rastros. Rodei `git show --name-status` nos commits-chave, para citar só caminhos que existiram.
5. **Código no HEAD e ambiente rodando.** Subi a stack com `docker compose up`, com a porta verificada antes. Conferi os 7 containers, o `route:list`, o `schedule:list`, o login no painel com a sessão no Redis, um ciclo de lembrete pelo worker e o schema único no Postgres. Depois `docker compose down` e o `.env` removido.
6. **Mapeamento.** Montei a tabela de candidatos com a data, as fontes, os 3 Es, o status, as relações e as lacunas de cada um. **Aprovei o mapeamento antes de qualquer ADR ser escrita.**
7. **ADRs** (um commit por ADR), depois o **índice**, o **HLD** e o **C4**. Cada etapa ficou numa branch empilhada com seu PR, e o script de verificação rodou ao fim de cada uma.
8. **Checagem de mutação.** Para cada regra importante, quebrei a entrega de propósito e confirmei que o script falha: um hash inexistente, um `superseded by` removido, uma data fora das fontes, uma seta a mais ou a menos no Mermaid e um erro de sintaxe no PlantUML.

## Prompts que escrevi ou adaptei

**1. Prompt de abertura da sessão** (trecho). Ele define o papel e obriga uma entrevista antes de qualquer artefato:

```text
Leia o documento inteiro e o código que já existe no repositório antes de responder.
- Monte uma lista de cada item que será avaliado, cada garantia exigida e cada passo
  do fluxo do avaliador, citando o trecho do enunciado de onde saiu. Nada pode ficar
  sem dono no plano.
- Pergunte, uma pergunta por vez, sobre tudo que for ambíguo. Não preencha lacunas por
  inferência. Toda pergunta traz as opções concretas, o custo de cada uma e qual você
  recomenda.
- Deve seguir a risca o docs/enunciado.md.
```

**2. Geração de ADR**, adaptada do `adr-generator` do professor. O original traduz os status e o `[NEEDS INPUT]` quando o idioma é português, usa a data em DD-MM-AAAA e não cita commits. A versão adaptada corrige esses três pontos:

```text
Escreva UMA ADR em MADR, em pt-BR, para a decisão <N> do docs/adrs/_mapeamento.md.
Cabeçalho, exatamente nesta forma:
  - Status: Proposed|Accepted|Rejected|Deprecated|Superseded   (em inglês, sem traduzir)
  - Data: AAAA-MM-DD   (data de um commit ou rastro citado abaixo; nunca estimada)
  - Relações: supersedes|superseded by|amends|amended by|depends on|relates to [ADR-NNN](arquivo.md)
  - Evidências: Commits (hash curto, conferido com git cat-file -e), Arquivos (só caminhos
    que aparecem em git log main -- <caminho>), Rastros (arquivo e data da mensagem)
Seções: Contexto, Opções consideradas, Decisão, Consequências (### Positivas, ### Negativas),
e só quando houver: Divergência entre fontes, Needs Input.
Regras:
- Todo motivo, alternativa e consequência vem de uma fonte citada. Se a fonte não responde,
  escreva "Needs Input:" e diga o que falta saber. Não preencha com o que soa razoável.
- Se duas fontes discordam do motivo, registre as duas, diga qual adotou e por quê
  (proximidade da decisão, quem escreveu, se o código confirma).
- Nada de opinião sobre a decisão nem recomendação nova: risco vai para o HLD.
- Não ponha entre crases nada que não seja caminho real do repo (pacote, imagem, rota).
```

**3. C4 sem FDD**, adaptado do `c4-diagram-generator`. Ele parte de um FDD, que este repositório não tem. No lugar do FDD, entreguei o HLD já conferido e o `docker-compose.yml`:

```text
Gere C1, C2 e C3 em C4-PlantUML (!include <C4/C4_Context>, <C4/C4_Container>,
<C4/C4_Component>) a partir de docs/HLD.md e do docker-compose.yml do HEAD, que
substituem o FDD. Retrate só o que existe hoje: nada de schema por clínica, VPS, SMTP,
MinIO ou Meilisearch. C2: um Container por serviço do compose e TODA Rel com 4
argumentos (o 4º é a tecnologia ou o protocolo). C3: componentes da aplicação Laravel
com nomes de classe reais. Depois rode java -jar plantuml.jar -checkonly "docs/c4/*.puml".
```

## Erros da IA que eu peguei

| # | O que a IA fez | Evidência que denunciou | Correção |
|---|----------------|-------------------------|----------|
| 1 | Concluiu que as notas clínicas não eram criptografadas: procurou o cast só em `Paciente`, que tem apenas `'cpf' => 'encrypted'` | `app/Models/Agendamento.php` tem `'notas_clinicas' => 'encrypted'`, desde `1be1d22`. A ata de 2022-05-20 cita os dois campos | A conclusão foi descartada antes de entrar em qualquer documento. A ADR-013 e o HLD citam os dois models |
| 2 | Ia descrever o S3 local do dev como MinIO, repetindo o Slack de 2021-08-10 ("minio no compose") | O `docker-compose.yml` do HEAD usa `adobe/s3mock:4.7.0` (o MinIO foi trocado em `23ac85a`, 2025-07-08) | O HLD e o C2 descrevem o s3mock. A ADR-012 registra a divergência e diz que adotou o compose do HEAD |
| 3 | Pôs entre crases nomes de pacote, imagem e rota (tymon/jwt-auth, minio/minio, /api/v1) nas ADRs. O avaliador trata isso como caminho e roda `git log main -- <caminho>`, que volta vazio | O script de verificação: `A5 caminhos existem na historia -- ADR-010:tymon/jwt-auth, ADR-012:minio/minio` | As crases ficaram só para caminhos reais, e o prompt de ADR ganhou essa regra |
| 4 | O próprio script de verificação tinha dois bugs. Comparava os links de relação em minúsculas, então "supersede nas duas pontas" passava sem checar nada. E não reconhecia a seta pontilhada `-.->` do Mermaid | `A9 links de relacao validos -- ADR-001->adr-009-...`; `I2 ... so meta=[['001','009'],['006','007']]` com as setas presentes no arquivo | As regex foram corrigidas, e confirmei com mutação: remover o `superseded by` da ADR-003 agora faz o script falhar |
| 5 | Gerou no C2 uma relação sem tecnologia: `Rel(paciente, app_movel, "Marca e acompanha consultas")` | `C3 toda relacao do C2 tem tecnologia -- [Rel(paciente, app_movel, ...)]`, contra a exigência do enunciado para o C2 | Acrescentei o 4º argumento |
| 6 | Tratava o `docs/enunciado.md` local como parte do repositório. Ele está *untracked* e, se fosse commitado, reprovaria o critério de "nada mudou fora das áreas permitidas" | `git status` mostrava `?? docs/enunciado.md`; o `git diff --stat` do base listaria o arquivo | Nunca entrou no stage, e este README linka o enunciado no repositório original |

Mais dois momentos em que o palpite plausível da IA virou Needs Input:

- **ADR-011, a AWS:** a IA sugeriu como motivo a frase de 2020 sobre o SQS ("se um dia a gente for pra lá") e o aperto da VPS. Nenhuma fonte liga isso à migração, então os dois aparecem só como indícios não adotados.
- **ADR-002, o PostgreSQL:** a hipótese de que o suporte a schemas pesou na escolha ficou como pergunta em aberto, não como motivo.

## Verificação final

Os comandos do fluxo do avaliador foram rodados na branch final:

- `git merge-base --is-ancestor 683762f main`;
- o `git diff --stat` restrito às áreas permitidas, que precisa voltar vazio;
- `git cat-file -e` em cada hash citado nas ADRs;
- `git log main --oneline -- <caminho>` em cada caminho citado;
- o `plantuml -checkonly`.

Resultado na `main` (`8b3d12a`): `merge-base` com código 0, `git diff --stat` vazio, nenhum hash ou caminho citado ausente e `-checkonly` com código 0 nos três diagramas. O grafo Mermaid do índice foi conferido renderizado no GitHub.
