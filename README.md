<div align="center">

# 🧅 Onion · o hub da família

### Uma metodologia, seis ferramentas — a prova de que **Spec-as-Code + SDD** funcionam em qualquer IDE ou modelo de IA.

[![Licença: MIT](https://img.shields.io/github/license/marciocar/onion?color=success)](LICENSE)
![Tipo](https://img.shields.io/badge/tipo-Hub_/_Meta-8A2BE2)
![Metodologia](https://img.shields.io/badge/metodologia-Spec--as--Code_%2B_SDD-blue)
![Portas](https://img.shields.io/badge/portas-6_ferramentas-success)

**[O que é](#-o-que-é) · [Contexto](#-arquitetura-de-contexto) · [Família Onion](#-família-onion) · [Por que importa](#-por-que-importa) · [Documentação](#-documentação) · [Contribuir](#-contribuir)**

</div>

---

> [!NOTE]
> Este é o **hub** da família Onion — o repositório-meta que conta a história das 6 portas e prova a universalidade do método. Não é "o Onion do Claude" (essa é a porta **[onion-claude](https://github.com/marciocar/onion-claude)**); o `.claude/` aqui é apenas _tooling_ para manter esta documentação.

## 🎯 O que é

O **Onion** organiza **produto**, **engenharia** e **governança/compliance** no mesmo ritmo — três dimensões peer conectadas por workflows faseados retomáveis. Ele nasceu em Claude Code e foi **portado para 6 ferramentas de IA**, cada uma falando seu primitivo nativo.

Este hub reúne todas as portas e demonstra, com evidência citável, a tese central:

> **A ferramenta é o veículo de entrega, não a metodologia.** Specs são arquivos `.md` versionados em Git; o workflow (`descobrir → refinar → aprovar → implementar → validar → manter`) é o protocolo. Trocar de IDE muda _como você invoca_, nunca _a disciplina_.

## 🌐 Família Onion

| Porta | Plataforma | Repositório |
|---|---|---|
| 🌐 **onion (hub)** | a história de todas | **◀ você está aqui** |
| 🟠 claude | Claude Code | [onion-claude](https://github.com/marciocar/onion-claude) |
| 🔵 cursor | Cursor | [onion-cursor](https://github.com/marciocar/onion-cursor) |
| 🟣 antigravity | Google Antigravity | [onion-antigravity](https://github.com/marciocar/onion-antigravity) |
| ⚡ zed | Zed | [onion-zed](https://github.com/marciocar/onion-zed) |
| 🟢 codex | OpenAI Codex | [onion-codex](https://github.com/marciocar/onion-codex) |
| 🐙 copilot | GitHub Copilot + VS Code | [onion-copilot](https://github.com/marciocar/onion-copilot) |

➡️ A história de cada porta está em **[docs/onion-family/case-studies/](docs/onion-family/case-studies/)**, e a prova lado a lado na **[matriz de primitivos](docs/onion-family/primitive-mapping-matrix.md)**.

## ⚡ Por que importa

Quando o método vive em specs versionadas em Git e em disciplina de processo, **a ferramenta vira intercambiável**:

- **Sem lock-in** de IDE ou de modelo de IA.
- **Continuidade de equipe** — o jeito de trabalhar não morre quando a ferramenta muda.
- Você **reexpressa** o mesmo método no dialeto nativo de cada plataforma, em vez de reescrevê-lo.

O argumento completo, em 6 pilares, está no **[spine metodológico](docs/onion-family/methodology-spine.md)**.

## 🏛️ Arquitetura de contexto

A especialidade do Onion é **transformar conhecimento bruto em contexto estruturado** — a estratégia que ele aplica em qualquer projeto, em qualquer porta. O conhecimento é separado em **três contextos peer** + uma **base de conhecimento reutilizável**, tudo em Markdown versionado no Git. É essa a matéria-prima que a IA lê para gerar e manter código com qualidade: o núcleo do **Spec-as-Code**.

| Contexto | O que captura | Gerado por |
|---|---|---|
| 💼 **Negócio** · [`docs/business-context/`](docs/business-context/) | clientes, mercado, produto, estratégia e comunicação | `/docs:build-business-docs` |
| ⚙️ **Técnica** · [`docs/technical-context/`](docs/technical-context/) | codebase, arquitetura (C4/ADR), decisões e workflows técnicos | `/docs:build-tech-docs` |
| 🛡️ **Compliance** · [`docs/compliance-context/`](docs/compliance-context/) | frameworks regulatórios, segurança, continuidade e governança (ISO 27001/22301, SOC2, PMBOK) | `/docs:build-compliance-docs` |
| 📚 **Knowledge Base** · [`docs/knowledge-base/`](docs/knowledge-base/) | conceitos, frameworks, padrões e ferramentas reutilizáveis entre projetos | `/meta:create-knowledge-base` |

> Os três contextos alimentam a hierarquia de specs (**L0 meta-specs → L1 domínio → L2 feature → L3 task**); a Knowledge Base é a camada de referência que sustenta a autoria deles. **As specs são a fonte de verdade; o código é a saída gerada.**

Aprofunde: **[Spec-as-Code Strategy](docs/knowledge-base/concepts/spec-as-code-strategy.md)** · **[Spec-Driven Development](docs/knowledge-base/concepts/spec-driven-development.md)** · **[Spine metodológico](docs/onion-family/methodology-spine.md)**.

## 📚 Documentação

- **[🌐 Portal da Família Onion](docs/onion-family/index.md)** — constelação, tese e navegação
- **[Matriz de Equivalência de Primitivos](docs/onion-family/primitive-mapping-matrix.md)** — o que muda × o que é invariante
- **[Spine Metodológico](docs/onion-family/methodology-spine.md)** — por que a metodologia é universal
- **[Índice geral de docs](docs/INDEX.md)** · **[Guia Onion](docs/onion/)**

<details>
<summary><b>Mais: as três dimensões e os workflows faseados</b></summary>

<br>

**Para quem é** — squads de produto, engenharia e compliance que precisam alinhar prioridade, implementação, qualidade e conformidade; times que sentem falta de contexto compartilhado; organizações que querem padrão sem burocracia; projetos novos, legados ou regulados (ISO 27001, ISO 22301, SOC2, PMBOK).

**Como funciona em três passos**

1. **Definir a intenção** no contexto certo — produto (descoberta e spec), engenharia (implementação e entrega) ou compliance (governança e conformidade).
2. **Executar com apoio** de comandos padronizados e agentes especializados, em ciclos faseados retomáveis (`product/collect→feature` e `engineer/plan→pr-update`).
3. **Validar e registrar** — qualidade, segurança e conhecimento ficam sincronizados para o próximo ciclo.

</details>

## 🤝 Contribuir

Veja **[CONTRIBUTING.md](CONTRIBUTING.md)**.

## 📄 Licença

Distribuído sob a licença **MIT** — veja **[LICENSE](LICENSE)**.

O Onion se inspira em ideias de **interface unificada** para orquestração com IA; referência conceitual: [Esperanto, de Luis Novo](https://github.com/lfnovo/esperanto).

<div align="center"><sub>🧅 Onion — contexto certo, decisão melhor, entrega contínua.</sub></div>
