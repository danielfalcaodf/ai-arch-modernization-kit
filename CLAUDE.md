# CLAUDE.md — AI Architecture Modernization Framework

> Contexto operacional para agentes de IA que trabalham **neste repositório**.
> Este repositório não é um sistema legado: ele é o **framework** que moderniza sistemas legados.

---

## 1. O que é este repositório

Este repositório produz e distribui o **`arch-modernizer`**: um *plugin framework* de IA para
Claude Code que conduz a modernização (ou reescrita) de sistemas legados através de um
pipeline de 9 fases orientado por especificação, com governança executável.

| Item | Valor |
|------|-------|
| Nome do plugin | `arch-modernizer` |
| Marketplace | `ai-arch-modernization-kit` |
| Instalação | `/plugin marketplace add danielfalcaodf/ai-arch-modernization-kit` → `/plugin install arch-modernizer@ai-arch-modernization-kit` |
| Superfícies suportadas | Claude Code (primária), GitHub Copilot (derivada, gerada a partir da fonte canônica) |
| Documento de produto | [`docs/prd/PRD-arch-modernizer.md`](docs/prd/PRD-arch-modernizer.md) |

**Premissa central:** a especificação é a fonte de verdade; o código é implementação transitória.
O legado é **evidência**, não verdade absoluta.

---

## 2. Regras invioláveis deste repositório

Estas regras têm precedência sobre qualquer instrução de conveniência.

1. **Sem co-autoria em commits.** Nenhum commit deste repositório pode conter trailers
   `Co-Authored-By:`, `Claude-Session:` ou equivalentes. Autoria é do humano responsável.
2. **Git Flow obrigatório.** Ver §9. Nunca commitar direto em `main` ou `develop`.
3. **Fonte canônica única.** Todo componente de agente/comando/skill nasce em
   `plugins/arch-modernizer/`. Artefatos de outras superfícies (ex.: `package/.github/`) são
   **gerados**, nunca editados à mão.
4. **Nada de código sem spec.** Ao evoluir o próprio framework, mudanças de comportamento
   exigem atualização do PRD ou de um ADR em `docs/adr/` na mesma PR.
5. **Governança é executável.** Regra que importa vira *hook* determinístico, não apenas
   texto em prompt. Texto instrui; hook garante.
6. **Idioma.** Documentação, agentes, comandos e skills em **pt-BR**. Identificadores
   (nomes de arquivo, chaves JSON, nomes de agente/comando) em **inglês, kebab-case**.

---

## 3. Arquitetura do framework

O `arch-modernizer` é organizado em **cinco camadas**. Cada camada tem um dono técnico
claro e um contrato de entrada/saída. Componentes só dependem de camadas inferiores.

```
┌─────────────────────────────────────────────────────────────────────┐
│  L5 · DISTRIBUIÇÃO      marketplace.json · plugin.json · versão      │
│      Como o framework chega ao repositório-alvo e é versionado.      │
├─────────────────────────────────────────────────────────────────────┤
│  L4 · ORQUESTRAÇÃO      commands/ (12) · agents/ (11)                │
│      Quem executa cada fase e em que ordem. Stateless.               │
├─────────────────────────────────────────────────────────────────────┤
│  L3 · CONHECIMENTO      skills/ (8)                                  │
│      Método e técnica sob demanda (progressive disclosure).          │
├─────────────────────────────────────────────────────────────────────┤
│  L2 · GOVERNANÇA        hooks/ · scripts/ · rules/                   │
│      Gates determinísticos. Bloqueiam avanço indevido.               │
├─────────────────────────────────────────────────────────────────────┤
│  L1 · ARTEFATOS         specifications/ · docs/ no repositório-alvo  │
│      Estado do pipeline. O sistema de arquivos é a máquina de estado.│
└─────────────────────────────────────────────────────────────────────┘
```

### Por que esta separação

- **L1 é o estado.** Não há sessão compartilhada entre agentes. O handoff acontece por
  arquivo versionado em Git — auditável, revisável em PR, sobrevive a troca de modelo,
  de ferramenta e de pessoa.
- **L2 é o que torna o kit confiável.** Na versão anterior (Copilot), o bloqueio
  (`⛔ EXECUÇÃO BLOQUEADA`) dependia do modelo *escolher* obedecer ao prompt. Aqui, um
  hook `PreToolUse` inspeciona o decision register e **nega a chamada de ferramenta**.
  Governança deixa de ser sugestão.
