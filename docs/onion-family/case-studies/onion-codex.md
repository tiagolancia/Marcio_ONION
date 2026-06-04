# Case Study — onion-codex (OpenAI Codex)

> A porta para outro **modelo** (GPT-5.x) e outro **runtime** (CLI `codex`). Prova de que
> a universalidade atravessa não só o IDE, mas também o fornecedor do modelo.

## Identidade

| Campo | Valor |
|---|---|
| Plataforma | **OpenAI Codex** (CLI `codex`) |
| Remote | [github.com/marciocar/onion-codex](https://github.com/marciocar/onion-codex) |
| Diretório nativo | `.codex/` + `.agents/` |
| Migração | 2026-06 (validada no Windows em 2026-06-04) |
| Docs de migração | `CODEX-NEXT-STEPS.md` + `docs/knowledge-base/platforms/openai-codex.md` |

## Mapeamento de primitivos

| Conceito Onion | Primitivo em Codex |
|---|---|
| Comando | **82 skills** (`<slug>/SKILL.md`, invocação `$skill`) |
| Agente | **49 subagents** em **`.toml`** (`.codex/agents/*.toml`, `@agent`) |
| Constituição | `AGENTS.md` + regras **Starlark** (`.codex/rules/default.rules`) |
| Configuração | **`config.toml`** (modelo `gpt-5.x`, sandbox, MCP servers) |
| Hooks | `.codex/hooks.json` (ex.: `SessionStart` detecta provider) |
| Sessões | `.codex/sessions/` |

## O que ficou idêntico

- Workflows faseados, 49 especialistas (mesma contagem), Task Manager Abstraction, idioma,
  knowledge bases, meta-specs.

## O que mudou

- Subagentes em **TOML** com `developer_instructions` (limite ~300 linhas), não markdown.
- Invocação de comando com **`$`** (`$engineer-start`).
- Políticas de execução em **Starlark** (`prefix_rule(... decision="allow"/"forbidden")`),
  um primitivo programável que nenhuma outra porta tem.
- Modelo trocado para **GPT-5.x** — outro fornecedor, mesma metodologia.

## Decisão de migração

`CODEX-NEXT-STEPS.md` é a checklist pós-migração: AGENTS.md + config.toml + rules + hooks
prontos; 82 skills e 49 subagents validados (TOML/JSON, sem campos legados); `.claude/`
removido; validação estrutural em 2026-06-04. Pendências mapeadas (MCP, credenciais,
runtime no Windows com shims npm).

## Lição aprendida

Codex é a prova mais forte da tese: mudou o **IDE _e_ o modelo de IA** (Anthropic → OpenAI)
e a metodologia não se moveu. Além disso, introduziu um primitivo de regras *programável*
(Starlark) — evidência de que cada plataforma pode até **enriquecer** a expressão das
regras sem alterar o conceito de "constituição".

## Cheat-sheet de invocação

```text
$onion                 # skill orquestradora
$engineer-start        # skill de comando
@gitflow-specialist    # subagent (.toml)
```
