# O Spine Metodológico — por que Spec-as-Code + SDD são universais

> **Tese:** a ferramenta é o **veículo de entrega**, não a metodologia.
> Trocar de IDE muda *como você invoca*, nunca *a disciplina*.
> As 6 portas do Onion são 6 provas empíricas disso.

Este documento é o argumento. Ele não inventa nada novo — sintetiza o que já está
estabelecido nas KBs canônicas do Onion e mostra por que cada peça é, por construção,
independente de plataforma.

Fontes canônicas (leitura de apoio):
- [Spec-as-Code Strategy](../knowledge-base/concepts/spec-as-code-strategy.md)
- [Spec-Driven Development](../knowledge-base/concepts/spec-driven-development.md)
- [Task Manager Abstraction](../knowledge-base/concepts/task-manager-abstraction.md)

---

## Os 6 pilares da universalidade

### 1. Specs são arquivos Git (`.md`) — agnósticos a IDE

O insumo primário do Onion são **especificações estruturadas em Markdown**, versionadas
em Git. Um arquivo `.md` não tem opinião sobre qual editor o abriu. A hierarquia
Meta-Specs (L0) → Domain (L1) → Feature (L2) → Task (L3) é a mesma em Claude, Cursor,
Zed, Codex, Copilot e Antigravity, porque é só texto + Git.

**Consequência:** qualquer agente de IA capaz de ler arquivos lê uma spec do Onion.
A plataforma é intercambiável; a spec é estável.

### 2. O workflow é o protocolo; a invocação é detalhe de plataforma

O ciclo `descobrir → refinar → aprovar → implementar → validar → manter` é uma
**disciplina**, não um recurso de IDE. O que cada ferramenta faz é oferecer uma sintaxe
para disparar cada fase:

| Mesma fase | Claude | Cursor | Zed | Codex |
|---|---|---|---|---|
| iniciar engenharia | `/engineer:start` | `/engineer-start` | `/onion-engineer-start` | `$engineer-start` |

A frase muda; o passo não. Os workflows faseados-retomáveis (`collect→feature`,
`plan→pr-update`) sobrevivem intactos à troca de host porque descrevem *o trabalho*,
não *o botão*.

### 3. A Task Manager Abstraction prova a tese no eixo de integração

O Onion já demonstra, internamente, que a mesma spec dirige **quatro** gerenciadores de
tarefas diferentes (Jira, ClickUp, Asana, Linear) através de uma única variável
`TASK_MANAGER_PROVIDER`. Isso é a universalidade aplicada às *integrações*: o adapter
muda, o contrato não.

A família Onion estende exatamente esse padrão para o eixo das *ferramentas de IA*:
assim como o provider de tasks é plugável, o **host de IA** é plugável. Mesma ideia,
outra dimensão.

### 4. As 3 dimensões peer são papéis organizacionais, não features de IDE

Produto, Engenharia e Compliance existem na organização independentemente de qual editor
está aberto. O Onion modela esses papéis como dimensões peer e os serve igualmente em
todas as portas. Nenhuma IDE "inventa" compliance; o Onion o carrega consigo via specs e
agentes — em qualquer lugar.

### 5. IA como leitor, humanos como escritores

A divisão de trabalho do Spec-Driven Development é estável: **humanos escrevem specs**,
**a IA lê e executa**. O modelo (Claude Opus, GPT-5.x, Gemini/Antigravity) e o editor
são o motor; a spec é o volante. Trocar o motor não muda para onde o carro vai — isso
está escrito na spec.

Os três níveis de SDD (Spec-First, Spec-Anchored, Spec-as-Source) são escolhas de
*processo*, aplicáveis em qualquer ferramenta.

### 6. Extensibilidade multi-contexto independe de host

Adicionar um novo contexto (vendas, suporte, marketing) é adicionar `docs/<contexto>/` +
agentes — não trocar de plataforma. A arquitetura cresce por documentação e
especialização, dimensões que vivem em Git e portanto viajam com o repositório,
não com o IDE.

---

## A visão multi-IDE — concretizada (por outro caminho)

Em 2025-12 o Onion explorou como diferentes IDEs descobririam um diretório `.onion/`
comum via symlinks ou um loader central
(ver [onion-ide-integration-strategy.md](../knowledge-base/frameworks/onion-ide-integration-strategy.md),
hoje marcado como *superseded*).

A família Onion **realizou aquela visão** — mas por um caminho mais robusto que symlinks:
em vez de um diretório único adaptado por loaders, cada ferramenta recebeu uma **porta
nativa** que fala o dialeto da plataforma (skills, prompts, workflows, subagents `.toml`…)
enquanto preserva a metodologia. O resultado é o que a visão de 2025 buscava — Onion em
qualquer IDE — sem a fragilidade de symlinks ou a dependência de adoção de um padrão
`.onion/` pela indústria.

A lição: **a portabilidade não veio de um formato comum de arquivos, e sim de uma
metodologia comum** expressa em primitivos nativos. É exatamente o que a
[matriz de primitivos](primitive-mapping-matrix.md) torna visível.

---

## Em uma frase

> Spec-as-Code + SDD são universais porque seu substrato é texto versionado e seu núcleo
> é disciplina de processo — duas coisas que nenhuma ferramenta possui e toda ferramenta
> consegue ler. As 6 portas não são 6 produtos diferentes; são **a mesma metodologia
> falando 6 idiomas**.

Veja a prova lado a lado em [primitive-mapping-matrix.md](primitive-mapping-matrix.md)
e a história de cada porta em [case-studies/](case-studies/).