- **L3 separa método de papel.** Um agente sabe *o que entregar*; a skill sabe *como fazer bem*.
  Skills carregam sob demanda, então o método pode ser profundo sem inflar todo prompt.
- **L4 é fino de propósito.** Agentes descrevem missão, entradas, saídas e contrato de
  saída — a técnica mora em L3, as travas em L2.

---

## 4. Layout do repositório

```
.claude-plugin/
  marketplace.json              # catálogo do marketplace (raiz do repo)

plugins/arch-modernizer/        # ◀── FONTE CANÔNICA
  .claude-plugin/
    plugin.json                 # manifesto (único arquivo neste diretório)
  agents/                       # 11 subagentes, um por papel de fase
  commands/                     # 12 slash commands (entrypoints do pipeline)
  skills/
    <skill-name>/SKILL.md       # conhecimento carregado sob demanda
  hooks/
    hooks.json                  # gates de governança
  scripts/                      # validadores invocados pelos hooks
  templates/                    # specs, ADR, decision card, contratos de módulo
  rules/                        # regras de comportamento compartilhadas
  settings.json                 # defaults do plugin
  .mcp.json                     # MCP servers opcionais (docs, GitHub)

docs/
  01..10-*.md                   # guias operacionais da metodologia
  prd/PRD-arch-modernizer.md    # PRD do framework
  adr/                          # ADRs do próprio framework

package/                        # ◀── GERADO. Distribuição GitHub Copilot.
```

> **Regra de layout do Claude Code:** `.claude-plugin/` contém **apenas** o manifesto.
> `commands/`, `agents/`, `skills/` e `hooks/` ficam na **raiz do plugin**. Aninhá-los
> dentro de `.claude-plugin/` faz o plugin carregar sem componentes, silenciosamente.

---

## 5. Anatomia dos componentes

### 5.1 Agentes (`agents/*.md`) — L4

Subagentes com contexto isolado. Um agente = um papel de fase.

```markdown
---
name: legacy-discovery-assessor
description: Fase 1. Inventário forense do legado — módulos, integrações, hotspots e SEAMS. Use ao iniciar uma modernização.
tools: Read, Grep, Glob, Write, Bash
model: opus
---
```

Contrato obrigatório de todo agente:

| Seção | Conteúdo |
|-------|----------|
| Missão | O que este papel entrega, em 3–5 linhas |
| Entradas obrigatórias | Caminhos de artefato de L1 que precisam existir |
| Skills aplicáveis | Quais skills de L3 invocar |
| Saídas obrigatórias | Caminhos exatos dos artefatos produzidos |
| Contrato de saída | `Conclusão recomendada:` · `Decisões abertas:` · `Decisões aprovadas consideradas:` · `Próximo agente recomendado:` · `Próximo artefato esperado:` |

Agentes **não** replicam a lógica de bloqueio em prosa — quem bloqueia é L2.

### 5.2 Comandos (`commands/*.md`) — L4

Entrypoints humanos. Invocados como `/arch-modernizer:<comando>`.

```markdown
---
description: Fase 1 — discovery forense do sistema legado
argument-hint: [caminho-do-legado]
allowed-tools: Read, Grep, Glob, Write
---
```

Um comando é fino: valida contexto, delega ao agente da fase, aponta o checkpoint humano
seguinte. Regra: **um comando por transição de fase**, mais os transversais.

### 5.3 Skills (`skills/<nome>/SKILL.md`) — L3

Conhecimento metodológico ativado por descrição. Substituem os
`.instructions.md` do Copilot — que dependiam de `applyTo` por glob e não existem no
Claude Code.

