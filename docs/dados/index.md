# Dados

Para quem trata dados e mantém pipelines: como o dado da fonte vira tabela publicada na Base dos
Dados, o que fazemos e não fazemos com ele, como os flows e os modelos dbt são escritos, como os
metadados são preenchidos, como um PR de dados é revisado e o que fazer quando uma tabela não
atualiza.

## Tutoriais

- [Setup do repositório de pipelines](tutoriais/setup-pipelines.md) — o que é o repositório `basedosdados/pipelines` e como deixar o ambiente local pronto para desenvolver.
- [Manual de estilo](tutoriais/manual-de-estilo.md) — porta de entrada para as convenções da BD (nomes, tipos, padronização). Leitura obrigatória antes de criar tabela ou preencher metadados.

## Explicação

- [Princípios de tratamento de dados](explicacao/principios-de-tratamento.md) — o princípio geral (o dado o mais próximo possível da fonte), os quatro tipos de modificação permitidos e os compromissos com o dado publicado. Leitura obrigatória antes do primeiro PR.
- [Caminho do dado até prod](explicacao/caminho-do-dado-ate-prod.md) — componentes da infra (GCS, BigQuery, Prefect, dbt, backend) e como o dado flui entre dev e prod, com diagramas para pipelines e para códigos semi-automatizados.
- [Manual de estilo](explicacao/manual-de-estilo.md) — o que é, o que cobre e qual seu papel na infraestrutura da BD.
- [Pipeline orientado a eventos](explicacao/pipeline-orientado-a-eventos.md) — por que um flow de dataset é dividido em estágios encadeados e como eles se conectam.
- [Table-approve](explicacao/table-approve.md) — como as tabelas alteradas em um PR são materializadas em prod.
- [Checagem de schema no upload para o GCS](explicacao/checagem-de-schema-no-upload.md) — por que o `upload_to_gcs` compara o arquivo com a staging e por que as regras são as que são.
- [Pools e pods de uma execução](explicacao/prefect-pools-e-pods.md) — em que pool cada etapa roda, quantos pods sobem, com que recursos e credenciais.
- [Cálculo do status de atualização](explicacao/calculo-status-atualizacao.md) — lógica do `status_atencao` (Atualizada / Em observação / Desatualizado).

## Como fazer

- [Estruturar um flow de dataset](como-fazer/estruturar-um-flow-de-dataset.md) — escrever ou migrar `constants.py`, `tasks.py` e `flows.py` para o modelo em estágios.
- [Rodar um flow localmente](como-fazer/rodar-flow-localmente.md) — Prefect 3, sem precisar de deploy em dev na nuvem.
- [Usar o proxy com IP brasileiro](como-fazer/usar-proxy-ip-brasileiro.md) — para fontes que bloqueiam IP estrangeiro.
- [Fazer deploy de um flow](como-fazer/fazer-deploy-de-flow.md) — autenticação, CI/CD do repositório `pipelines`, deploy manual e disparo de runs pela API.
- [Atualizar dependências](como-fazer/atualizar-dependencias.md) — Python (`uv`) e dbt packages.
- [Revisar um PR de pipeline](como-fazer/revisar-pr.md) — o checklist de revisão: flow, extração, modelo dbt, testes, dado em dev, README e metadados.
- [Tratar uma inconsistência no dado](como-fazer/tratar-inconsistencia-no-dado.md) — o que fazer quando algo na tabela parece errado: comparar com a fonte, descobrir onde a inconsistência nasceu e agir conforme a origem.
- [Tratar um código sem rótulo no dicionário](como-fazer/tratar-codigo-sem-rotulo.md) — o que fazer quando o `custom_dictionary_coverage` acusa um código sem rótulo.
- [Tratar linhas repetidas da fonte](como-fazer/tratar-linhas-repetidas.md) — como decidir se linhas repetidas ficam na tabela ou podem ser descartadas, e o que conferir e documentar.
- [Abrir e acompanhar um pedido via LAI](como-fazer/abrir-pedido-lai.md) — como pedir esclarecimento ao órgão no Fala.BR e acompanhar a resposta numa issue com o rótulo `pedido-lai`.
- [Subir metadados de um conjunto e suas tabelas](como-fazer/subir-metadados.md)
- [Registrar metadados no backend](como-fazer/registrar-metadados.md) — do `Dataset` à cobertura temporal e às atualizações, com as funções `register_*`.
- [Ajustar recursos de pod](como-fazer/prefect-ajustar-recursos-de-pod.md) — aumentar CPU e memória e diagnosticar `OOMKilled`.
- [Abrir um PR](como-fazer/abrir-pr.md) — labels `[PR]` e convenções.

## Referência

- [Práticas de tratamento](referencia/praticas-de-tratamento.md) — o que fazer ao tratar uma base, na ordem do trabalho: ler a fonte, padronizar valores, montar a tabela, conferir linhas e período, preencher o dicionário e registrar decisões.
- [Testes dbt obrigatórios](referencia/testes-dbt-obrigatorios.md) — o conjunto mínimo de testes de toda tabela e o princípio de tratamento que cada um protege.
- [README do conjunto](referencia/readme-do-conjunto.md) — onde fica o README de cada conjunto, quais seções tem e o que vai em cada uma.
- [Regras de negócio do preenchimento de metadados](referencia/regras-metadados.md) — restrições que uma base deve satisfazer antes de publicar.
- [`stage_dispatch.py`](referencia/stage-dispatch.md) — tipos e funções usados para encadear os estágios.
- [`schema_check.py`](referencia/schema-check.md) — regras de classificação, módulo, fluxo na task e alertas da checagem de schema.
- [Diagnóstico com evidência](referencia/diagnostico-com-evidencia.md) — o que conferir na fonte, no Prefect e no BigQuery antes de afirmar algo sobre os dados.
- [Tabelas de arquitetura — Google Drive](https://drive.google.com/drive/u/1/folders/1OYYGPFPW6WuXNInxzitrX2iQuw2L_8xk) — pasta canônica onde vivem as planilhas de arquitetura das tabelas (ver [ADR-0003](adr/0003-manter-tabelas-arquitetura-no-drive.md) para o porquê).
- [Recursos dos pods](referencia/prefect-recursos-pods.md) — limites de CPU e memória do pool e por flow.
- [Gestão de Schedules](referencia/prefect-gestao-de-schedules.md) — como funciona a desativação automática de flows com falhas: condições, endpoints e campos.

## Decisões

- [ADRs de tratamento de dados](adr/index.md) — arquitetura dos flows, convenções dos modelos dbt, metadados, checagem de schema do upload (0004 a 0012) e deprecações.
