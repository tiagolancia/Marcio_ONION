# Case Study — onion-cursor (Cursor)

> A primeira porta a sair do Claude Code. Provou que os 49 agentes e o ciclo faseado
> sobrevivem a uma troca completa de host.

## Identidade

| Campo | Valor |
|---|---|
| Plataforma | **Cursor 3.6+** |
| Remote | [github.com/marciocar/onion-cursor](https://github.com/marciocar/onion-cursor) |
| Diretório nativo | `.cursor/` |
| Migração | 2026-05-28 |
| Doc de migração | `docs/migration/onion-to-cursor-transformation.md` |

## Mapeamento de primitivos

| Conceito Onion | Primitivo em Cursor |
|---|---|
| Comando | **83 skills** (`<nome>/SKILL.md`, invocação `/skill`) |
| Agente | **49 subagents** flat (`.cursor/agents/*.md`, `@agent`) |
| Constituição | **4 rules** `.mdc` (`alwaysApply`, `globs`, `description`) + `AGENTS.md` |
| Configuração | `.cursor/mcp.json` + `.cursor/hooks.json` + scripts |
| Sessões | `.cursor/sessions/<feature>/` |

## O que ficou idêntico

- Workflows invariantes (`collect→refine→spec→feature`, `plan→…→pr`), Task Manager
  Abstraction (Jira/ClickUp/Asana/Linear), padrões de idioma, knowledge bases, meta-specs.

## O que mudou

- `CLAUDE.md` → **`AGENTS.md`** como fonte de verdade (CLAUDE.md vira stub legado).
- Comandos → **skills** com frontmatter rico (`paths`, `disable-model-invocation`).
- Regras ganham o formato **`.mdc`** com três modos (Always / Auto Attached / Agent Requested).
- Hooks nativos (`hooks.json` + scripts bash) para validações de sessão/idioma.

## Decisão de migração

O doc `onion-to-cursor-transformation.md` (v1.0.0, 2026-05-28) registra um **pivot duro**:
Cursor passa a ser a plataforma única e o Claude Code é rebaixado a "legado". Inclui a
matriz completa de mapeamento Claude→Cursor, roadmap em 6 fases e registro de riscos.

## Lição aprendida

Cursor **preservou os 49 subagentes individuais** (achatados em `.cursor/agents/`), em vez
de consolidá-los. Mostrou que uma porta pode manter fidelidade 1:1 nos agentes enquanto
adota um primitivo totalmente novo para comandos (skills). Fidelidade e adaptação não são
mutuamente exclusivas.

## Cheat-sheet de invocação

```text
/onion                 # skill orquestradora
/engineer-start        # skill de comando
@gitflow-specialist    # subagent
```
