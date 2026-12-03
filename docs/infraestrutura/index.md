# Infraestrutura

Onde e como tudo roda: os projetos do BigQuery, a orquestração com o Prefect 3 no GKE, o cluster
Kubernetes e as integrações com a GCP.

O BigQuery tem três projetos: `basedosdados` (produção), `basedosdados-dev` e `basedosdados-staging`,
com os buckets relacionados. Além do acesso direto, o projeto `basedosdados` é exposto pelos pacotes
clientes em [Python](https://basedosdados.org/docs/api_reference_python) e
[R](https://basedosdados.org/docs/api_reference_r).

> Em construção: acessos na GCP (políticas de IAM, Row Access Policies `bdpro_filter` e
> `allusers_filter`, gestão de service accounts e concessão e revogação de acesso).

## Explicação

- [Arquitetura do Prefect 3 no GKE](explicacao/prefect-arquitetura.md) — como o stack está montado e o que mudou em relação ao Prefect 0.15.
- [Workers do Prefect 3](explicacao/prefect-workers.md) — work pools e workers, que substituíram os agents.
- [Pools e pods de uma execução](explicacao/prefect-pools-e-pods.md) — em que pool cada etapa roda, quantos pods sobem, com que recursos e credenciais.
- [VM proxy com IP brasileiro](explicacao/vm-proxy-ip-brasileiro.md) — como o Squid contorna o bloqueio geográfico de algumas fontes.

## Como fazer

- [Instalar o servidor Prefect 3 no GKE](como-fazer/prefect-instalar-servidor.md) — Cloud SQL, namespace `prefect3`, sealed secret e chart Helm oficial.
- [Configurar os workers](como-fazer/prefect-configurar-workers.md) — workers `basedosdados` e `basedosdados-dev`, RBAC, credenciais e work pools.
- [Ajustar recursos de pod](como-fazer/prefect-ajustar-recursos-de-pod.md) — aumentar CPU e memória e diagnosticar `OOMKilled`.
- [Configurar a automação Flow Failed Webhook](como-fazer/prefect-flow-failed-webhook.md) — a automação que avisa o backend quando um flow falha.

## Referência

- [Recursos dos pods](referencia/prefect-recursos-pods.md) — limites de CPU e memória do pool e por flow.
- [Gestão de Schedules](referencia/prefect-gestao-de-schedules.md) — como funciona a desativação automática de flows com falhas: condições, endpoints e campos.
- [Service accounts](referencia/prefect-service-accounts.md) — contas de serviço da GCP usadas pelos workers e para que serve cada uma.
- [Comandos kubectl](referencia/kubernetes-comandos.md) — comandos para operar o cluster GKE.
- [Helm](referencia/kubernetes-helm.md) — charts e releases do cluster.
- [Auditoria de consultas no BigQuery](referencia/bigquery-auditoria-de-consultas.md) — Cloud Audit Logs, funil de filtragem e SQL de referência.

## Runbooks

- [Schedule de flow não desativa ou não sincroniza](runbooks/prefect-gestao-de-schedules.md) — diagnóstico e resolução quando a desativação automática ou o sync falham.

## Decisões

- [ADRs de infraestrutura](adr/index.md) — entre elas a [migração do Prefect 0 para o 3](adr/0004-migracao-prefect-0-para-3.md) e a [VM proxy com IP brasileiro](adr/0005-vm-proxy-ip-brasileiro.md).
