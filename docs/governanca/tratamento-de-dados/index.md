# Tratamento de dados

O que a BD faz e o que não faz com o dado da fonte, e como a equipe garante isso no pipeline, no dbt e na revisão de PR.

## Conteúdo

### Entender

- [Princípios de tratamento de dados](explicacao/principios-de-tratamento.md) — o princípio geral (o dado o mais próximo possível da fonte), os quatro tipos de modificação permitidos e os compromissos com o dado publicado.

### Como fazer

- [Como lidar com um dado que parece errado](como-fazer/como-lidar-com-dado-que-parece-errado.md) — o que fazer quando algo na tabela parece errado: comparar com a fonte, descobrir onde o problema nasceu e agir conforme a origem.
- [Como tratar um código sem rótulo no dicionário](como-fazer/como-tratar-codigo-sem-rotulo.md) — o que fazer quando o `custom_dictionary_coverage` acusa um código que não tem rótulo: confirmar que vem da fonte, buscar o significado e, se não houver, incluir com o rótulo "Código <chave>: sem significado nas fontes oficiais (nota da BD)" e pedir via LAI, acompanhando o pedido numa issue com o rótulo `pedido-lai`.
- [Como tratar linhas repetidas da fonte](como-fazer/como-tratar-linhas-repetidas.md) — como decidir se linhas repetidas ficam na tabela ou podem ser descartadas, e o que conferir e documentar.
- [Como abrir e acompanhar um pedido via LAI](como-fazer/como-abrir-pedido-lai.md) — como pedir esclarecimento ao órgão no Fala.BR e acompanhar a resposta numa issue com o rótulo `pedido-lai`.

### Referências

- [Práticas de tratamento](referencia/praticas-de-tratamento.md) — o que fazer ao tratar uma base, na ordem do trabalho: ler a fonte, padronizar valores, montar a tabela, conferir linhas e período, preencher o dicionário e registrar decisões.
