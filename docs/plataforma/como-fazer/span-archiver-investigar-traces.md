---
tipo: como-fazer
titulo: Como investigar traces usando o span-archiver
---

# Como investigar traces usando o span-archiver

Documenta como ler os traces de produção (`api-prod`/`api-staging`) quando é preciso investigar uma requisição lenta, um pico de CPU, ou qualquer coisa que exija olhar o que o backend fez de verdade numa janela de tempo específica.

## Por que isso não é só abrir uma UI

O que roda hoje em produção (namespace `observability`, release Helm `span-archiver`) **não é um Jaeger de verdade** — é um OTel Collector genérico que só recebe os spans via OTLP e grava num arquivo rotacionado em disco (`spans*.json`), sem indexar nada e sem UI. Essa escolha é proposital: um Jaeger de verdade (com índice de busca em memória) já causou `OOMKilled` repetido no passado, sob picos de volume de spans — ver o PR [`basedosdados/iac#166`](https://github.com/basedosdados/iac/pull/166) pro histórico completo da decisão.

Na prática, isso significa: pra **ler** um trace, é preciso baixar o arquivo relevante e subir um Jaeger de verdade **localmente**, na sua máquina — nunca em produção.

## Pré-requisitos

- `kubectl` configurado contra o cluster (`gcloud auth login` + `gcloud container clusters get-credentials`, se o token tiver expirado).
- Docker instalado e rodando localmente.
- O repositório [`basedosdados/iac`](https://github.com/basedosdados/iac) clonado — o script fica em `k8s/observability/span-archiver/replay-local.sh`.

## Passo a passo

1. Rode o script, passando quantas horas atrás você quer investigar (opcional — sem argumento, baixa toda a retenção disponível, hoje 7 dias, o que é bem mais lento):

    ```bash
    cd iac/k8s/observability/span-archiver
    ./replay-local.sh 6   # últimas 6 horas, por exemplo
    ```

2. O script não para o pod de produção — ele anexa um [container efêmero](https://kubernetes.io/docs/concepts/workloads/pods/ephemeral-containers/) de leitura no mesmo pod, com o mesmo volume montado, baixa os arquivos `spans*.json` da janela pedida, e sobe dois containers locais via Docker: um Jaeger de verdade (`jaeger-local`) e um coletor que reimporta esses arquivos pra dentro dele (`otelcol-replay`).
3. Ao final, abra <http://localhost:16686> — é a UI normal do Jaeger, com busca por serviço, operação, tags e duração mínima, exatamente como um Jaeger ao vivo.
4. Terminando a investigação, derrube os containers locais:

    ```bash
    docker rm -f jaeger-local otelcol-replay
    ```

## Se a janela parecer ter um buraco (sem traces onde deveria ter)

O download de um arquivo específico pode falhar silenciosamente no meio (erro transitório de rede entre o `kubectl cp` e o container efêmero) — o script ignora essa falha e segue em frente, o que pode parecer "não teve tráfego" quando na verdade é um arquivo que não baixou. Pra confirmar e corrigir:

1. Reveja a saída do script — uma linha `falhou (ignorando, provável escrita concorrente): <arquivo>` indica exatamente isso.
2. Pegue o nome do pod e do container efêmero (ainda ativo por alguns minutos depois do script terminar):

    ```bash
    POD=$(kubectl get pods -n observability -l app.kubernetes.io/name=span-archiver -o jsonpath='{.items[0].metadata.name}')
    EPH=$(kubectl get pod "$POD" -n observability -o jsonpath='{.status.ephemeralContainerStatuses[*].name}' | tr ' ' '\n' | tail -1)
    ```

3. Baixe o arquivo que faltou, direto:

    ```bash
    kubectl cp "observability/$POD:/archive/<arquivo>.json" .replay-data/spans/<arquivo>.json -c "$EPH" --retries=3
    ```

4. Reinicie o coletor de replay pra ele reprocessar o arquivo novo:

    ```bash
    docker restart otelcol-replay
    ```

## Ver também

- [`basedosdados/iac#166`](https://github.com/basedosdados/iac/pull/166) — histórico completo de por que o span-archiver existe e como ele foi calibrado.
