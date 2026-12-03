---
tipo: como-fazer
titulo: Como lidar com um dado que parece errado
---
# Como lidar com um dado que parece errado

Passos para quando algo na tabela não corresponde ao que deveria estar lá: um teste falha, um
usuário relata um valor estranho ou a revisão encontra uma inconsistência. Pode ser um valor
impossível (o texto `nan` numa coluna de nomes, uma data no futuro), uma coluna vazia onde deveria
haver valor ou linhas a mais ou a menos. O que fazer depende de onde a inconsistência nasceu.

## Pré-requisitos

- Acesso ao arquivo original da fonte, no período em que a inconsistência aparece.
- Acesso de leitura ao BigQuery em `basedosdados-dev` e `basedosdados` e à interface do Prefect.
- Acesso ao README do conjunto e ao código do tratamento (pipeline ou `models/<conjunto>/code/`).

## Passos

1. **Confira o que aconteceu** na fonte, no Prefect e no BigQuery, seguindo o
   [diagnóstico com evidência](../../../processos/referencia/diagnostico-com-evidencia.md). Anote
   quantas linhas têm a inconsistência e em que período.
2. **Compare a tabela com o arquivo original da fonte**, nas mesmas linhas, para saber onde a
   inconsistência nasceu.
3. **Aja conforme a origem:**

    | De onde vem a inconsistência | O que fazer | Exemplo |
    |---|---|---|
    | Do nosso tratamento | Corrija onde ela nasce (extração, limpeza), e não com um filtro ou `case` no modelo | O texto `nan` criado por um `astype(str)` se corrige no Python, e não só no `.sql` |
    | Do diretório da BD | Corrija o diretório, e não a tabela | Um município criado depois da última atualização do diretório |
    | Da fonte, e a documentação dela explica o motivo | Mantenha o dado: não é erro, é como a fonte registra a informação. Explique também na descrição da coluna, para quem usa a tabela | O manual da fonte diz que `id_municipio` fica vazio quando o registro foi feito fora do país |
    | Da fonte, sem explicação, e é rara | Mantenha o dado e [abra um pedido via LAI](como-abrir-pedido-lai.md) | 172 das 22.968.008 linhas de `br_bcb_sicor.recurso_publico_complemento_operacao` com `id_municipio` nulo na fonte |
    | Da fonte, sem explicação, e não é rara | Não publique antes de entender: pode ser que a gente tenha entendido a tabela errado. Busque outras referências (documentos do órgão, estudos que usam os dados, especialistas no tema) ou entre em contato com a fonte. Se o dado for mesmo assim, mantenha-o | |
    | A fonte corrigiu dados antigos | Reprocesse o período corrigido, para o histórico ficar igual ao da fonte | A fonte republica 2023 com valores revistos |
    | Não dá para saber a origem | Mantenha o dado e leve para a equipe | A fonte não guarda versões antigas do arquivo |

    O que é raro depende do contexto. Como referência, menos de 0,1% das linhas.

4. **Registre no README do conjunto** o que foi encontrado, a origem, o que foi feito e o que foi
   consultado: a documentação da fonte, as outras referências, o pedido via LAI e a resposta ou, se
   não deu para saber a origem, o que foi conferido.

## Verificação

Você terminou quando uma destas situações vale:

- **A inconsistência era nossa ou do diretório:** depois da correção, ela não aparece mais na tabela.
  A correção está no código ou no diretório onde ela nasceu, e não num filtro no modelo.
- **A inconsistência vem da fonte e ficou na tabela:** o README do conjunto explica o que é, de onde
  vem e o que foi consultado, e quem usa a tabela consegue saber disso.
- **A fonte corrigiu dados antigos:** a tabela tem os valores novos em todo o período corrigido.

## Problemas comuns

- **O valor é incomum, mas possível** (um salário muito alto, um município com população muito
  pequena) — não é uma inconsistência. Confira na fonte e mantenha o valor.
- **São linhas repetidas** — siga [Como tratar linhas repetidas da fonte](como-tratar-linhas-repetidas.md).
- **É um código sem rótulo no dicionário** — siga
  [Como tratar um código sem rótulo no dicionário](como-tratar-codigo-sem-rotulo.md).

## Ver também

- [Práticas de tratamento](../referencia/praticas-de-tratamento.md#quando-algo-parece-errado) — a
  regra de corrigir a inconsistência onde ela nasce.
- [Princípios de tratamento de dados](../explicacao/principios-de-tratamento.md) — por que o dado da
  fonte fica como ela publicou.
- [Diagnóstico com evidência](../../../processos/referencia/diagnostico-com-evidencia.md) — o que
  conferir antes de afirmar algo sobre os dados.
