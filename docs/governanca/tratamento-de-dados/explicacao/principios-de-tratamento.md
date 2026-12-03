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
| Fidelidade à fonte | Nada muda em silêncio: toda transformação que muda um valor publicado é documentada. | A fonte publica o CEP sem o zero à esquerda, nós completamos, e quem usa o dado consegue saber disso |
| Nenhuma linha da fonte se perde | Toda linha da fonte chega à tabela publicada, inclusive as repetidas. Descartar linha é exceção, decidida com muita atenção e documentada. As únicas já previstas são as [cópias exatas da fonte](../referencia/praticas-de-tratamento.md#copias-exatas-da-fonte) e as repetições que o órgão confirmou serem erro. | Um `select distinct` que apaga linhas repetidas da fonte quebra este compromisso |
| Cobertura temporal igual à da fonte original | A tabela cobre o mesmo período que a fonte original, sem buracos no meio da série. Se a própria fonte não publicou um período, isso fica documentado. Exceção: quando o formato do dado muda muito, o que exigiria muito tratamento, e os dados mais antigos não são tão relevantes para o interesse público. | `br_ms_sih.aihs_reduzidas`: a fonte tem dados desde 2008, a tabela só desde 2009.<br>`br_ans_beneficiario.informacao_consolidada`: maio de 2026 está na fonte, mas faltou na tabela (issue [#2352](https://github.com/basedosdados/pipelines/issues/2352)) |
| Histórico consistente | Uma mudança de tratamento vale para a série inteira. Quando não dá para reprocessar, a documentação diz a partir de quando ela vale. | Um modelo incremental que aplica uma limpeza nova só nas partições futuras quebra este compromisso |

## Trade-offs e alternativas consideradas

- **Tratar o dado para o usuário.** Seria possível entregar tabelas "limpas": sem duplicatas, com
  texto corrigido, com valores suspeitos anulados. Descartamos porque cada limpeza é uma
  interpretação, e quem usa o dado conhece melhor o contexto para fazê-la. Uma limpeza nossa também
  pode tirar alguma informação que não sabemos que é relevante para quem usa o dado. As
  [cópias exatas da fonte](../referencia/praticas-de-tratamento.md#copias-exatas-da-fonte) são
  exceção porque não há interpretação: as linhas não podem ser registros diferentes, ou o próprio
  órgão confirmou o erro.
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
