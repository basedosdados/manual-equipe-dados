---
tipo: referencia
titulo: README do conjunto
---
# README do conjunto

## Resumo

| Campo | Valor |
|---|---|
| O que é | O padrão do README que todo conjunto tem no repositório `basedosdados/pipelines`: onde fica, quais seções tem e o que vai em cada uma |
| Fonte | Template em [`.claude/templates/README_conjunto.md`](https://github.com/basedosdados/pipelines/blob/main/.claude/templates/README_conjunto.md), no repositório `basedosdados/pipelines` |
| Atualização | Quando uma seção nova for aprovada pela equipe |
| Dono | Equipe dados |

## Definição

O README do conjunto é onde ficam as decisões que não estão no código: de onde vem o dado, o que o
tratamento muda e por quê, o que a fonte tem de errado e como operar o pipeline. É escrito para
quem vai mexer no conjunto, não para quem usa os dados.

- **Onde fica:** `models/<dataset_id>/README.md`, para todo conjunto, com ou sem pipeline. A pasta
  `pipelines/datasets/<dataset_id>/` não tem README.
- **Um README por conjunto.** Código compartilhado (por exemplo, `pipelines/shared/<nome>/`) tem o
  próprio README, e o do conjunto linka para ele em vez de repetir.
- **Idioma:** português. Conjuntos internacionais podem ter o README em inglês.
- **Quando é obrigatório:** em todo PR que cria um conjunto ou muda o tratamento de um. Quem revisa
  confere na etapa 8 de [Como revisar um PR de pipeline](../como-fazer/revisar-pr.md). Os READMEs que
  já existem passam para o padrão quando o conjunto for alterado.

### Regras de escrita

- Mantenha os títulos das seções como estão, na mesma ordem. Assim dá para buscar no repositório, e
  quem revisa sabe onde procurar.
- Seção obrigatória que não se aplica: fica o título e uma linha dizendo por quê ("Não há flow: a
  carga é manual, ver Operação"). Seção condicional que não se aplica: apague.
- Escreva o estado atual, não a história. O que mudou e quando fica no git e no PR; no README fica a
  decisão que resultou e a partir de quando ela vale.
- Toda afirmação sobre o dado traz número e data: "0,0013% das linhas de 2024", não "poucas linhas".

## Seções

| Seção | Obrigatória | O que contém |
|---|---|---|
| Título e ficha | Sim | Um parágrafo sobre o conjunto e uma tabela com fonte, calendário de publicação, se a fonte revisa dado já publicado, como a BD atualiza, BD Pro e onde está o código |
| Tabelas | Sim | Uma linha por tabela: o que é uma linha, chave única, partição, desde quando há dado e como é atualizada |
| Fonte | Sim | Formato e arquivos, como se descobre que há dado novo, calendário e revisões, restrições de acesso e documentos oficiais |
| Como o pipeline funciona | Sim | O que o `check_update` lê na fonte e com o que compara no backend, e só o que foge do fluxo padrão, com o motivo (por exemplo, `dump_mode="overwrite"`, tabelas derivadas, modelo incremental). Também, quando existem: recursos do pod acima do padrão, o que acontece ao rodar de novo o mesmo período, dependências de outros conjuntos, tabelas fora do flow, checagens que fazem o flow falhar e acesso à fonte que exige proxy ou segredo. O fluxo padrão não é descrito. Subseções de agendamento e de parâmetros |
| Tratamento | Sim | Cada transformação que muda o valor ou a forma do dado: o que é feito e onde, por quê, em qual dos [quatro tipos de modificação](../explicacao/principios-de-tratamento.md#os-quatro-tipos-de-modificacao) cabe, alternativas descartadas e a partir de quando vale |
| Dicionário | Se há tabela `dicionario` | De onde vêm os rótulos e os códigos incluídos sem documento oficial |
| Problemas conhecidos da fonte | Quase sempre | Cada problema com medição, o que foi feito e o pedido via LAI, com a issue `pedido-lai` |
| Como ler as tabelas | Se há armadilha para quem usa | O que quem usa o dado precisa saber para não errar uma conta (dupla contagem, quebra de série, moeda nominal, nulos) |
| Testes | Sim | Só o que foge dos [testes dbt obrigatórios](testes-dbt-obrigatorios.md), com a medição que justifica cada desvio |
| Operação | Sim | Receitas com passos e comandos: testar em dev, reprocessar um período, `--full-refresh`, carga manual, o que olhar quando o flow falha |
| Pendências | Se houver | Uma linha por item, cada uma com a issue |

O template traz, em comentários, o que responder em cada seção e exemplos de tabela.

## Exemplo

Para começar um README novo, copie o template:

```bash
cp .claude/templates/README_conjunto.md models/<dataset_id>/README.md
```

## Ver também

- [Práticas de tratamento](praticas-de-tratamento.md): a seção "Registrar decisões e exceções" diz o
  que de cada transformação precisa ir para o README.
- [Testes dbt obrigatórios](testes-dbt-obrigatorios.md): o padrão que a seção "Testes" não repete.
- [Como revisar um PR de pipeline](../como-fazer/revisar-pr.md): a etapa 8 confere o README.
