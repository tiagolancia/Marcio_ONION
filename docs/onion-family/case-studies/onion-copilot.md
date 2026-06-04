# Case Study — onion-copilot (GitHub Copilot + VS Code)

> A porta que migrou para o ecossistema de maior alcance reaproveitando uma convenção que
> o time já conhecia: `.github/`. Prova de que o Onion cabe até num diretório "de CI".

## Identidade

| Campo | Valor |
|---|---|
| Plataforma | **GitHub Copilot + VS Code** |
| Remote | [github.com/marciocar/onion-copilot](https://github.com/marciocar/onion-copilot) |
| Diretório nativo | `.github/` |
| Migração | 2026-06 (`.claude/` → `.github/`) |
| Doc de migração | `docs/analysis/onion-platform-migration-2026-06.md` |

## Mapeamento de primitivos

| Conceito Onion | Primitivo em Copilot |
|---|---|
| Comando | **78 prompts** (`.github/prompts/*.prompt.md`, `/cat-cmd`) |
| Agente | **49 agents** (`.github/agents/*.agent.md`, `@agent`, via `handoffs`) |
| Constituição | `copilot-instructions.md` (sempre carregado) + **3 instructions** (`applyTo`) |
| Configuração | `.vscode/mcp.json` + `.vscode/settings.json` |
| Motor/utils | `.github/onion/` (sem primitivo nativo correspondente) |
| Sessões | `.onion-sessions/` (gitignored) |

## O que ficou idêntico

- Workflows faseados, 49 agentes (mesma contagem), Task Manager Abstraction, idioma,
  knowledge bases, meta-specs. O `PASSO 0` de detecção de provider migra de hook para
  instrução, mas o comportamento é o mesmo.

## O que mudou

- Comandos viram **`.prompt.md`** com `mode: agent`; invocação achatada `/cat-cmd`.
- Constituição → **`copilot-instructions.md`** (carregado automaticamente) +
  `instructions/*.instructions.md` com escopo por `applyTo` (path-scoped).
- Delegação de agente via **`handoffs`**.
- Utilitários sem primitivo nativo foram para `.github/onion/`.

## Decisão de migração

`onion-platform-migration-2026-06.md` documenta a troca `.claude/` → `.github/` como
**troca de host, não de método**: o princípio "plataforma única" é mantido; muda-se o host
para Copilot + VS Code visando maior alcance de ecossistema. Sessões vão para
`.onion-sessions/` (runtime, gitignored).

## Lição aprendida

Copilot mostrou que o Onion se acomoda a uma convenção de diretório **pré-existente e
sobrecarregada** (`.github/`, normalmente de CI/templates) sem conflito — e que a
"constituição" pode ser path-scoped (`applyTo`) em vez de global. A metodologia não exige
um diretório dedicado; exige apenas um lugar para morar.

## Cheat-sheet de invocação

```text
/onion                 # prompt orquestrador
/engineer-start        # prompt (.prompt.md)
@code-reviewer         # agent (.agent.md, via handoffs)
```
