---
tipo: adr
titulo: ADR-0005 — Checar o schema do arquivo antes do upload
status: aceito
data: 2026-11-24
pr: https://github.com/basedosdados/pipelines/pull/2228
---
# ADR-0005 — Checar o schema do arquivo antes do upload

## Contexto

Em `dump_mode="append"`, a staging só é criada quando ainda não existe, então o schema fica congelado na criação. Quando a fonte muda (coluna nova, coluna faltando, ordem trocada, tipo diferente), o arquivo novo deixa de bater com a tabela externa. O problema aparece tarde e de forma confusa: o dbt quebra com `Unrecognized name` na primeira materialização seguinte ou, em CSV, o dado é carregado na coluna errada sem nenhum erro.

O `upload_to_gcs` passou a comparar as colunas do arquivo com o schema da tabela externa de staging (ver a [explicação](../explicacao/checagem-de-schema-no-upload.md)). A comparação precisa de ordem de colunas, tipo, layout de partição e severidades diferentes (warning ou erro). As regras estão em formato de consulta na [referência](../referencia/schema-check.md).

Já existia o `TableSchemaValidator` (`pipelines/utils/schema_validator.py`). Ele compara só conjuntos de nomes e levanta `ValueError` para qualquer diferença. Seu único uso é `crawler/bcb/utils.py`, com 4 chamadas.

As regras abaixo são partes da mesma decisão e dependem umas das outras. Por exemplo, a regra de coluna nova no meio do CSV é a regra de ordem, e a de coluna faltando depende de as chaves de partição ficarem fora da comparação.

## Decisão

Checar o schema do arquivo contra o da staging dentro do `upload_to_gcs`, **antes** de qualquer alteração na staging ou no bucket, com estas regras:

