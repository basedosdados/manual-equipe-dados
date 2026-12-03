---
tipo: referencia
titulo: Práticas de tratamento
---
# Práticas de tratamento

## Resumo

| Campo | Valor |
|---|---|
| O que é | O que fazer ao tratar uma base, da leitura da fonte ao registro das decisões |
| Fonte | [Princípios de tratamento de dados](../explicacao/principios-de-tratamento.md) e [Manual de estilo](https://basedosdados.org/docs/style_data) |
| Atualização | A cada decisão nova da equipe sobre tratamento |
| Dono | Equipe dados |

## Definição

As práticas seguem a ordem do trabalho e são verificadas na
[revisão de PR](../../../processos/como-fazer/revisar-pr.md). Descumprir uma delas é possível, mas pede
muita atenção e reflexão: a exceção precisa de um motivo forte e é
[registrada](#registrar-decisoes-e-excecoes).

As regras de formato vêm do [Manual de estilo](https://basedosdados.org/docs/style_data).

## As práticas

### Ler a fonte

- **Leia códigos como texto** (`dtype=str`). Não se faz conta com um código, e a leitura como número
  estraga o valor: `3304557` vira `3304557.0` e o CEP `01310100` perde o zero.
- **Se o valor se estragou na nossa leitura, corrija a leitura**, e não o modelo. Se a própria fonte
  publica `3304557.0`, tire o `.0` no tratamento.

### Padronizar valores

| O que | Regra | Exemplo |
|---|---|---|
| Código | `STRING` | `"3304557"` |
| Zero à esquerda | Sai quando o código é só uma lista de categorias. Fica quando os dígitos têm significado (CBO, CEP); se a fonte publica sem ele, complete e registre no README | `01` vira `1`; CEP `1310100` vira `01310100` |
| Decimal | Ponto | `1234,56` vira `1234.56` |
| Data e hora | `YYYY-MM-DD`, `HH:MM:SS` e, para data com hora, ISO-8601 | `31/12/2025` vira `2025-12-31` |
| Valor ausente | Nulo | |
| Categoria | Inicial maiúscula e resto minúsculo, sem espaços extras | `ENSINO MÉDIO` vira `Ensino médio` |
| Texto livre | Igual ao original, salvo exceção registrada | Nomes, endereços, descrições |
| Moeda | Moeda antiga convertida para a atual | Cruzeiro vira Real |
| Unidade | Base 1 | `BRL` em vez de `1000 BRL` |
| Proporção | Entre 0 e 100 | `0.25` vira `25` |

### Montar a tabela

- **Formato.** Mantenha o formato da fonte. Passar de `wide` para `long` é exceção, só quando simplifica
  muito o uso. Exemplo: uma coluna para cada ano vira as colunas `ano` e `valor`.
- **Chaves.** Adicione a chave principal da entidade (`id_municipio` numa tabela que só tem
  `id_municipio_tse`). Retire uma chave quando ela pode ser obtida a partir de outra da mesma tabela,
  pelo diretório: `regiao` sai quando a tabela tem `sigla_uf`, porque o diretório de UFs diz a região
  de cada UF.
- **Nomes de entidade.** Remova a coluna de nome quando a entidade tem diretório (`municipio`, quando há
  `id_municipio`): o nome vem do diretório.
- **Nomes e ordem das colunas.** A mesma informação tem o mesmo nome e fica no mesmo lugar em todas
  as tabelas, para que quem conhece uma tabela se encontre nas outras. As regras estão nas seções
  "Nomeação de variáveis" e "Ordenamento de variáveis" do
  [Manual de estilo](https://basedosdados.org/docs/style_data). Em resumo:
    - nomes em minúsculas, sem acentos, com as palavras ligadas por `_` e com os prefixos da lista do
      manual (`nome_`, `data_`, `quantidade_`, `tipo_`, entre outros);
    - chaves à esquerda, da mais abrangente para a menos abrangente, colunas qualitativas no meio e
      valores quantitativos no fim. Exemplo: `ano`, `sigla_uf`, `id_municipio`, `id_escola`, `rede`,
      `nota_ideb`.
- **Partição.** Só particione quando o tamanho das partições compensa: o mínimo está no
  [roteiro de revisão](../../../processos/como-fazer/revisar-pr.md#5-revisar-o-modelo-dbt). As colunas de
  partição (`ano`, `sigla_uf`) saem do arquivo e viram partição, sem perda de informação.

### Conferir linhas e período

- **Linhas.** O pipeline chama `check_rows_written` (`pipelines/utils/data_tests/rows.py`), que compara
  as linhas lidas da fonte com as gravadas e falha se forem diferentes. Uma diferença aponta um filtro,
  um join ou uma partição errada.
- **Sem percentual de tolerância.** Não se aceita "perder até 1%". Uma exceção diz quais linhas saem e
  quantas são. Exemplo: a fonte tem 1.000 linhas e 50 são cópias com descarte documentado, então a tabela
  grava 950.
- **`wide` para `long`.** Compare com o número de linhas esperado. Exemplo: 1.000 linhas com 5 colunas de
  ano viram 5.000.
- **Período.** A tabela começa quando a fonte começa e não tem buraco no meio. Se a fonte não publicou um
  período, registre no README e na descrição da tabela ou no guia de uso.
- **Duplicata criada pelo nosso tratamento** é bug: corrija a causa.

#### Cópias exatas da fonte

Linha repetida na fonte fica na tabela e é descrita no guia de uso. Ela só pode ser descartada em dois
casos:

- a cópia é exata em todas as colunas do arquivo original **e** não há como serem registros diferentes; ou
- o órgão confirmou que as linhas são erro de processamento.

Nos dois, o descarte é conferido e documentado. No primeiro, o órgão também é avisado. Na dúvida, as
linhas ficam. Os passos estão em
[Como tratar linhas repetidas da fonte](../como-fazer/como-tratar-linhas-repetidas.md).

### Preencher o dicionário

Todo código que aparece nos dados entra no dicionário, e o README do conjunto cita de onde veio o
rótulo e quando o código aparece nos dados. Se o significado não está em nenhuma fonte oficial, o
código entra com um rótulo padrão da BD e um pedido via LAI. O texto do rótulo e os passos estão em
[Como tratar um código sem rótulo no dicionário](../como-fazer/como-tratar-codigo-sem-rotulo.md).

**Com fonte:** o `tipo_equipe` 83 entra no dicionário do CNES, e o README cita a Portaria SAES/MS nº
4.288/2026, que o criou, e 2026-09, quando ele aparece nos dados.<br>
**Sem fonte:** o código 16 de `tipo_unidade` entra no dicionário do CNES com o rótulo padrão e um
pedido via LAI.

### Quando algo parece errado

Um problema no dado é algo na tabela que parece errado: um valor impossível (texto `nan`, data no
futuro), um valor vazio onde deveria haver um, ou linhas a mais ou a menos. Antes de corrigir,
descubra de onde ele vem:

1. **Vem do nosso tratamento:** corrija onde ele nasce (extração, limpeza), e não com um filtro ou
   `case` no modelo. Exemplo: o texto `nan` criado por um `astype(str)` se corrige no Python, e não só
   no `.sql`.
2. **Vem da fonte e a documentação dela explica:** siga a documentação e registre no README do
   conjunto.
3. **Vem da fonte, é raro e a documentação não explica:** mantenha o dado como está, registre no
   README e [abra um pedido via LAI](../como-fazer/como-abrir-pedido-lai.md) ao órgão. O pedido e a
   resposta também ficam no README. Exemplo: 172 das 22.968.008 linhas de
   `br_bcb_sicor.recurso_publico_complemento_operacao` têm `id_municipio` nulo na fonte.

"Raro" depende do contexto; como referência, menos de 0,1% das linhas. Se não for raro, leve para a
equipe antes de decidir. Para linhas repetidas, veja [cópias exatas da fonte](#copias-exatas-da-fonte).

### Registrar decisões e exceções

- **No README do conjunto** (`pipelines/datasets/<conjunto>/` ou, por enquanto, `models/<conjunto>/`, se o
  conjunto não tem pipeline), para cada transformação nova, no `.sql` ou em Python:
    - o que foi feito e por quê;
    - em qual dos [quatro tipos de modificação](../explicacao/principios-de-tratamento.md#os-quatro-tipos-de-modificacao)
      cabe, ou por que é uma exceção;
    - as alternativas descartadas, com o motivo;
    - a partir de quando vale, se não vale para a série inteira.
- **Na descrição do PR:** quanto processamento a mudança acrescenta (GB a mais no BigQuery, ou tempo e
  memória a mais no flow) e, em modelo incremental, se precisa de `--full-refresh` e quanto ele custa.

A decisão não fica só no PR: depois de fechado, ninguém a procura lá.

## Ver também

- [Princípios de tratamento de dados](../explicacao/principios-de-tratamento.md) — o porquê destas
  práticas.
- [Como tratar linhas repetidas da fonte](../como-fazer/como-tratar-linhas-repetidas.md),
  [Como tratar um código sem rótulo no dicionário](../como-fazer/como-tratar-codigo-sem-rotulo.md) e
  [Como abrir e acompanhar um pedido via LAI](../como-fazer/como-abrir-pedido-lai.md) — os passos.
- [Testes dbt obrigatórios](../../../pipelines/referencia/testes-dbt-obrigatorios.md) — os testes que
  aplicam estas práticas em toda tabela.
- [Como revisar um PR de pipeline](../../../processos/como-fazer/revisar-pr.md) — o checklist de
  revisão.
- [Diagnóstico com evidência](../../../processos/referencia/diagnostico-com-evidencia.md) — o que
  conferir antes de afirmar algo sobre os dados.
