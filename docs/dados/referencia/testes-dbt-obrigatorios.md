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

Cada teste protege um dos [princípios de tratamento de dados](../explicacao/principios-de-tratamento.md).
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
  [Como tratar um código sem rótulo no dicionário](../como-fazer/tratar-codigo-sem-rotulo.md).
- **Sem repetição.** Uma coluna não passa duas vezes pelo mesmo tipo de checagem. Por exemplo, a
  coluna que tem `not_null` entra no `ignore_values` do `not_null_proportion_multiple_columns`.
- **Tolerâncias medidas e justificadas.** O padrão é `proportion_allowed_failures: 0`. Um valor
  mais tolerante só entra depois de medir a proporção real, com a medição e o motivo pelo qual é
  aceitável tolerar aquelas falhas registrados no README do conjunto. O `at_least` do
  `not_null_proportion_multiple_columns` não segue esta regra
  ([preenchimento das colunas](#preenchimento-das-colunas)).

## Schema / Parâmetros

### Testes obrigatórios

| Teste | Aplica em | Parâmetros principais | Princípio que protege |
|---|---|---|---|
| `dbt_utils.unique_combination_of_columns` | Toda tabela, com a chave única que representa a linha ([exceções](#excecoes-a-chave-unica)) | `combination_of_columns` | Nenhuma linha da fonte se perde (duplicata criada pelo tratamento é bug); [entender antes de testar](#colunas-da-chave-unica) |
| `not_null` | Colunas da chave única, colunas de partição e colunas centrais da tabela ([preenchimento das colunas](#preenchimento-das-colunas)) | — | Correção de tipo e formato: a chave, a partição e o dado central chegam 100% preenchidos |
| `not_null_proportion_multiple_columns` | Toda tabela, com todas as colunas que não têm `not_null` ([preenchimento das colunas](#preenchimento-das-colunas)) | `at_least` baixo (o padrão do teste, `0.05`, serve); `ignore_values`: as colunas que têm `not_null` e, por enquanto, as colunas 100% nulas na partição testada, com o motivo no README | Correção de tipo e formato: nenhuma coluna chega inteira vazia por um `safe_cast` que falhou em todas as linhas, uma coluna que mudou de nome ou saiu da fonte, ou um cruzamento com diretório que não casou |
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
  linhas são [cópias exatas que podem ser descartadas](praticas-de-tratamento.md#copias-exatas-da-fonte),
  a tabela leva o `unique_combination_of_columns`, sem tolerância.

> **Atenção:** o `custom_unique_combinations_of_columns` hoje calcula a proporção **por grupo
> repetido** (linhas de um mesmo valor de chave ÷ total de linhas), não pela soma de todas as
> duplicatas, e por isso falha menos do que deveria. A correção está na issue
> [#2324](https://github.com/basedosdados/pipelines/issues/2324). Até lá, o teste pode ser usado
> quando necessário, com um `proportion_allowed_failures` bem baixo (o padrão de `0.05` é alto
> demais).

### Preenchimento das colunas

Dois testes conferem o preenchimento, cada um com uma função (o porquê está no
[ADR-0004](../adr/0004-teste-de-preenchimento-so-procura-coluna-vazia.md)):

| Teste | Em quais colunas | O que verifica |
|---|---|---|
| `not_null` | Colunas da chave única, colunas de partição e colunas centrais da tabela | Que a coluna está 100% preenchida |
| `not_null_proportion_multiple_columns` | Todas as outras | Apenas que nenhuma coluna está inteira vazia |

A chave precisa do `not_null` porque o `unique_combination_of_columns` agrupa os nulos juntos:
uma chave com nulo passa no teste de unicidade. A coluna de partição também tem `not_null`, mesmo
quando não faz parte da chave: uma linha com partição nula fica fora de todo teste com `where`. Na coluna de partição, o `not_null` fica **sem
`where`**: o placeholder vira `ano = <ano mais recente>`, que já exclui as linhas com `ano` nulo, e
o teste com ele nunca falharia. Sem o `where`, a consulta `ano is null` lê só a partição de nulos.
Pelo mesmo motivo, o `not_null` de `mes` usa `__most_recent_year__`, e não
`__most_recent_year_month__`.

**Coluna central** é a medida de que quem usa a tabela precisa para tirar informação dela. Por
exemplo:

- `ideb` em `br_inep_ideb`;
- `sigla_partido` em `br_tse_filiacao_partidaria.microdados`;
- `valor_item` em `br_tse_eleicoes.bens_candidato`.

Se uma coluna que parecia central pode vir nula da fonte, ela perde o `not_null` e volta ao
`not_null_proportion_multiple_columns`. O README do conjunto registra que a coluna pode vir nula e
por quê.

- **O `not_null_proportion_multiple_columns` não mede o preenchimento esperado da coluna.** Muitas
  colunas mudam a proporção de nulos ao longo do tempo, junto com a fonte, e um limiar alto falha
  sem que haja erro. O teste só procura coluna vazia, que é o sinal de um `safe_cast` que falhou em
  todas as linhas, de uma coluna que mudou de nome ou saiu da fonte, ou de um cruzamento com
  diretório que não casou.
- **Por isso o `at_least` pode ser bem baixo.** O padrão do teste, `0.05`, serve. Se uma coluna tem
  menos que isso de valores preenchidos na partição testada, baixe o `at_least` até ela passar: a
  mensagem de falha do teste sugere o maior valor que faz a coluna passar, arredondado para baixo. O valor não precisa de medição nem de justificativa no README, porque não mede
  qualidade.
- **O `at_least` é sempre maior que `0`.** Com `at_least: 0`, nenhuma coluna falha, nem a que está
  inteira vazia: o teste fica desligado.
- **Todas as colunas entram no teste**: uma coluna inteira nula não faz sentido numa tabela. As
  colunas que têm `not_null` vão para o `ignore_values`, para não repetir a checagem.
- **Por enquanto, a coluna 100% nula na partição testada vai para o `ignore_values`**, com o motivo
  no README. Por exemplo, uma coluna que a fonte só preencheu até 2015 fica vazia no ano mais
  recente, e uma coluna que a fonte só preenche depois de consolidar o dado fica vazia em todo
  período novo. Ela volta ao teste quando ele aceitar uma cobertura temporal (abaixo).
- **Quando um teste de preenchimento falha**, siga
  [Como tratar uma inconsistência no dado](../como-fazer/tratar-inconsistencia-no-dado.md). Se a
  coluna esvaziou ou a coluna central passou a vir nula na fonte, ajuste o `schema.yml` como acima e
  registre no README. Uma falha de teste em produção pausa o flow automaticamente; depois do ajuste,
  reative-o como em [gestão de schedules do Prefect](prefect-gestao-de-schedules.md).

### Revisão do `not_null_proportion_multiple_columns`

O teste já pode ser usado como descrito acima, mas vai ser reformulado ([#2412](https://github.com/basedosdados/pipelines/issues/2412)):

- **Só coluna vazia:** o `at_least` sai, e o teste passa a falhar apenas quando a coluna não tem
  nenhum valor preenchido. Até lá, vale o "baixe até passar".
- **Custo:** hoje ele conta os nulos de todas as colunas da tabela, ou da partição do `where`, a cada
  execução. Vamos procurar um jeito de gastar menos processamento no BigQuery.
- **Cobertura temporal:** o teste vai aceitar o período em que a coluna deve estar preenchida, para
  que uma coluna que só existe em parte da série não precise ir para o `ignore_values`.
- **Colunas 100% preenchidas numa consulta só:** hoje cada coluna da chave e cada coluna central tem
  um `not_null` próprio, e cada um é uma consulta. O teste vai poder receber a lista dessas colunas e
  conferi-las juntas.
- **Nome:** o teste vai se chamar `custom_no_empty_columns`, que deixa claro que só verifica que
  nenhuma coluna está inteira vazia.

As tabelas já publicadas não passam por varredura: o `schema.yml` é ajustado quando o teste quebrar
ou quando o conjunto for alterado.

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
| Cobertura temporal da tabela contra a da fonte | Metadados, no painel do Metabase ([dashboard Central da Equipe Dados](../../gestao/explicacao/dashboard-central-equipe-dados.md)) | Cobertura temporal igual à da fonte original |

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
          at_least: 0.05
          ignore_values: [ano, mes, id_municipio, id_estabelecimento, valor]
          config:
            where: __most_recent_year_month__
      - custom_dictionary_coverage:
          dictionary_model: ref('br_exemplo__dicionario')
          columns_covered_by_dictionary: [tipo_estabelecimento]
          config:
            where: __most_recent_year_month__
    columns:
      - name: ano
        tests:
          - not_null  # coluna de partição: sem where
      - name: mes
        tests:
          - not_null:
              config:
                where: __most_recent_year__
      - name: id_municipio
        tests:
          - not_null:
              config:
                where: __most_recent_year_month__
          - relationships:
              to: ref('br_bd_diretorios_brasil__municipio')
              field: id_municipio
              config:
                where: __most_recent_year_month__
      - name: id_estabelecimento
        tests:
          - not_null:
              config:
                where: __most_recent_year_month__
      - name: valor
        tests:
          - not_null:
              config:
                where: __most_recent_year_month__
```

As colunas da chave (`ano`, `mes`, `id_municipio`, `id_estabelecimento`) e a coluna central
(`valor`) têm `not_null` e, por isso, estão no `ignore_values`. Aqui as colunas de partição
(`ano`, `mes`) já fazem parte da chave. As demais estão todas no
`not_null_proportion_multiple_columns`.

O exemplo é de uma tabela grande (particionada ou com mais de 5 GB). Numa tabela menor, os blocos
`config: where:` podem sair.

## Ver também

- [Princípios de tratamento de dados](../explicacao/principios-de-tratamento.md)
  — o porquê de cada teste.
- [Práticas de tratamento](praticas-de-tratamento.md) — as
  regras de engenharia que estes testes aplicam.
- [Regras de negócio do preenchimento de metadados](regras-metadados.md) — as checagens de
  metadados antes da publicação.