| Regra | Motivo | Alternativa descartada |
|---|---|---|
| **Módulo novo.** Criar `pipelines/utils/schema_check.py` e deixar o `schema_validator.py` intacto. | O `bcb` não entra no diff e não corre risco de regressão. Cada módulo tem um contrato próprio. | Usar o `TableSchemaValidator` como está e capturar o `ValueError`: não distingue coluna a mais de coluna faltando, não vê ordem nem tipo, e a exceção carrega só texto. Estendê-lo no mesmo arquivo: foi a primeira tentativa, mas o código novo não reaproveitava nada do antigo e só misturava dois contratos. |
| **Ordem das colunas.** Em CSV, ordem diferente é **erro**: o header precisa ser igual ao schema final esperado (staging mais as colunas novas, no fim), posição por posição. Em Parquet, é **warning**. | A tabela externa de CSV é posicional: ordem trocada põe os dados na coluna errada sem erro do BigQuery. Em Parquet o BigQuery casa por nome, então a ordem não afeta os dados. A mesma regra do CSV pega coluna nova ou faltando no meio, porque ela desloca as colunas seguintes. | Ignorar a ordem ou usar warning sempre: em CSV, corrompe os dados sem aviso. Erro sempre: em Parquet bloquearia o upload sem necessidade. Reordenar o arquivo automaticamente: altera o dado enviado ao bucket. |
| **Tipo.** Só em Parquet: ler o tipo de cada coluna do arquivo (pyarrow) e comparar com `get_table().schema`, com **igualdade estrita** depois de normalizar aliases (`INTEGER`=`INT64`, `FLOAT`=`FLOAT64`, `BOOLEAN`=`BOOL`). Incompatível é **erro**. Em CSV não há checagem de tipo. | A staging é all-`STRING` e o BigQuery **não converte** tipos na leitura: um Parquet com coluna `INT64` numa staging `STRING` falha com `Got non-null value in column n of parquet type INT64. Parquet column requires appropriate ConvertedType to load` (verificado em dev). O erro passa a aparecer antes do upload, em vez de no dbt. | Comparar o schema inferido pela lib `basedosdados`: é sempre `STRING`. Checar tipo também em CSV: pelo mesmo motivo. Parquet com lista de conversões permitidas: o BigQuery não converte, então não haveria o que permitir. Deixar tipo fora da v1: o erro só apareceria no dbt. Aceitar qualquer tipo quando a staging é `STRING`: esconderia um erro de leitura real. |
| **Coluna a mais.** Acrescentar ao fim da staging e **avisar** (warning). A checagem roda **antes** do `_sync_staging_schema`. Em CSV, só vale se a coluna estiver no fim do arquivo; no meio, vira erro de ordem. | O upload segue sem intervenção humana quando a fonte só ganha colunas, e a equipe fica sabendo da mudança. O sync é só aditivo: nunca remove nem reordena colunas e não toca no prefixo do GCS. | Erro: bloquearia uma mudança que o pipeline já sabia tratar. Acrescentar sem avisar: era o comportamento anterior, que deixava a mudança invisível. |
| **Coluna faltando.** **Erro** em `append`, em CSV e em Parquet, no fim ou no meio. No `overwrite`, warning. Uma renomeação (coluna a mais e faltando ao mesmo tempo) segue a mesma regra. | Com `allow_jagged_rows=False` (padrão de `Table.create`), um CSV com menos colunas pode ser recusado ("too few columns"), e uma coluna faltando no meio desloca os dados seguintes sem erro. Em Parquet, a coluna seria lida como `NULL`. | Warning sempre, ou warning exceto CSV com coluna faltando no meio: em CSV, desloca os dados sem erro. Warning com `allow_jagged_rows=True` nas staging de CSV: não nesta versão; fica como evolução se o erro de coluna faltando no fim ficar frequente. |
| **`overwrite` só avisa.** Ler o schema da staging atual **antes** de `tb.delete` e `st.delete_table`, comparar pelas mesmas regras do `append` e transformar **todos** os erros em warning. Nenhuma divergência levanta `SchemaMismatchError`. A mensagem diz que é um `overwrite` e pede para revisar os modelos dbt dependentes. (Na discussão do PR, "D2".) | No `overwrite`, a staging e o prefixo do GCS são recriados do zero, sem histórico para desalinhar. Um `overwrite` intencional nunca fica travado, e a equipe ainda é avisada de mudanças que podem quebrar o dbt (coluna renomeada ou removida). | Não checar: a mudança passaria em silêncio. Aplicar as regras do `append`, com erros: bloquearia um `overwrite` que, por definição, pode mudar o schema. |
| **Erro próprio, fora do retry.** Levantar `SchemaMismatchError` e excluí-lo do retry com `retry_condition_fn` (`_retry_unless_schema_mismatch`). Qualquer outra falha continua sendo retentada. | A task tem `retries=3`, e repetir o upload não corrige uma divergência de schema. O erro aborta antes de alterar a staging ou o bucket, e o alerta chega na primeira tentativa. | Exceção comum, com 3 tentativas inúteis: atrasa o alerta sem chance de sucesso. |
| **Fail-closed.** Se a checagem não consegue rodar (erro de API do BigQuery, falha ao ler o arquivo), o upload é abortado. A falha usa um erro **diferente** de `SchemaMismatchError`, então mantém os retries normais. | Nada sobe para o bucket sem validação. Como a falha pode ser transitória, ela é retentada, e uma instabilidade curta não chega a derrubar o flow. | Fail-open, com warning no log: permitiria subir dado sem validação justamente quando a checagem está indisponível. |
| **Tabelas particionadas.** Obter as chaves de partição da staging por `table._properties["partitionDefinition"]["partitionedColumn"]`, isolado em `StagingSchema.from_table`, com o `get_table` que já existe. As chaves ficam **fora** da comparação de colunas, dos dois lados. O **layout** (chaves do upload, em ordem, lidas do caminho `chave=valor`) precisa ser igual ao da staging: diferença é **erro** no `append` e **warning** no `overwrite`. Se `partitionDefinition` faltar mas `hive_partitioning` existir, as chaves ficam desconhecidas (`None`), o layout não é verificado e a mensagem traz um warning explícito. | O `to_partitions` grava `ano=2024/mes=01/data.csv` e remove as chaves das colunas do arquivo, mas `table.schema` **inclui as chaves**, no fim. Sem tratamento, a regra de coluna faltando bloquearia todo upload particionado. Valores novos de partição (`ano=2025`) não são mudança de schema, e a abordagem não adiciona chamadas ao storage. | Listar um blob no GCS e ler as pastas `chave=valor`: exige uma chamada extra ao storage. Fica como fallback possível quando `partitionDefinition` faltar (ver [Limitações e pontos em aberto](../explicacao/checagem-de-schema-no-upload.md#limitacoes-e-pontos-em-aberto)). |

## Consequências

### Positivas
- Divergências de schema são pegas antes do upload, e não no dbt. O erro silencioso mais perigoso, dado carregado na coluna errada em CSV, é barrado.
- O upload segue sem intervenção humana quando a fonte só ganha colunas, e a equipe é avisada.
- Um `overwrite` intencional nunca fica travado, e nada sobe para o bucket sem validação.
- O `bcb` não entra no diff e não corre risco de regressão.

### Negativas
- Passam a existir dois validadores de schema no repositório.
- Uma fonte CSV que reordene colunas, ou que deixe de trazer uma coluna, tem o upload bloqueado no `append` até alguém ajustar o arquivo, a staging ou usar `overwrite`.
- Um `overwrite` com schema errado por engano não é barrado.
- Uma instabilidade do BigQuery passa a derrubar flows que antes subiriam normalmente, embora a falha seja retentada.
- CSV não tem checagem de tipo, e o primeiro upload (sem staging) não é checado: um Parquet tipado passa e a leitura falha depois.
- A staging é alterada no lugar quando há coluna nova.
- `_properties` é um atributo privado, porque o client do BigQuery não expõe `partitionDefinition`. O formato pode mudar com a versão do client.
- Mais um tipo de exceção para quem trata falhas do upload conhecer.

### Neutras
- A unificação dos dois validadores fica fora do escopo e pode ser feita depois.
- O pipeline não conserta a ordem sozinho, e os modelos dbt não passam a usar uma coluna nova sozinhos.
- Tipo desconhecido (`data_type=None`) fica fora da checagem.
- A leitura do schema antigo no `overwrite` precisa acontecer antes das deleções. Os testes com mocks verificam essa ordem.
- A task `upload_to_gcs` continua com `retries=3` para as demais falhas.
- O formato de `partitionDefinition` foi verificado em staging reais e em dev. Os testes automatizados usam mocks do client do BigQuery, então uma mudança de formato numa versão nova do client não aparece como teste falhando.

## Status

Aceito. Implementado no PR [#2228](https://github.com/basedosdados/pipelines/pull/2228).
