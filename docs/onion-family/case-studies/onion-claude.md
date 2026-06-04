# Case Study — onion-claude (Claude Code)

> A **porta original**. Foi aqui que o Onion nasceu, e é de onde todas as outras portas
> derivaram. Hoje é uma porta peer — mas com o papel histórico de implementação-referência.

## Identidade

| Campo | Valor |
|---|---|
| Plataforma | **Claude Code** (Anthropic) |
| Remote | [github.com/marciocar/onion-claude](https://github.com/marciocar/onion-claude) |
| Diretório nativo | `.claude/` |
| Papel | Porta peer + origem histórica |
| Marco de identidade | Consolidação 2026-05-18 (framework template, sem CLI, plataforma única) |

## Mapeamento de primitivos

| Conceito Onion | Primitivo em Claude Code |
|---|---|
| Comando | `commands/**/*.md` — **78 invocáveis** (`/cat:cmd`) |
| Agente | `agents/**/*.md` — **49** (`@agent`) |
| Constituição | `CLAUDE.md` + 4 skills (`.claude/skills/`) |
| Configuração | `settings.json` + `.mcp.json` |
| Sessões | `.claude/sessions/<feature>/` |

## O que ficou idêntico

- As 3 dimensões peer, os workflows faseados, a Task Manager Abstraction, os padrões de
  idioma, as knowledge bases e as meta-specs — **tudo nasceu aqui** e foi preservado por
  todas as outras portas.

## O que é específico de Claude Code

- Comandos em diretórios aninhados por categoria com invocação `cat:cmd` (dois-pontos).
- `CLAUDE.md` como arquivo de constituição lido automaticamente pelo Claude Code.
- Skills nativas (`.claude/skills/`) como camada de orquestração (`onion`, `language-standards`…).

## Decisão de referência

A identidade canônica do Onion foi consolidada em
[onion-review-2026-05.md](../../analysis/onion-review-2026-05.md): framework template em
`.claude/`, não-npm, sem CLI standalone, três dimensões peer, workflows faseados como
invariante. Essa decisão virou a **constituição** que todas as portas herdaram.

## Lição aprendida

A origem definiu o vocabulário (commands, agents, skills, sessions, meta-specs). As portas
seguintes provaram que esse vocabulário era **conceitual, não sintático** — cada conceito
encontrou um primitivo nativo equivalente em outra ferramenta sem perder significado.

## Cheat-sheet de invocação

```text
/onion "por onde começo?"      # orquestrador / entrada
/engineer:start                # iniciar feature
/product:task                  # criar task no provider ativo
@code-reviewer                 # acionar especialista
```
