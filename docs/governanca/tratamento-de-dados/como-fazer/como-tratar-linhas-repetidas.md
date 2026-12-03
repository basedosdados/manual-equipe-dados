---
tipo: como-fazer
titulo: Como tratar linhas repetidas da fonte
---
# Como tratar linhas repetidas da fonte

Passos para decidir se linhas repetidas ficam na tabela ou podem ser descartadas. A regra geral é
que elas ficam.

## Pré-requisitos

- O arquivo original da fonte, com todas as colunas, inclusive as que não entram na tabela.
- Saber o que cada linha da tabela representa.

## Passos

1. **Confirme que a repetição vem da fonte.** Procure as linhas no arquivo original. Se elas só
   aparecem depois do nosso tratamento, é bug: corrija a causa e pare aqui.
2. **Confira se a cópia é exata.** Compare todas as colunas do arquivo original, antes de descartar
   qualquer linha. Se alguma coluna é diferente, as linhas não são cópias.
3. **Avalie se podem ser registros diferentes.** Não podem quando cada linha representa uma unidade
   definida pelos identificadores (por exemplo, o total de um estrato), e não um evento ou item que
   pode se repetir com os mesmos valores. Sem as cópias, a chave única passa sem tolerância.
4. **Decida:**
    - **Descarte** se a cópia é exata e não há como serem registros diferentes.
    - **Descarte** se o órgão confirmou que as linhas são erro de processamento, mesmo que possam
      ser registros diferentes. O descarte cobre só as linhas que a resposta confirma.
    - **Mantenha** em todos os outros casos, inclusive na dúvida.
5. **Se descartou, confira o descarte.** O número de linhas gravadas é igual ao de linhas lidas
   menos o de cópias medidas em cada edição.
6. **Documente.** Se descartou, o README do conjunto registra quantas linhas saíram, de qual edição
   e por que não são registros diferentes (ou a resposta do órgão, com data e protocolo), e a
   descrição da tabela avisa. Se manteve, descreva a repetição no README e no guia de uso.
7. **Avise o órgão.** [Abra um pedido via LAI](como-abrir-pedido-lai.md) ou envie um e-mail pedindo
   a correção do arquivo ou perguntando a causa da repetição. Nos dois casos, acompanhe por uma
   issue com o rótulo `pedido-lai`. Se o órgão já confirmou o erro, não é preciso avisar de novo.

## Verificação

- Se descartou, o `unique_combination_of_columns` passa sem tolerância e as linhas gravadas batem
  com as lidas menos as cópias. Se o descarte veio só da confirmação do órgão, pode sobrar repetição
  que a resposta não cobre: ela fica, com a tolerância medida.
- Se manteve e a chave única repete, a tabela segue as
  [exceções à chave única](../../../pipelines/referencia/testes-dbt-obrigatorios.md#excecoes-a-chave-unica).
- O README explica a decisão e cita o contato com o órgão.

## Problemas comuns

- **As linhas são iguais na tabela, mas não no arquivo original** — uma coluna que não entra na
  tabela diferencia os registros. Mantenha as linhas.
- **A chave única continua repetindo depois de tirar as cópias exatas** — ou a chave está incompleta
  ou há registros diferentes com a mesma chave. Investigue antes de descartar qualquer linha.

## Ver também

- [Práticas de tratamento](../referencia/praticas-de-tratamento.md#copias-exatas-da-fonte) — a regra.
- [Princípios de tratamento de dados](../explicacao/principios-de-tratamento.md) — por que as linhas
  da fonte ficam na tabela.
- [Testes dbt obrigatórios](../../../pipelines/referencia/testes-dbt-obrigatorios.md) — o teste de
  chave única.
