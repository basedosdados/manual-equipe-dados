---
tipo: como-fazer
titulo: Como conectar o Claude Code ao Metabase via MCP
---

# Como conectar o Claude Code ao Metabase via MCP

A partir da versão `0.64`, o Metabase expõe um servidor MCP próprio
(`/api/metabase-mcp`) — dá ao Claude Code acesso direto aos dados, dashboards e
perguntas da instância, sem precisar ir pela interface web. Ver
[Como atualizar a versão do Metabase](atualizar-metabase.md) para o histórico dessa
mudança.

**Cada pessoa usa a própria chave de API — nunca uma chave compartilhada entre várias
pessoas.** Os motivos:

- O Metabase registra as ações pela chave usada; uma chave compartilhada torna
  impossível auditar quem fez o quê.
- Revogar a chave de uma pessoa não derruba o acesso de ninguém mais.
- A chave herda as permissões do usuário/grupo do Metabase ao qual está associada —
  chaves individuais aplicam automaticamente o princípio de menor privilégio; uma chave
  compartilhada forçaria todo mundo ao nível mais permissivo necessário por qualquer um.

## Pré-requisitos

- Conta de usuário no Metabase, já no grupo/com as permissões que a chave deve ter.
- Claude Code instalado.

## Passos

### 1. Gerar a chave de API

No Metabase: `Admin → Authentication → API Keys → Create API Key`.

- **Nome**: convenção `mcp-claude-<seu-nome>` (ex. `mcp-claude-luiz`).
- **Grupo**: associe ao grupo que já tem as permissões que você quer que a chave tenha —
  a chave herda exatamente essas permissões.

Copie a chave gerada imediatamente — ela só aparece uma vez.

### 2. Registrar o servidor MCP no Claude Code

```bash
claude mcp add --transport http metabase https://perguntas.basedosdados.org/api/metabase-mcp \
  -H "x-api-key: <sua-chave>" \
  -s user
```

`-s user` salva a configuração em `~/.claude.json` (escopo de usuário) — fica disponível
em qualquer projeto que você abrir, e nunca é commitado em repositório nenhum.

## Verificação

```bash
claude mcp list
```

Deve aparecer algo como:

```
metabase: https://perguntas.basedosdados.org/api/metabase-mcp (HTTP) - ✔ Connected
```

Pra confirmar que está funcionando de ponta a ponta, peça ao Claude Code algo simples
que dependa do MCP (ex. buscar um dashboard ou tabela pelo nome).

## Problemas comuns

- **Erro `401`** — chave errada, revogada ou expirada. Gere uma chave nova (passo 1) e
  reatualize o registro (`claude mcp remove metabase` seguido do `claude mcp add` de
  novo com a chave nova).
- **"Unauthorized"/"insufficient scope" ao chamar uma ferramenta específica** — o
  grupo associado à sua chave não tem a permissão do Metabase que aquela ferramenta
  exige (cada ferramenta do servidor MCP documenta qual permissão precisa). Peça pra
  adicionar seu usuário ao grupo certo, ou gerar a chave a partir de outro grupo.

## Ver também

- [Como atualizar a versão do Metabase](atualizar-metabase.md)
