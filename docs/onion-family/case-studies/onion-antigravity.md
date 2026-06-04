# Case Study — onion-antigravity (Google Antigravity)

> A porta que escolheu **consolidar** em vez de portar 1:1. Prova de que a metodologia
> tolera redesenho agressivo do empacotamento sem perder a essência.

## Identidade

| Campo | Valor |
|---|---|
| Plataforma | **Google Antigravity** |
| Remote | [github.com/marciocar/onion-antigravity](https://github.com/marciocar/onion-antigravity) |
| Diretório nativo | `.agents/` |
| Migração | 2026-06-03 (ADR-001) |
| Doc de migração | `docs/analysis/onion-antigravity-migration-adr-2026-06.md` |

## Mapeamento de primitivos

| Conceito Onion | Primitivo em Antigravity |
|---|---|
| Comando | **78 workflows** flat (`.agents/workflows/*.md`, `/cat-cmd`) |
| Agente | **personas** em `AGENTS.md` (@onion/@product/@engineer/@compliance) + skills |
| Constituição | **4 rules** `.md` (markdown puro, sem frontmatter) + `AGENTS.md` |
| Configuração | `mcp_config.example.json` → `~/.gemini/config/mcp_config.json` |
| Sessões | Artifacts nativos + `docs/sessions/` (opcional) |

## O que ficou idêntico

- Os mesmos workflows invariantes e a Task Manager Abstraction; nomes de workflow seguem a
  convenção `engineer-start`, `product-collect` etc.

## O que mudou

- **49 agentes → ~4–6 personas** core em `AGENTS.md`; a expertise profunda foi delegada a
  skills sob demanda + `docs/knowledge-base/`.
- Regras viram **markdown puro** (sem YAML), confiando na leitura contextual do agente.
- Apenas **2 skills** (`onion`, `onion-validation`) — o resto da capacidade vive em
  workflows + personas.
- MCP centralizado no home do usuário (`~/.gemini/`), não no repo.

## Decisão de migração

O **ADR-001** ("Adaptive Redesign", Accepted, 2026-06-03) rejeitou explicitamente o port
fiel 1:1 (92 workflows + 49 subagents = "poluição de menu") e escolheu re-expressar o Onion
em primitivos nativos, consolidando onde a fidelidade 1:1 não agrega. Remoção dura do
`.claude/` ao final.

## Lição aprendida

Antigravity é a contraprova de que **não existe uma única forma certa de portar**. Onde o
Cursor preservou 49 subagents, o Antigravity os fundiu em poucas personas + skills sob
demanda — e a metodologia continuou intacta. Isso reforça a tese: o que viaja é o método,
não a contagem de arquivos.

## Cheat-sheet de invocação

```text
/onion                 # skill de roteamento
/engineer-start        # workflow
@engineer              # persona (via Agent Manager)
```
