# Case Study — onion-zed (Zed)

> A porta que combinou dois diretórios nativos (`.agents/` + `.zed/`) e usou `spawn_agent`
> como mecanismo de delegação. Atingiu compatibilidade 100% com o Zed.

## Identidade

| Campo | Valor |
|---|---|
| Plataforma | **Zed** |
| Remote | [github.com/marciocar/onion-zed](https://github.com/marciocar/onion-zed) |
| Diretório nativo | `.agents/` + `.zed/` |
| Migração | 2026-06 (ADR 0001 — Zed Native Port) |
| Docs de migração | `ONION-ZED-GUIA.md` + `docs/meta-specs/adr/0001-zed-native-port.md` |

## Mapeamento de primitivos

| Conceito Onion | Primitivo em Zed |
|---|---|
| Comando | **81 skills** com prefixo `onion-` (`/onion-cat-cmd`) |
| Agente | **49 specialists** (`.agents/onion/specialists/*.md`), delegados via `spawn_agent` |
| Constituição | `AGENTS.md` (lido nativamente) + `.zed/settings.json` |
| Configuração | `.zed/settings.json` (modelos, `tool_permissions`, `context_servers`) |
| Sessões | `.agents/onion/sessions/` |

## O que ficou idêntico

- Workflows faseados, Task Manager Abstraction, 49 specialists (mesma contagem que Claude),
  idioma, knowledge bases.

## O que mudou

- Skills recebem **prefixo `onion-`** no nome (`onion-engineer-start`) para namespacing.
- Delegação de especialista via **`spawn_agent`** (primitivo nativo do Zed), não `@mention`.
- Modelos e permissões de ferramenta definidos em **`.zed/settings.json`**
  (default Opus 4.8, subagent Sonnet); MCP via `context_servers`.
- Jira via REST (`fetch`); ClickUp via MCP (`context_servers`).

## Decisão de migração

A **ADR 0001** documenta o port nativo para o Zed; o `ONION-ZED-GUIA.md` (208 linhas) é o
guia operacional de contexto — modelo de execução (skill + specialist), setup de worktree
trust, atalhos de teclado (Ctrl+Alt+J para o Agent Panel) e o catálogo de 81 skills.
Conclusão: execução nativa no Zed, **sem dependência de Claude Code**.

## Lição aprendida

Zed mostrou que uma porta pode usar **dois mecanismos de delegação simultâneos** (skills
para comandos, `spawn_agent` para specialists) e ainda manter o `.env`/Task Manager
intactos. O prefixo `onion-` resolve namespacing sem alterar o conceito de comando — pura
adaptação de superfície.

## Cheat-sheet de invocação

```text
/onion-engineer-start          # skill (prefixada)
/onion-product-task            # skill
spawn_agent → jira-specialist  # delegação a specialist
```
