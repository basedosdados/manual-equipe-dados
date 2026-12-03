# Prefect

Orquestração das pipelines com o Prefect 3, rodando no GKE: como o servidor e os workers estão montados, como um flow chega ao cluster e como os schedules são ativados e desativados.

## Explicação

- [Arquitetura do Prefect 3 no GKE](explicacao/arquitetura-prefect-3.md) — como o stack está montado e o que mudou em relação ao Prefect 0.15
- [Workers do Prefect 3](explicacao/workers.md) — work pools e workers, que substituíram os agents
- [Pools e pods de uma execução](explicacao/pools-e-pods.md) — em que pool cada etapa roda, quantos pods sobem, com que recursos e credenciais
- [VM proxy com IP brasileiro](explicacao/vm-proxy-ip-brasileiro.md) — como o Squid contorna o bloqueio geográfico de algumas fontes

## Como fazer

- [Instalar o servidor Prefect 3 no GKE](como-fazer/instalar-servidor-prefect-3.md) — Cloud SQL, namespace `prefect3`, sealed secret e chart Helm oficial
- [Configurar os workers](como-fazer/configurar-workers.md) — workers `basedosdados` e `basedosdados-dev`, RBAC, credenciais e work pools
- [Fazer deploy de um flow](como-fazer/fazer-deploy-de-flow.md) — autenticação, CI/CD do repositório `pipelines`, deploy manual e disparo de runs pela API
- [Ajustar recursos de pod](como-fazer/ajustar-recursos-de-pod.md) — aumentar CPU e memória e diagnosticar `OOMKilled`
- [Registrar metadados no backend](como-fazer/registrar-metadados.md) — do `Dataset` à cobertura temporal e às atualizações, com as funções `register_*`
- [Configurar a automação Flow Failed Webhook](como-fazer/flow-failed-webhook.md) — a automação que avisa o backend quando um flow falha

## Referência

- [Recursos dos pods](referencia/recursos-pods.md) — limites de CPU e memória do pool e por flow
- [Gestão de Schedules](referencia/gestao-de-schedules.md) — como funciona a desativação automática de flows com falhas: condições, endpoints e campos
- [Service accounts](referencia/service-accounts.md) — contas de serviço da GCP usadas pelos workers e para que serve cada uma

## Runbooks

- [Schedule de flow não desativa ou não sincroniza](runbooks/gestao-de-schedules.md) — diagnóstico e resolução quando a desativação automática ou o sync falham

## Decisões

- [ADR-0004 — Migração do Prefect 0 para o Prefect 3](../adr/0004-migracao-prefect-0-para-3.md)
- [ADR-0005 — VM proxy com IP brasileiro](../adr/0005-vm-proxy-ip-brasileiro.md)
