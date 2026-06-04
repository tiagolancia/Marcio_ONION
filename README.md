# Onion — o hub da família

**Uma metodologia, seis ferramentas: a prova de que Spec-as-Code + SDD funcionam em qualquer IDE ou modelo de IA.**

---

## O que é

Este é o **repositório-meta (hub) da família Onion**. Ele conta a história das **6 portas** do Onion — uma para cada ferramenta de IA em que a metodologia foi implementada (Claude Code, Cursor, Antigravity, Zed, Codex, Copilot) — e demonstra, com evidência citável, que a disciplina **Spec-as-Code + Spec-Driven Development** atravessa qualquer plataforma.

O Onion organiza **decisão de negócio**, **execução técnica** e **governança/compliance** em contextos distintos (três dimensões peer), conectados por workflows faseados retomáveis. A tese central deste hub: **a ferramenta é o veículo de entrega, não a metodologia** — trocar de IDE muda *como você invoca*, nunca *a disciplina*.

> O hub é **independente das portas**. Ele mantém um `.claude/` operacional, mas apenas como **tooling do próprio hub** (para gerar e manter esta documentação com Claude Code) — não como "o Onion do Claude". A porta Claude vive em [onion-claude](https://github.com/marciocar/onion-claude).

O Onion **não é produto npm**, **não é distribuído publicamente** e **não tem CLI standalone**.

---

## A família Onion

A mesma metodologia, 6 ferramentas, 6 primitivos nativos:

| Porta | Plataforma | Diretório nativo | Repositório |
|---|---|---|---|
| 🟠 claude | Claude Code | `.claude/` | [onion-claude](https://github.com/marciocar/onion-claude) |
| 🔵 cursor | Cursor 3.6+ | `.cursor/` | [onion-cursor](https://github.com/marciocar/onion-cursor) |
| 🟣 antigravity | Google Antigravity | `.agents/` | [onion-antigravity](https://github.com/marciocar/onion-antigravity) |
| ⚡ zed | Zed | `.agents/` + `.zed/` | [onion-zed](https://github.com/marciocar/onion-zed) |
| 🟢 codex | OpenAI Codex | `.codex/` + `.agents/` | [onion-codex](https://github.com/marciocar/onion-codex) |
| 🐙 copilot | GitHub Copilot + VS Code | `.github/` | [onion-copilot](https://github.com/marciocar/onion-copilot) |

➡️ **A história completa, a matriz de equivalência e os case studies estão em [docs/onion-family/](docs/onion-family/index.md).**

---

## Por que isto importa

Quando o método vive em specs versionadas em Git e em disciplina de processo, **a ferramenta vira intercambiável**. Sem lock-in de IDE ou de modelo; o jeito de trabalhar não morre quando a ferramenta muda. Você reexpressa o mesmo método no dialeto nativo de cada plataforma — não reescreve a metodologia. Ver o argumento completo em [methodology-spine.md](docs/onion-family/methodology-spine.md).

---

## Para quem é

- Squads de **produto, engenharia e compliance** que precisam alinhar prioridade, implementação, qualidade e conformidade.
- Times que sentem **falta de contexto compartilhado** entre quem define o quê, quem entrega o como e quem responde por governança.
- Organizações que querem **padrão sem burocracia** — menos improviso, mais previsibilidade.
- Projetos **novos** (greenfield), **legados** (com engenharia reversa) e **regulados** (ISO 27001, ISO 22301, SOC2, PMBOK).

---

## O que muda no dia a dia

- Menos retrabalho por decisões perdidas ou mal comunicadas.
- **Contexto explícito** antes de cada ação: todo mundo sabe em qual dimensão está trabalhando (produto, engenharia ou compliance).
- **Workflows faseados retomáveis** para especificar, desenvolver, validar e documentar — com sessões persistentes que permitem pausar e continuar.
- Documentação e fluxo de trabalho **mais próximos do que o time realmente faz**.
- Práticas de **configuração e segurança** integradas ao processo (credenciais fora do repositório, templates seguros).

---

## Como funciona em três passos

1. **Definir a intenção** no contexto certo — produto (descoberta e spec), engenharia (implementação e entrega) ou compliance (governança e conformidade).
2. **Executar com apoio** de comandos padronizados e agentes especializados, em ciclos faseados retomáveis (`product/collect→feature` e `engineer/plan→pr-update`).
3. **Validar e registrar** — qualidade, segurança e conhecimento ficam sincronizados para o próximo ciclo.

---

## Próximo passo

Comece pela história da família:

- **[🌐 Família Onion](docs/onion-family/index.md)** — o portal: constelação, matriz de equivalência e case studies das 6 portas.
- **[Matriz de primitivos](docs/onion-family/primitive-mapping-matrix.md)** — a prova lado a lado.
- **[Documentação geral](docs/)** — visão geral e materiais de apoio.
- **[Guia Onion](docs/onion/)** — conceitos e referências operacionais.

Quer contribuir? Veja **[CONTRIBUTING.md](CONTRIBUTING.md)**.

---

## Créditos

O Onion se inspira em ideias de **interface unificada** para orquestração com IA; referência conceitual: [Esperanto, de Luis Novo](https://github.com/lfnovo/esperanto).

---

## Licença

Distribuído sob a licença MIT. Veja [LICENSE](LICENSE).

---

**Onion — contexto certo, decisão melhor, entrega contínua.**
