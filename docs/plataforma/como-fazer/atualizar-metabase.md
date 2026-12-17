---
tipo: como-fazer
titulo: Como atualizar a versão do Metabase
---

# Como atualizar a versão do Metabase

O Metabase (`perguntas.basedosdados.org`) roda no namespace `metabase` do cluster GKE,
com um Postgres dedicado dentro do próprio cluster como banco interno (`metabase-postgres`,
ver `postgres-deployment.yaml`/`postgres-pvc.yaml`/`postgres-service.yaml` no repositório
`iac`) — não mais na instância Cloud SQL compartilhada com outros serviços. Essa mudança
foi feita em dez/2026 ([`iac#168`](https://github.com/basedosdados/iac/issues/168)) porque
um upgrade de versão major do Postgres na instância compartilhada afetaria vários serviços
ao mesmo tempo; o banco dedicado desacopla essa dependência, com aumento de custo/recurso
praticamente irrisório.

## Pré-requisitos

- `kubectl` apontando para o cluster de produção, `helm` e `kubeseal` instalados e
  autenticados.
- Acesso de admin no Metabase (para validar visualmente depois do corte).
- Repositório `bd/iac` clonado (os comandos abaixo usam caminhos relativos a
  `k8s/metabase/`).

## Passos

### 1. Decidir a versão alvo

Verifique nas [release notes do Metabase](https://www.metabase.com/docs/latest/releases)
qual versão do Postgres ela exige como banco interno. Prefira sempre a versão mais recente
do Postgres com suporte ativo da comunidade — não a mínima exigida — já que não há
diferença de custo/recurso entre versões major do Postgres, só de tempo de suporte.

### 2. Validar em um ambiente isolado primeiro

Nunca teste a imagem nova direto em produção. Crie um namespace descartável
(ex. `metabase-test`), suba um Postgres e um Metabase à parte, restaure ali um dump
recente do banco real e aplique a imagem nova nesse ambiente isolado. Confirme:

- `Metabase Initialization COMPLETE` no log, sem erro.
- `/api/health` respondendo `200`.
- Contagem de perguntas/dashboards/usuários batendo com a produção atual.
- Conexões de banco (BigQuery, Postgres etc.) voltando `healthy`.

Derrube o ambiente de teste assim que validar (`kubectl delete namespace metabase-test`) —
ele não deve persistir além do teste.

### 3. Exportar um dump fresco do banco de produção

```bash
PG_POD=$(kubectl get pod -n metabase -l app=metabase-postgres -o jsonpath='{.items[0].metadata.name}')
kubectl exec -n metabase "$PG_POD" -- pg_dumpall -U metabase > metabase-upgrade-$(date +%F).sql
gsutil cp metabase-upgrade-$(date +%F).sql gs://basedosdados-database-sql-dumps/
```

Dumps de ~400MB são normais; `kubectl cp`/`exec` grandes às vezes são lentos — se o comando
estourar o timeout do terminal, deixe rodando em background e espere terminar antes de
seguir, em vez de reexecutar em paralelo.

### 4. Preparar uma secret NOVA para a conexão (segurança do rollback)

Crie uma secret com um nome diferente da que já está em uso (ex. `metabase-postgres-secrets`,
não reaproveitar `metabase-secrets`). Isso é o que torna o rollback trivial: se o corte der
errado, `helm rollback` sozinho reverte a imagem **e** a conexão de banco ao mesmo tempo,
sem precisar mexer em nenhuma secret.

```bash
kubectl create secret generic metabase-postgres-secrets \
  --namespace metabase \
  --from-literal=DB_CONNECTION_URI="postgres://metabase:<senha>@metabase-postgres.metabase.svc.cluster.local:5432/metabase" \
  --dry-run=client -o yaml | \
  kubeseal --format yaml --controller-name sealed-secrets-controller --controller-namespace kube-system \
  > k8s/metabase/metabase-postgres-secret_sealed.yaml

kubectl apply -f k8s/metabase/metabase-postgres-secret_sealed.yaml
```

### 5. Restaurar o dump fresco no banco novo

```bash
kubectl cp metabase-upgrade-$(date +%F).sql metabase/"$PG_POD":/tmp/dump.sql
kubectl exec -n metabase "$PG_POD" -- psql -U metabase -d metabase -f /tmp/dump.sql
```

Espere o comando terminar antes de seguir — não rode em background com `&` manual junto
com ferramentas que já fazem isso sozinhas, pode perder o processo se o terminal fechar.

### 6. Atualizar o `values.yaml` e aplicar

Em `k8s/metabase/chart/values.yaml`, altere:

- `image.tag` → versão alvo.
- `database.existingSecret` → o nome da secret nova do passo 4.

```bash
helm upgrade --install metabase pmint93/metabase -n metabase -f k8s/metabase/chart/values.yaml
kubectl rollout status deployment/metabase -n metabase --timeout=300s
```

## Verificação

- `curl https://perguntas.basedosdados.org/api/health` → `200`.
- Logs do pod (`kubectl logs -n metabase deployment/metabase`) sem erro de inicialização.
- Login manual, um dashboard real carregando, uma pergunta rodando contra uma conexão de
  banco de verdade.
- Contagem de perguntas/dashboards/usuários/conexões batendo com o que foi visto no
  ambiente de teste.

## Problemas comuns

- **Log mostra `Error loading driver namespace` pra algum driver específico** — Metabase
  remove drivers de fontes descontinuadas em versões novas (ex. o driver do Google
  Analytics foi removido porque a própria Google desativou a API que ele usava). Não é
  erro da migração; confirme se a fonte em questão já estava mesmo obsoleta antes de
  investigar como bug.
- **Precisa reverter** — `helm rollback metabase <revisão-anterior> -n metabase` funciona
  sozinho, desde que a secret antiga (ex. `metabase-secrets`) não tenha sido sobrescrita
  no processo (por isso o passo 4 usa uma secret nova).

## Ver também

- [Como conectar o Claude Code ao Metabase via MCP](usar-mcp-metabase.md)
