# Matriz de Equivalência de Primitivos — Família Onion

> **O artefato-prova.** Uma linha por conceito do Onion, uma coluna por ferramenta.
> Leia na horizontal: o **conceito** é o mesmo em todas; só muda o **primitivo nativo**
> e a **sintaxe de invocação** de cada plataforma.
>
> Contagens verificadas nos repositórios reais em 2026-06-04
> (`find … -name 'SKILL.md' | wc -l`, etc.).

---

## 🧅 O que MUDA por ferramenta (o primitivo nativo)

| Conceito Onion | 🟠 Claude Code | 🔵 Cursor | 🟣 Antigravity | ⚡ Zed | 🟢 Codex | 🐙 Copilot |
|---|---|---|---|---|---|---|
| **Diretório nativo** | `.claude/` | `.cursor/` | `.agents/` | `.agents/` + `.zed/` | `.codex/` + `.agents/` | `.github/` |
| **Comando** (a ação faseada) | `commands/**/*.md` | skills (`<nome>/SKILL.md`) | workflows (`*.md` flat) | skills (`onion-*`) | skills (`<slug>/SKILL.md`) | prompts (`*.prompt.md`) |
| **Agente** (o especialista) | `agents/**/*.md` | subagents (flat `*.md`) | personas em `AGENTS.md` + skills | specialists + `spawn_agent` | subagents (`*.toml`) | agents (`*.agent.md`) |
| **Constituição/Regras** | `CLAUDE.md` + skills | rules (`*.mdc`) | rules (`*.md`) | `AGENTS.md` + `settings.json` | `AGENTS.md` + rules Starlark | `copilot-instructions.md` + `instructions/` |
| **Configuração** | `settings.json` | `mcp.json` | `mcp_config` (`~/.gemini/`) | `.zed/settings.json` | `config.toml` | `.vscode/{mcp,settings}.json` |
| **Invocar comando** | `/cat:cmd` | `/skill` | `/cat-cmd` | `/onion-cat-cmd` | `$skill` | `/cat-cmd` |
| **Invocar agente** | `@agent` | `@agent` | Agent Manager | `spawn_agent` | `@agent` | `@agent` |
| **Sessões/estado** | `.claude/sessions/` | `.cursor/sessions/` | Artifacts + `docs/sessions/` | `.agents/onion/sessions/` | `.codex/sessions/` | `.onion-sessions/` |
| **Hooks** | — | `hooks.json` + scripts | `hooks.json` | instrução (sem hook nativo) | `hooks.json` | — |

### Inventário por ferramenta (números reais)

| Métrica | Claude | Cursor | Antigravity | Zed | Codex | Copilot |
|---|---|---|---|---|---|---|
| Comandos / skills / workflows / prompts | 78 commands | 83 skills | 78 workflows | 81 skills | 82 skills | 78 prompts |
| Agentes / specialists / subagents | 49 | 49 | personas + skills | 49 specialists | 49 subagents | 49 agents |
| Regras (arquivos dedicados) | CLAUDE.md + 4 skills | 4 `.mdc` | 4 `.md` | AGENTS.md | AGENTS.md + Starlark | 3 instructions |

> A variação de 78↔83 em "comandos" é puro detalhe de empacotamento (alguns ports
> promovem fragmentos `common/` a skills, ou achatam categorias). O **conjunto de
> capacidades é o mesmo**; o que muda é como cada plataforma agrupa e nomeia.

---

## 🔒 O que NÃO muda em ferramenta nenhuma (a metodologia)

Esta é a outra metade da prova. Independente da plataforma, **todas** as portas mantêm:

| Invariante | Descrição | Igual em |
|---|---|---|
| **3 dimensões peer** | Produto · Engenharia · Compliance/governança, em pé de igualdade | 6/6 |
| **Workflow de produto faseado** | `collect → refine → spec → feature` (retomável) | 6/6 |
| **Workflow de engenharia faseado** | `plan → start → work → pre-pr → pr → pr-update` (retomável) | 6/6 |
| **Task Manager Abstraction** | Mesma spec → Jira / ClickUp / Asana / Linear via `TASK_MANAGER_PROVIDER` | 6/6 |
| **Padrões de idioma** | Código/commits em inglês; docs/UX/comentários em pt-BR | 6/6 |
| **Knowledge bases** | `docs/knowledge-base/` consumível por IA | 6/6 |
| **Meta-specs (constituição L0)** | `docs/meta-specs/` + validação por gate-keeper | 6/6 |
| **Spine Spec-as-Code + SDD** | Specs versionadas em Git como fonte de verdade | 6/6 |

> Evidência adicional: os parágrafos de abertura dos READMEs das 6 portas são
> **quase idênticos** — só troca o nome da plataforma e o diretório. A história é a mesma
> porque a metodologia é a mesma.

---

## Como ler esta matriz

- **Na horizontal** → "este conceito existe em toda ferramenta; eis o nome nativo dele aqui".
- **Na vertical** → "dentro desta ferramenta, eis o vocabulário completo do Onion".
- **A linha divisória** entre as duas tabelas É a tese: acima dela, mecânica de plataforma; abaixo dela, metodologia universal.

Para a história completa de cada porta, veja os [case studies](case-studies/).
Para o argumento de *por quê* isto funciona, veja [methodology-spine.md](methodology-spine.md).
