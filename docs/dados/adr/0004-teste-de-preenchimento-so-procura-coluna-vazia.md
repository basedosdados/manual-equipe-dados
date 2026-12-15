---
tipo: adr
titulo: ADR-0004 — O teste de preenchimento só procura coluna vazia
status: aceito
data: 2026-12-08
pr: https://github.com/basedosdados/pipelines/pull/2413
---
# ADR-0004 — O teste de preenchimento só procura coluna vazia

## Contexto

Até dezembro de 2026, os [testes dbt obrigatórios](../referencia/testes-dbt-obrigatorios.md)
pediam o `not_null_proportion_multiple_columns` com `at_least: 0.99` em toda tabela. Um valor mais
tolerante exigia medir a proporção de nulos da coluna e registrar o motivo no README do conjunto, e
uma coluna pouco preenchida por natureza ia para o `ignore_values`.

Na prática, muitas colunas mudam a proporção de nulos ao longo do tempo, junto com a fonte. Com um
limiar alto, o teste falhava sem que houvesse erro no tratamento, e cada falha pedia nova medição,
novo limiar ou nova exceção. Separar as colunas em muito e pouco preenchidas ajudava pouco a
detectar erros e atrapalhava a manutenção das pipelines.

## Decisão

Vamos separar o preenchimento em dois testes, cada um com uma função:

- **`not_null`** nas colunas da chave única, nas colunas de partição e nas colunas centrais da tabela, as medidas de que quem
  usa a tabela precisa para tirar informação dela (por exemplo, `sigla_partido` em `br_tse_filiacao_partidaria.microdados`): a coluna
  precisa estar 100% preenchida.
- **`not_null_proportion_multiple_columns`** em todas as outras colunas, só para garantir que
  nenhuma coluna está inteira vazia. Por isso, o `at_least` pode ser bem baixo, sem medição nem
  justificativa no README. As colunas que têm `not_null` vão para o `ignore_values`.

Enquanto o teste não aceita uma cobertura temporal, a coluna 100% nula na partição testada vai para
o `ignore_values`, com o motivo no README.

## Consequências

### Positivas
- O teste deixa de falhar quando a proporção de nulos de uma coluna muda com a fonte.
- Ninguém precisa medir e manter um limiar por tabela.
- A chave, a partição e o dado central passam a ter garantia de 100% de preenchimento, o que o limiar único de
  `0.99` não dava.

### Negativas
- Uma perda parcial de valores numa coluna fora da chave (por exemplo, de 99% para 60% de
  preenchimento) não é detectada por nenhum teste.

### Neutras
- O teste ainda vai mudar: falhar só com coluna vazia, ficar mais barato, aceitar uma cobertura
  temporal por coluna e se chamar `custom_no_empty_columns`
  ([revisão do teste](../referencia/testes-dbt-obrigatorios.md#revisao-do-not_null_proportion_multiple_columns),
  [#2412](https://github.com/basedosdados/pipelines/issues/2412)).
- As tabelas já publicadas não passam por varredura: o `schema.yml` é ajustado quando o teste
  quebrar ou quando o conjunto for alterado.

## Alternativas consideradas

- **Um limiar único alto para todas as colunas, com exceções** — descartado porque falha sempre que
  a proporção de nulos de uma coluna muda com a fonte, e as exceções viram manutenção constante.
- **Um limiar único baixo, só para garantir que a coluna não está 100% nula** — adotado para as
  colunas fora da chave, mas sozinho não garante que a chave e o dado central estão inteiros.
- **Dois grupos de colunas, muito e pouco preenchidas** — descartado porque a fronteira entre os
  grupos muda com o tempo, e mover colunas de um grupo para o outro é manutenção que não ajuda a
  detectar erro.
- **Três grupos de colunas: 100% preenchidas (chave e dado central), com a proporção de nulos
  esperada pela fonte, e pelo menos não vazias numa cobertura temporal** — o primeiro e o terceiro
  grupos foram adotados. O do meio foi descartado porque exige medir e manter a proporção esperada
  de cada coluna, com o mesmo problema do limiar alto.

## Status

Aceito em conversa da equipe dados em dezembro de 2026. Substitui a regra de `at_least: 0.99` dos
testes dbt obrigatórios.
