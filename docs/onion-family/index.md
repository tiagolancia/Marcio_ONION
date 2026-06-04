# 🌐 A Família Onion — uma metodologia, seis ferramentas

> **A ferramenta é o veículo de entrega, não a metodologia.**
> Specs são arquivos `.md` versionados em Git; o workflow
> (`descobrir → refinar → aprovar → implementar → validar → manter`) é o protocolo.
> Trocar de IDE muda *como você invoca*, nunca *a disciplina*.
> **As 6 portas do Onion são 6 provas de que Spec-as-Code + SDD são universais.**

Este é o **hub** da família Onion. Ele não é o "Onion do Claude" nem o "Onion do Cursor" —
é o repositório-meta que conta a história de todas as portas e demonstra, com evidência
citável, que a metodologia atravessa qualquer ferramenta ou modelo de IA.

---

## A constelação

| Porta | Plataforma | Diretório nativo | Repositório | Case study |
|---|---|---|---|---|
| 🟠 **claude** | Claude Code (Anthropic) | `.claude/` | [onion-claude](https://github.com/marciocar/onion-claude) | [↗](case-studies/onion-claude.md) |
| 🔵 **cursor** | Cursor 3.6+ | `.cursor/` | [onion-cursor](https://github.com/marciocar/onion-cursor) | [↗](case-studies/onion-cursor.md) |
| 🟣 **antigravity** | Google Antigravity | `.agents/` | [onion-antigravity](https://github.com/marciocar/onion-antigravity) | [↗](case-studies/onion-antigravity.md) |
| ⚡ **zed** | Zed | `.agents/` + `.zed/` | [onion-zed](https://github.com/marciocar/onion-zed) | [↗](case-studies/onion-zed.md) |
| 🟢 **codex** | OpenAI Codex (GPT-5.x) | `.codex/` + `.agents/` | [onion-codex](https://github.com/marciocar/onion-codex) | [↗](case-studies/onion-codex.md) |
| 🐙 **copilot** | GitHub Copilot + VS Code | `.github/` | [onion-copilot](https://github.com/marciocar/onion-copilot) | [↗](case-studies/onion-copilot.md) |

> A porta **claude** foi a origem histórica — o Onion nasceu em `.claude/` e de lá derivou
> para todas as outras. Hoje é uma porta peer; este hub (`onion`) é independente das seis.

```mermaid
graph TD
    HUB["🌐 onion (hub)<br/>metodologia + história"]
    CLAUDE["🟠 claude<br/>.claude/ — origem"]
    CURSOR["🔵 cursor<br/>.cursor/"]
    ANTI["🟣 antigravity<br/>.agents/"]
    ZED["⚡ zed<br/>.agents/ + .zed/"]
    CODEX["🟢 codex<br/>.codex/ + .agents/"]
    COPILOT["🐙 copilot<br/>.github/"]

    HUB -.conta a história de.-> CLAUDE
    HUB -.conta a história de.-> CURSOR
    HUB -.conta a história de.-> ANTI
    HUB -.conta a história de.-> ZED
    HUB -.conta a história de.-> CODEX
    HUB -.conta a história de.-> COPILOT

    CLAUDE ==>|derivou| CURSOR
    CLAUDE ==>|derivou| ANTI
    CLAUDE ==>|derivou| ZED
    CLAUDE ==>|derivou| CODEX
    CLAUDE ==>|derivou| COPILOT

    classDef hub fill:#1e293b,stroke:#94a3b8,color:#fff;
    classDef port fill:#0f172a,stroke:#475569,color:#e2e8f0;
    class HUB hub;
    class CLAUDE,CURSOR,ANTI,ZED,CODEX,COPILOT port;
```

*Metodologia idêntica em todos os nós; só muda o primitivo nativo de cada plataforma.*

---

## O que é idêntico × o que muda

| ✅ Idêntico em todas (a metodologia) | 🔧 Muda por ferramenta (o primitivo) |
|---|---|
| 3 dimensões peer (produto · engenharia · compliance) | Diretório nativo (`.claude/`, `.cursor/`, `.agents/`, `.github/`…) |
| Workflows faseados retomáveis (`collect→feature`, `plan→pr-update`) | Nome do "comando" (command · skill · workflow · prompt) |
| Task Manager Abstraction (Jira/ClickUp/Asana/Linear) | Nome do "agente" (agent · subagent · specialist · persona) |
| Padrões de idioma (código EN, docs pt-BR) | Formato da constituição (`CLAUDE.md` · `.mdc` · `AGENTS.md` · Starlark) |
| Knowledge bases + meta-specs (L0) | Sintaxe de invocação (`/cat:cmd` · `/skill` · `$skill` · `spawn_agent`) |
| Spine Spec-as-Code + SDD | Modelo de IA por baixo (Claude · GPT-5.x · Gemini/Antigravity) |

---

## Como navegar

1. **A prova em uma tabela** → [primitive-mapping-matrix.md](primitive-mapping-matrix.md)
   — todos os conceitos × todas as ferramentas, lado a lado.
2. **O argumento** → [methodology-spine.md](methodology-spine.md)
   — por que isto funciona, em 6 pilares.
3. **As histórias** → [case-studies/](case-studies/)
   — uma página por porta: o que mudou, o que ficou, qual a lição.

---

## Por que isto importa

A maioria das discussões sobre "qual IDE de IA usar" trata a ferramenta como se fosse a
metodologia. A família Onion mostra o contrário: quando o método está em specs versionadas
e em disciplina de processo, **a ferramenta vira intercambiável**. Você não reescreve seu
jeito de trabalhar a cada nova IDE — você reexpressa o mesmo método no dialeto nativo dela.

Isso é liberdade de fornecedor (sem lock-in de IDE ou modelo), continuidade de equipe
(o método não morre quando a ferramenta muda) e uma base honesta para avaliar ferramentas
pelo que de fato diferencia: ergonomia, modelo, velocidade — não "qual delas tem
metodologia". A metodologia você já traz no repositório.
