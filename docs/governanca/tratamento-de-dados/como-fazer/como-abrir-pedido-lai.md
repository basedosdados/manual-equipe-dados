---
tipo: como-fazer
titulo: Como abrir e acompanhar um pedido via LAI
---
# Como abrir e acompanhar um pedido via LAI

Passos para pedir um esclarecimento ou uma correção ao órgão responsável por uma base e acompanhar
a resposta. Vale para código sem significado, linhas repetidas e qualquer outra ocorrência da fonte
que a documentação não explica.

## Pré-requisitos

- Conta no [Fala.BR](https://falabr.cgu.gov.br/).
- Permissão para abrir issues no repositório `basedosdados/pipelines`.
- A ocorrência já conferida no arquivo original da fonte: o pedido não pode ser sobre um erro do
  nosso tratamento.

## Passos

1. **Escreva o pedido.** Diga qual é a base e o arquivo (nome e link), o que foi encontrado, com
   exemplos e número de linhas, e o que queremos saber. Um pedido pode cobrir várias ocorrências da
   mesma base.
2. **Envie ao órgão responsável pela base**, no Fala.BR, e guarde o protocolo.
3. **Abra uma issue para acompanhar o pedido** no repositório `pipelines`, uma por pedido, com o
   rótulo `pedido-lai` e o título `[Pedido LAI] <conjunto>: <assunto>`. No corpo, coloque:
    - o órgão e o número do protocolo no Fala.BR;
    - a data do pedido e o prazo de resposta (20 dias, prorrogáveis por mais 10);
    - o texto do que foi perguntado;
    - o que o pedido cobre (tabela, coluna, códigos ou linhas) e o PR relacionado.

    A lista de issues abertas com o rótulo `pedido-lai` é onde a equipe vê o que está pendente.
4. **Registre no README do conjunto** o que foi perguntado, o protocolo e o link da issue.
5. **Anote na issue toda movimentação do pedido**: prorrogação, resposta, recurso.
6. **Quando a resposta chegar**, registre no README o que o órgão informou, com a data e o
   protocolo. Se ela muda o tratamento, abra um PR com a mudança. Depois, feche a issue com o link
   do PR que registrou a resposta.

## Verificação

- O pedido em aberto tem uma issue aberta com o rótulo `pedido-lai`, com protocolo, data e prazo.
- O README do conjunto cita o protocolo e o link da issue.

## Problemas comuns

- **O prazo do pedido venceu sem resposta** — registre uma reclamação no Fala.BR, anote na issue
  a data e o novo prazo, e mantenha a issue aberta.
- **A resposta não esclarece o que foi perguntado** (resposta genérica ou negativa) — entre com
  recurso no Fala.BR dentro de 10 dias e registre na issue.

## Ver também

- [Práticas de tratamento](../referencia/praticas-de-tratamento.md#quando-algo-parece-errado)
  — quando uma ocorrência da fonte vira um pedido.
- [Como tratar um código sem rótulo no dicionário](como-tratar-codigo-sem-rotulo.md) e
  [Como tratar linhas repetidas da fonte](como-tratar-linhas-repetidas.md) — os casos mais comuns.
