---
tipo: explicacao
titulo: Princípios de tratamento de dados
---
# Princípios de tratamento de dados

## Contexto

A Base dos Dados publica dados de centenas de fontes, tratados por pessoas diferentes ao longo do
tempo. Sem um princípio comum, cada PR decide sozinho o quanto mexer no dado: remover linhas
repetidas com `select distinct`, limpar caracteres de texto livre, completar ou não o início de uma
série. Essas decisões mudam o que o usuário recebe. Um `select distinct` no modelo, por exemplo,
apaga linhas da fonte sem que nada no site ou na documentação avise quem usa a tabela.

Esta página define o que a BD faz e o que não faz com o dado da fonte. Ela complementa o
[Manual de estilo](https://basedosdados.org/docs/style_data), que define o formato (nomes, tipos,
valores), e serve de base para as [práticas de tratamento](../referencia/praticas-de-tratamento.md), que
dizem como aplicar cada princípio.

## A ideia central

### Princípio geral

**Os dados dentro da BD devem ser o mais próximo possível da fonte original.** O nosso objetivo é
simplificar o acesso, não incluir tratamentos: quem usa o dado entende melhor o contexto e sabe que
informação quer tirar dele.

### As únicas modificações que fazemos

Toda modificação no dado da fonte cabe em um destes quatro tipos. Como aplicar cada um está nas
[práticas de tratamento](../referencia/praticas-de-tratamento.md).

1. **Padronização para cruzar bases.** Colunas como `id_municipio`, `cnae` e `cep` seguem o mesmo
   formato em todo o datalake, para que duas tabelas sobre a mesma entidade se cruzem.
2. **Correção de tipo e formato.** Cada valor é guardado com o tipo e o formato do que ele representa,
   para ser usado do mesmo jeito em qualquer tabela. Texto livre (nomes, endereços, descrições) fica
   igual ao original.
3. **Padronização de unidades.** Valores na mesma unidade podem ser comparados entre tabelas e ao longo
   do tempo.
4. **Nomes de coluna e estrutura da tabela.** Nomes e organização consistentes permitem que quem conhece
   uma tabela entenda as outras. O formato da tabela continua, sempre que possível, o da fonte.

Uma transformação que não cabe em nenhum dos quatro tipos (por exemplo, limpar caracteres de texto
livre ou anular um valor malformado) só entra no dado publicado como **exceção documentada**, decidida
com muita atenção e reflexão.

### Compromissos com o dado publicado

| Compromisso | O que prometemos | Exemplo |
|---|---|---|
| Nenhuma mudança em silêncio | Toda transformação que muda um valor publicado pela fonte é documentada. | A fonte publica o CEP `1310100`, sem o zero à esquerda. A tabela traz `01310100`, e o README do conjunto explica que o zero foi completado |
| Nenhuma linha da fonte se perde | Toda linha da fonte chega à tabela publicada, inclusive as repetidas. Descartar linha é exceção, decidida com muita atenção e documentada. As únicas já previstas são as [cópias exatas da fonte](../referencia/praticas-de-tratamento.md#copias-exatas-da-fonte) e as repetições que o órgão confirmou serem erro. | A fonte publica 1.000 linhas, e 3 delas aparecem duas vezes. A tabela tem as 1.000 linhas, e o guia de uso avisa das repetidas |
| Cobertura temporal igual à da fonte original | A tabela cobre todo o período que a fonte publica, do primeiro ao último ano ou mês, sem buracos no meio. Se a própria fonte não publicou algum período, isso fica documentado.<br>Exceção: os anos mais antigos podem ficar de fora quando a fonte os publica num formato muito diferente do atual, que daria muito trabalho para tratar, e eles têm pouca importância para o interesse público. O corte fica documentado. | A fonte publica de janeiro de 2010 a março de 2026, mas não publicou maio de 2015. A tabela vai de janeiro de 2010 a março de 2026, e a descrição avisa que maio de 2015 não existe na fonte |
| Histórico consistente | Uma mudança de tratamento vale para a série inteira. Quando não dá para reprocessar, a documentação diz a partir de quando ela vale. | Uma limpeza nova nos nomes de municípios é aplicada em todos os anos da tabela. Se reprocessar os anos antigos for caro demais, o README diz que ela vale a partir de 2024 |

## Trade-offs e alternativas consideradas

- **Tratar o dado para o usuário.** Seria possível entregar tabelas "limpas": sem duplicatas, com
  texto corrigido, com valores suspeitos anulados. Descartamos porque cada limpeza é uma
  interpretação, e quem usa o dado conhece melhor o contexto para fazê-la. Uma limpeza nossa também
  pode tirar alguma informação que não sabemos que é relevante para quem usa o dado. A exceção são
  as [cópias exatas da fonte](../referencia/praticas-de-tratamento.md#copias-exatas-da-fonte):
  linhas repetidas, iguais em todas as colunas, que só podem ser o mesmo registro publicado duas
  vezes. Por exemplo, o resultado de uma escola num ano, que só existe uma vez. Também entram as
  repetições que o próprio órgão confirmou serem erro. Tirar essas linhas não exige decidir nada
  sobre o dado e não apaga nenhuma informação.
- **Copiar a fonte sem nenhuma mudança.** Também descartado: sem padronizar chaves, tipos e unidades,
  duas tabelas que descrevem o mesmo município no mesmo ano não se cruzam. As quatro categorias de
  modificação são o mínimo para o datalake funcionar como um conjunto.
- **Facilidade de uso versus proximidade da fonte.** A capitalização das categóricas e a remoção
  das colunas de nome de entidade afastam o dado da grafia original. Aceitamos porque não mudam o
  essencial e porque o nome padronizado fica disponível no diretório.
- **Consistência do histórico versus custo.** Reprocessar a série inteira de uma tabela grande
  (CNPJ, RAIS) pode ser caro. Quando não compensa, documentar a partir de quando a mudança vale é
  aceito. Esconder a diferença não é.

## Ver também

- [Práticas de tratamento](../referencia/praticas-de-tratamento.md) — como a equipe garante estes
  princípios no pipeline, no dbt e na revisão de PR.
- [Testes dbt obrigatórios](../../../pipelines/referencia/testes-dbt-obrigatorios.md) — o conjunto
  mínimo de testes de toda tabela e o princípio que cada um protege.
- [Manual de estilo](../../metadados/explicacao-manual-de-estilo.md) — o papel do manual na
  infraestrutura da BD.
- [Manual de estilo (site público)](https://basedosdados.org/docs/style_data) — fonte canônica das
  regras de formato.
