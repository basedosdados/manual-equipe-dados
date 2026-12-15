---
tipo: como-fazer
titulo: Como abrir um pull request no repositório pipelines
---
# Abrir um pull request no repositório `pipelines`

> Esta página cobre apenas as **labels específicas de pull requests**. Convenções de título, descrição, revisão e merge serão documentadas em iterações futuras.

## Labels `[PR]`

Pull requests em [`basedosdados/pipelines`](https://github.com/basedosdados/pipelines) usam um conjunto de labels com prefixo `[PR]` na descrição. Elas não devem ser aplicadas a issues — servem como **gatilhos de CI** ou **marcadores de fluxo** específicos de PRs.

| Label | Função | Quando aplicar |
|---|---|---|
| `check-metadata` | Dispara validação de metadados entre BigQuery e API de produção. Roda também, automaticamente, em qualquer PR com a label `table-approve` | PRs que alteram colunas, descrições, tipos ou metadados expostos na API |
| `deploy-flow` | Dispara deploy dos flows alterados no work pool `basedosdados-dev` (Prefect 3 staging) | PRs que modificam flows e precisam ser testados em staging antes do merge |
| `table-approve` | Dispara `Table.approve()` no merge, promovendo a tabela de staging para produção. Além disso, exige que `test-dev-model` e `check-metadata` passem antes do merge (gate `table-approve-checks`), mesmo sem as labels próprias | PRs cujo merge deve publicar/atualizar tabelas no projeto `basedosdados` |
| `test-dev-model` | Roda testes DBT nos models modificados em `basedosdados-dev`. Roda também, automaticamente, em qualquer PR com a label `table-approve` | PRs que tocam em `models/` e querem validar com dados reais antes do merge |
| `conflict` | Marcador de PR com conflito de merge a resolver | Aplicada (geralmente automaticamente) quando o PR diverge da base |
| `hacktoberfest-accepted` | Marca PRs aprovados na Hacktoberfest | Apenas durante a campanha anual da Hacktoberfest |

## Notas

- As labels `check-metadata`, `deploy-flow`, `table-approve` e `test-dev-model` são **gatilhos** — aplicá-las dispara workflows que custam tempo de CI e podem afetar ambientes (`basedosdados-dev`, `basedosdados`). Aplique apenas quando o PR estiver pronto para o efeito correspondente.
- `conflict` é tipicamente gerenciada por automação. Se aplicada manualmente, sirva como sinal para o autor resolver o rebase/merge antes de seguir a revisão.
- Labels de **tipo de issue** (`bug`, `databug`, `data`, `update`, `feat`, `chore`, `documentation`) **não se aplicam a PRs** — a relação entre PR e issue é feita pelo texto da descrição (`closes #123`).
- Aplicou `test-dev-model`/`check-metadata` sem querer e a CI falhou? Tirar a label sozinha não resolve: a CI do GitHub não reavalia PRs quando uma label é **removida**, só quando é adicionada ou quando há um novo commit. Pra destravar, depois de remover a label, dê push de um commit novo (mesmo vazio) ou feche e reabra o PR.

Para o vocabulário e regras aplicáveis a issues, ver [Abrir uma issue](../../gestao/como-fazer/abrir-issue.md).