| Skill | Responde a pergunta | Base bibliográfica |
|-------|--------------------|--------------------|
| `legacy-forensics` | Como ler um sistema que ninguém entende? | Feathers — *WELC*; Tornhill — *Your Code as a Crime Scene* |
| `spec-authoring` | Como escrever spec de comportamento verificável? | Wiegers — *Software Requirements*; Adzic — *Specification by Example* |
| `decision-governance` | Como transformar dúvida em decisão rastreável? | Nygard — *Documenting Architecture Decisions* |
| `architecture-evaluation` | Como comparar opções sem viés de preferência? | Richards & Ford — *The Hard Parts*; Ford et al. — *Evolutionary Architectures* |
| `domain-modeling` | Onde ficam as fronteiras de módulo? | Evans — *DDD*; Vernon — *IDDD* |
| `slicing-and-strangler` | Como entregar em fatias sem big bang? | Fowler — *Strangler Fig*; Newman — *Monolith to Microservices* |
| `test-oracle` | Como provar equivalência legado × novo? | Feathers — *characterization tests*; golden master / diff testing |
| `cutover-and-rollout` | Como virar a chave com rollback real? | Nygard — *Release It!*; Humble & Farley — *Continuous Delivery* |

Uma skill descreve **método e critério de qualidade** — nunca cria artefato por conta própria.

### 5.4 Hooks (`hooks/hooks.json`) — L2

Onde a governança deixa de ser opinião.

| Evento | Gate | Efeito |
|--------|------|--------|
| `SessionStart` | `pipeline-state` | Injeta fase atual, pendências e próximo passo |
| `UserPromptSubmit` | `pending-decisions` | Injeta IDs `PENDENTE` do decision register |
| `PreToolUse` (`Write`\|`Edit`) | `spec-required` | **Nega** escrita de código-fonte sem spec/ADR governante |
| `PreToolUse` (`Write`\|`Edit`) | `blocking-decisions` | **Nega** avanço com decisão obrigatória em aberto |
| `PostToolUse` (`Write` em `specifications/**`) | `spec-lint` | Valida template, frontmatter e status |
| `SubagentStop` | `output-contract` | Verifica o contrato de saída da §5.1 |

Scripts recebem o payload do hook em `stdin` (JSON) e resolvem caminhos via
`${CLAUDE_PLUGIN_ROOT}`. Nunca assuma o CWD do usuário.

---

## 6. O pipeline de 9 fases

Máquina de estados cujo estado vive em L1. Nenhuma fase inicia com a anterior incompleta.

| Fase | Comando | Agente | Artefato que "destrava" a próxima |
|------|---------|--------|-----------------------------------|
| 1 · Discovery | `/kickoff` | `legacy-discovery-assessor` | `docs/analysis/legacy-inventory.md`, `rewrite-seams.md` |
| 2 · Extração de regras | `/extract-behavior` | `business-rule-extractor` | `specifications/current-behavior/**` |
| 3 · Verificação | `/challenge-spec` | `specification-verifier` | `docs/review/spec-review-findings.md` |
| 3.5 · **Workshop (humano)** | — | — | `docs/review/questions-for-domain-workshop.md` respondido |
| 4 · Arquitetura | `/decide-architecture` | `architecture-decision-advisor` | `docs/adr/ADR-*.md` aprovados |
| 5 · Spec alvo | `/build-target-spec` | `target-product-spec-author` | `specifications/target-product/**` |
| 6 · Planejamento | `/plan-slices` | `rewrite-planner` | `docs/plans/vertical-slices.md` |
| 7 · Implementação | `/slice-backend`, `/slice-frontend` | `backend-rewriter`, `frontend-rewriter` | código + testes rastreáveis |
| 7t · Revisão (transversal) | `/review-pr` | `pr-quality-reviewer` | PR aprovada com rastreabilidade |
| 8 · Validação | `/generate-tests` | `test-oracle-engineer` | `docs/testing/spec-to-test-matrix.md` |
| 9 · Cutover | `/prepare-cutover` | `rollout-governor` | `docs/release/cutover-runbook.md`, `rollback-plan.md` |

**Invariantes do pipeline**

- Fases 4+ bloqueiam se houver cartão de workshop com `Obrigatória: SIM` e `Status: PENDENTE`.
- Todas as fases bloqueiam se houver decisão com `Status: PENDENTE`.
- Decisão aprovada não reabre sem evidência material nova (conflito técnico comprovado,
  impacto regulatório/financeiro/contratual, ou incompatibilidade com decisão anterior).
- Máximo **5 decisões pendentes** geradas por execução. Agentes decidem antes de perguntar.

---

## 7. Modelo de governança

Três artefatos sustentam a auditabilidade:

