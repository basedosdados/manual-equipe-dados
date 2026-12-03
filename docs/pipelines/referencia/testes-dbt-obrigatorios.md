---
tipo: referencia
titulo: Testes dbt obrigatórios
---
# Testes dbt obrigatórios

## Resumo

| Campo | Valor |
|---|---|
| O que é | O conjunto mínimo de testes dbt que toda tabela publicada pela BD deve ter no `schema.yml` |
| Fonte | Testes genéricos em `tests-dbt/generic/` e no pacote `dbt_utils`, no repositório `basedosdados/pipelines` |
| Atualização | Quando um princípio de tratamento ou um teste genérico novo for aprovado |
| Dono | Equipe dados |

## Definição

Cada teste protege um dos [princípios de tratamento de dados](../../governanca/tratamento-de-dados/explicacao/principios-de-tratamento.md).
Uma tabela só é aprovada no PR com todos os testes obrigatórios que se aplicam a ela. A regra vale
para PRs novos: tabelas que já estão publicadas se adequam quando forem alteradas.

Regras para todos os testes:

- **Partição nova em tabelas grandes.** Uma tabela é grande quando é particionada ou tem tamanho
  total maior que 5 GB. O tamanho total aparece em "Detalhes" da tabela no console do BigQuery.
  Em tabelas grandes, todo teste usa `config: where:` com um dos placeholders de partição (tabela
  abaixo). Tabelas menores podem rodar os testes na tabela toda.
  Por exemplo, numa tabela que cresce a cada carga, o teste de unicidade olha só a partição nova, e
  não relê todas as cargas.
- **Custo medido.** O custo de um teste novo é medido antes de aplicá-lo.
- **Severidade `error`, sem exceção.** Um teste que falha bloqueia a publicação. Nenhum teste fica
  em `warn`: ninguém acompanha aviso de teste, então ele só gera custo de processamento. Se uma
  falha não deve bloquear a carga, o teste não deve existir; se a falha vem da fonte, o limiar é
  ajustado com a medição registrada no README do conjunto. Código sem rótulo no dicionário segue
  [Como tratar um código sem rótulo no dicionário](../../governanca/tratamento-de-dados/como-fazer/como-tratar-codigo-sem-rotulo.md).
- **Sem repetição.** Uma coluna não passa duas vezes pelo mesmo tipo de checagem (por exemplo,
  `not_null` e `not_null_proportion_multiple_columns` na mesma coluna).
