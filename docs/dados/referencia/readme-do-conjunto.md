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

| Seção | Quando entra | O que contém |
|---|---|---|
| Título e ficha | Sempre | Parágrafo de abertura; ficha com fonte, calendário, revisões da fonte, atualização na BD, BD Pro e código |
| Tabelas | Sempre | Uma linha por tabela: unidade de observação, chave única, partição, início da série e atualização |
| Fonte | Sempre | Formato e arquivos, detecção de dado novo, calendário e revisões, restrições de acesso, documentos oficiais |
| Como o pipeline funciona | Sempre | O que o `check_update` compara e cada desvio do fluxo padrão, com o motivo (lista abaixo); subseções de agendamento e de parâmetros |
| Tratamento | Sempre | Por transformação: o que é feito e onde, por quê, [tipo de modificação](../explicacao/principios-de-tratamento.md#os-quatro-tipos-de-modificacao), alternativas descartadas e desde quando vale |
| Dicionário | Se há tabela `dicionario` | Origem dos rótulos e códigos incluídos sem documento oficial |
| Problemas conhecidos da fonte | Se há problema na fonte | Por problema: medição, o que foi feito e o pedido via LAI (issue `pedido-lai`) |
| Como ler as tabelas | Se há armadilha para quem usa | Por armadilha: o erro de conta que ela causa (dupla contagem, quebra de série, moeda nominal, nulos) e como evitar |
| Testes | Sempre | Por desvio dos [testes dbt obrigatórios](testes-dbt-obrigatorios.md): o teste e a medição que o justifica |
| Operação | Sempre | Receitas com passos e comandos: testar em dev, reprocessar um período, `--full-refresh`, carga manual, falha do flow |
| Pendências | Se há pendência | Uma linha por item, com a issue |

Em **Como o pipeline funciona**, o fluxo padrão não é descrito. Entra só o que foge dele, quando existe:

- recursos do pod acima do padrão;
- o que acontece ao rodar de novo o mesmo período;
- dependências de outros conjuntos;
- tabelas fora do flow;
- checagens que fazem o flow falhar;
- acesso à fonte que exige proxy ou segredo;
- configurações fora do padrão, como `dump_mode="overwrite"`, tabelas derivadas ou modelo incremental.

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