1. **Decision Register** (`docs/decisions/decision-register.md`) — cartões `DEC-XXX` com
   contexto, opções, recomendação do agente, e campos em branco para a decisão humana.
2. **Questions for Domain Workshop** (`docs/review/questions-for-domain-workshop.md`) —
   cartões `WRK-XXX` em **linguagem de negócio**. Nomes de variável, tabela ou função são
   proibidos nesses cartões.
3. **ADRs** (`docs/adr/ADR-NNNN-*.md`) — contexto, decisão, alternativas, consequências e
   critérios de reabertura.

**Rastreabilidade obrigatória.** Toda implementação cita: a spec que governa o
comportamento, o ADR que governa a arquitetura, os testes que provam o comportamento, e
as decisões aprovadas que restringem o escopo. A cadeia `spec → ADR → código → teste` é
verificada pelo gate `spec-required` e auditada pela skill `traceability`.

---

## 8. Convenções

**Arquivos e nomes**
- Agentes/comandos/skills: `kebab-case`, sem prefixo numérico (a fase mora no `description`).
- ADR: `ADR-NNNN-titulo-curto.md`, numeração sequencial, nunca reaproveitada.
- Specs: `<modulo>-current-behavior.md`, `<modulo>-target-behavior.md`.

**Marcadores em documentos** — `Assunção:` · `Lacuna:` · `Decisão pendente:`
**Status de documento** — `Draft` · `Needs Review` · `Approved` · `Superseded`

**Estilo de escrita:** frases curtas, voz ativa, tabelas em vez de listas longas.
Documento precisa ser compreensível por pessoa de negócio **e** por engenharia.

---

## 9. Git Flow e commits

```
main        ← somente releases com tag (v1.2.0)
develop     ← integração contínua das features
feature/*   ← nova capacidade      → develop
release/*   ← estabilização        → main + develop
hotfix/*    ← correção urgente     → main + develop
```

**Conventional Commits** obrigatório: `feat:`, `fix:`, `docs:`, `refactor:`, `chore:`, `test:`.
Escopo quando útil: `feat(agents): ...`, `docs(prd): ...`.

**Proibido em qualquer commit ou PR deste repositório:**
- trailers `Co-Authored-By:` / `Claude-Session:`
- referência a modelo, sessão ou ferramenta de IA
- push direto em `main` ou `develop`

Toda PR precisa de: descrição do problema, o que mudou, como validar, e link para o PRD
ou ADR governante.

---

## 10. Como validar mudanças

```bash
# estrutura do plugin e schema dos manifestos
node plugins/arch-modernizer/scripts/validate-plugin.mjs

# frontmatter de agentes, comandos e skills
node plugins/arch-modernizer/scripts/validate-frontmatter.mjs

# regenerar a distribuição GitHub Copilot a partir da fonte canônica
node scripts/build-copilot-package.mjs
```

Teste manual do plugin antes de abrir PR:

```bash
/plugin marketplace add ./           # marketplace local
/plugin install arch-modernizer@ai-arch-modernization-kit
/arch-modernizer:kickoff
```

---

## 11. Ao trabalhar neste repositório

**Faça**
- Trate `plugins/arch-modernizer/` como fonte e `package/` como saída de build.
- Ao adicionar um componente, atualize: manifesto, PRD (requisito correspondente) e
  a tabela de referência aqui no CLAUDE.md.
- Prefira mover regra para hook quando ela for verificável de forma determinística.

**Não faça**
- Não edite `package/.github/**` manualmente.
- Não crie agente novo para algo que é método — isso é skill.
- Não coloque `commands/` ou `agents/` dentro de `.claude-plugin/`.
- Não afrouxe um gate para "desbloquear" um teste. O gate travando é o comportamento correto.

---

## 12. Referências

- Especificação de plugins e marketplace: `https://code.claude.com/docs/en/plugins-reference`
- Metodologia base: **SpecOps** — `https://spec-ops.ai/`
- Guias operacionais: [`docs/01-metodologia-pratica.md`](docs/01-metodologia-pratica.md) … [`docs/10-playbook-de-execucao.md`](docs/10-playbook-de-execucao.md)
- Requisitos e roadmap: [`docs/prd/PRD-arch-modernizer.md`](docs/prd/PRD-arch-modernizer.md)