- **Limiares medidos e justificados.** Os valores padrão são `at_least: 0.99` e
  `proportion_allowed_failures: 0`. Um valor mais tolerante só entra depois de medir a proporção
  real, com a medição e o motivo pelo qual é aceitável tolerar aquelas falhas registrados no
  README do conjunto. No `at_least`, o valor nunca fica abaixo de `0.90`: a coluna menos preenchida
  que isso vai para o `ignore_values`
  ([limiar do `not_null_proportion_multiple_columns`](#limiar-do-not_null_proportion_multiple_columns)).

## Schema / Parâmetros

### Testes obrigatórios

| Teste | Aplica em | Parâmetros principais | Princípio que protege |
|---|---|---|---|
| `dbt_utils.unique_combination_of_columns` | Toda tabela, com a chave única que representa a linha ([exceções](#excecoes-a-chave-unica)) | `combination_of_columns` | Nenhuma linha da fonte se perde (duplicata criada pelo tratamento é bug); [entender antes de testar](#colunas-da-chave-unica) |
| `not_null_proportion_multiple_columns` | Toda tabela | `at_least: 0.99` (o padrão do teste é `0.05`, mas estamos alterando isso para `0.99`, por isso passe o valor ao incluir o teste; mudança do padrão na issue [#2323](https://github.com/basedosdados/pipelines/issues/2323)); nunca abaixo de `0.90` ([limiar](#limiar-do-not_null_proportion_multiple_columns)); `ignore_values`: colunas com menos de `0.90` de valores preenchidos, com a medição e o motivo no README | Correção de tipo e formato: o teste valida que nenhum `safe_cast` incorreto virou nulo sem erro. Ele também captura mudança de layout na fonte, quando uma coluna é excluída |
| `relationships` ou `custom_relationships` | Toda coluna padronizada para cruzar bases (`id_municipio`, `sigla_uf`, `cnae`, `cbo`…) contra o diretório | `to`, `field`, `ignore_values`, `proportion_allowed_failures` (padrão `0`) | Padronização para cruzar bases |
| `custom_dictionary_coverage` | Toda tabela com colunas descritas no `dicionario` do conjunto | `dictionary_model`, `columns_covered_by_dictionary` | Padronização para cruzar bases: o dicionário cobre todas as chaves da tabela |

### Colunas da chave única

**Entender antes de testar.** A chave única vem do que cada linha representa e só depois é testada
nos dados. Não se testam combinações até achar uma que passe. Se a chave que faz sentido não passa,
isso é o problema a investigar.

- **Evitar:** testar combinações de colunas até o teste passar.
- **Fazer:** numa tabela em que cada linha é um sócio de uma empresa numa data de referência, a chave
  é empresa, sócio e data. Se ela repetir, investigar por quê.

**Só identificadores.** O `combination_of_columns` só tem colunas que identificam a unidade da
informação: códigos, ids e o período de referência. Coluna de valor (valor, quantidade, medida),
descrição e texto livre nunca entram: são características de um item, e dois itens diferentes podem
ter o mesmo valor. Se os identificadores não bastam, a tabela cai em uma das
[exceções](#excecoes-a-chave-unica) abaixo, e isso fica documentado no README. Não se completa a
chave com valores para o teste passar.

- **Evitar:** em `bens_candidato`, pôr `descricao_item` e `valor_item` na chave. Dois imóveis iguais
  do mesmo candidato são dois bens, e o teste reprovaria.
- **Fazer:** usar o número de ordem do bem na declaração, que é o que o identifica.

### Exceções à chave única

- **Tabela sem chave única** (por exemplo, `br_me_rais.microdados_vinculos`): não leva o teste, e a
  ausência de chave fica documentada no README do conjunto e na descrição da tabela.
- **Duplicatas ou chaves nulas que vêm da fonte** (linhas repetidas, códigos faltantes preenchidos
  com nulo): use `custom_unique_combinations_of_columns`, com `combination_of_columns` e um
  `proportion_allowed_failures` baixo, medido na fonte. Documente a tolerância no README. Se as
  linhas são [cópias exatas que podem ser descartadas](../../governanca/tratamento-de-dados/referencia/praticas-de-tratamento.md#copias-exatas-da-fonte),
  a tabela leva o `unique_combination_of_columns`, sem tolerância.

> **Atenção:** o `custom_unique_combinations_of_columns` hoje calcula a proporção **por grupo
> repetido** (linhas de um mesmo valor de chave ÷ total de linhas), não pela soma de todas as
> duplicatas, e por isso falha menos do que deveria. A correção está na issue
> [#2324](https://github.com/basedosdados/pipelines/issues/2324). Até lá, o teste pode ser usado
> quando necessário, com um `proportion_allowed_failures` bem baixo (o padrão de `0.05` é alto
> demais).

### Limiar do `not_null_proportion_multiple_columns`

O `at_least` existe para validar que as colunas estão bem preenchidas, ou seja, que o tratamento
não perdeu valores: um `safe_cast` que virou nulo, uma coluna que mudou de nome na fonte, um
cruzamento que não casou. Um limiar baixo não testa nada: com `at_least: 0.05`, uma coluna com 95%
de nulos passa.

O padrão é `0.99`. Se uma coluna tem mais nulos que isso, meça a proporção de valores preenchidos
(nulos, total e proporção, na partição mais recente) e siga a tabela:

| Proporção de valores preenchidos na coluna | O que fazer |
|---|---|
| `0.90` ou mais | Baixe o `at_least` até o nível da coluna, nunca abaixo de `0.90`, e registre a medição e o motivo no README do conjunto |
| Abaixo de `0.90` | Mantenha o `at_least` e ponha a coluna no `ignore_values`, com a medição e o motivo no README. Por exemplo, `id_municipio` em eleição geral, que não tem município |

O `at_least` vale para todas as colunas fora do `ignore_values`: baixá-lo afrouxa o teste da tabela
inteira. As colunas da chave nunca vão para o `ignore_values`.

### Testes recomendados (não obrigatórios)

| Teste | Quando usar | Parâmetros principais | Princípio que protege |
|---|---|---|---|
| `custom_row_count_variation` | Tabelas com série temporal e volume estável entre cargas | `history` (a tabela publicada em `basedosdados`), `min_annual_change`, `max_annual_change`, `min_monthly_change`, `max_monthly_change`, `granularity` (`month` ou `year`) | Nenhuma linha da fonte se perde |
| `is_row_count_increasing` | Tabelas em que cada carga acumula a anterior (retratos da fonte, como o CNPJ) | `column_name` (a coluna de data da carga) | Nenhuma linha da fonte se perde |

### Placeholders de partição (`config: where:`)

São o filtro padrão dos testes, definidos em `macros/custom_get_where_subquery.sql`. A tabela traz
os principais; a lista completa, com os placeholders específicos de alguns conjuntos, está no macro.

| Placeholder | Filtra por |
|---|---|
| `__most_recent_year__` | O maior `ano` da tabela |
| `__most_recent_year_month__` | O maior par `ano` e `mes` |
| `__most_recent_date__` | O maior valor da coluna `data` |
| `__most_recent_date_cnpj__` | A maior `data_referencia` (tabelas do `br_rf_cnpj`) |

Não use `where` escrito à mão. Se a tabela é particionada por outra coluna (por exemplo,
`data_extracao`), crie um placeholder novo no macro, no mesmo padrão dos existentes.

### Fora do dbt

| Checagem | Onde | Princípio que protege |
|---|---|---|
| `check_rows_written`: linhas lidas da fonte contra linhas gravadas, antes do upload | `pipelines/utils/data_tests/rows.py`. Não roda sozinha: toda pipeline deve chamá-la no `extract_and_load`, e a maioria ainda não chama (10 de 147 conjuntos em novembro de 2026) | Nenhuma linha da fonte se perde |
| Cobertura temporal da tabela contra a da fonte | Metadados, no painel do Metabase ([dashboard Central da Equipe Dados](../../observabilidade/explicacao/dashboard-central-equipe-dados.md)) | Cobertura temporal igual à da fonte original |

### Ainda sem teste

| Princípio | Situação |
|---|---|
| Cobertura temporal igual à da fonte original: buracos no meio da série | O teste genérico `custom_uf_month_completeness` já existe e acusa UF faltando ou incompleta num mês, em tabelas mensais com as 27 UFs. A aplicação nos 10 principais conjuntos está na issue [#2322](https://github.com/basedosdados/pipelines/issues/2322). Para as outras tabelas, ainda não há teste |
| Nenhuma mudança em silêncio e histórico consistente | Verificados na revisão de PR, com a decisão registrada no README do conjunto |

## Exemplo

```yaml
models:
  - name: br_exemplo__microdados
    tests:
      - dbt_utils.unique_combination_of_columns:
          combination_of_columns: [ano, mes, id_municipio, id_estabelecimento]
          config:
            where: __most_recent_year_month__
      - not_null_proportion_multiple_columns:
          at_least: 0.99
          ignore_values: [complemento]
          config:
            where: __most_recent_year_month__
      - custom_dictionary_coverage:
          dictionary_model: ref('br_exemplo__dicionario')
          columns_covered_by_dictionary: [tipo_estabelecimento]
          config:
            where: __most_recent_year_month__
    columns:
      - name: id_municipio
        tests:
          - relationships:
              to: ref('br_bd_diretorios_brasil__municipio')
              field: id_municipio
              config:
                where: __most_recent_year_month__
```

O exemplo é de uma tabela grande (particionada ou com mais de 5 GB). Numa tabela menor, os blocos
`config: where:` podem sair.

## Ver também

- [Princípios de tratamento de dados](../../governanca/tratamento-de-dados/explicacao/principios-de-tratamento.md)
  — o porquê de cada teste.
- [Práticas de tratamento](../../governanca/tratamento-de-dados/referencia/praticas-de-tratamento.md) — as
  regras de engenharia que estes testes aplicam.
- [Regras de negócio do preenchimento de metadados](../../governanca/qualidade/referencia/regras-metadados.md) — as checagens de
  metadados antes da publicação.
