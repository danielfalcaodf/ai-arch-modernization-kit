# Como o kit funciona — Guia operacional completo

## O que é este kit

Este é um kit de **rewrite arquitetural orientado por especificação**, operado por agentes de IA dentro do GitHub Copilot / VS Code.

Ele conduz o processo completo de modernização de um sistema legado — da análise forense inicial até o rollout em produção — garantindo rastreabilidade, governança e validação humana em cada etapa.

**A especificação é a fonte de verdade. O código é implementação transitória.**

---

## Para quem é

| Público | Papel no kit |
|---------|-------------------|
| **Tech Lead / Arquiteto** | Conduz o pipeline, revisa artefatos, aprova decisões |
| **Product Owner / Stakeholder** | Responde perguntas de domínio no workshop, aprova specs e decisões |
| **Engenheiro(a) de software** | Executa prompts de implementação e testes, revisa PRs |
| **Agentes de IA** | Executam análise, extração, validação, planejamento e implementação |

---

## Visão geral do pipeline

```
Fase 1  →  Fase 2  →  Fase 3  →  Workshop  →  Fase 4  →  Fase 5  →  Fase 6  →  Fase 7  →  Fase 8  →  Fase 9
Discovery  Extração   Verificação   Humano    Arquitetura  Spec Alvo  Planejamento  Código     Testes    Rollout
```

Cada fase produz artefatos específicos que a fase seguinte consome.
**Nenhuma fase pode iniciar se a anterior tiver decisões pendentes.**

---

## Fases detalhadas

### Fase 1 — Discovery forense do legado
| Item | Detalhe |
|------|---------|
| **Agente** | `01-legacy-discovery-assessor` |
| **Prompt** | `/rewrite-kickoff` |
| **Objetivo** | Mapear módulos, integrações, hotspots, riscos e pontos de corte (SEAMS) |
| **Artefatos gerados** | `docs/analysis/legacy-inventory.md`, `integration-map.md`, `maintenance-hotspots.md`, `rewrite-seams.md` |
| **Bloqueio** | Decisões pendentes no `decision-register.md` |
| **Checkpoint** | Humano valida inventário e ordem de SEAMS |

### Fase 2 — Extração de regras de negócio
| Item | Detalhe |
|------|---------|
| **Agente** | `02-business-rule-extractor` |
| **Prompt** | `/extract-current-behavior` (1x por módulo) |
| **Objetivo** | Extrair regras, fluxos, exceções e contratos módulo a módulo |
| **Artefatos gerados** | `specifications/current-behavior/<modulo>-*.md`, `_module-dependency-map.md`, `_migration-risk-matrix.md` |
| **Bloqueio** | Artefatos da Fase 1 ausentes ou decisões pendentes |
| **Checkpoint** | Humano valida cobertura de todos os módulos |

### Fase 3 — Verificação de especificações
| Item | Detalhe |
|------|---------|
| **Agente** | `03-specification-verifier` |
| **Prompt** | `/challenge-spec` |
| **Objetivo** | Desafiar specs, identificar lacunas, consolidar perguntas para workshop |
| **Artefatos gerados** | `docs/review/spec-review-findings.md`, `spec-gaps-checklist.md`, `questions-for-domain-workshop.md` (consolidado) |
| **Bloqueio** | Specs da Fase 2 ausentes ou decisões pendentes |
| **Checkpoint** | Humano conduz workshop de domínio |

### Workshop de domínio (etapa humana obrigatória)
| Item | Detalhe |
|------|---------|
| **Quem conduz** | PO, tech lead ou facilitador |
| **O que usa** | `docs/review/questions-for-domain-workshop.md` |
| **O que preenche** | Cada cartão de pergunta: campo Resposta, Status, Quem respondeu, Data |
| **Regra** | Cartões com `Obrigatória: SIM` devem ter `Status: RESPONDIDA` antes de avançar |

### Fase 4 — Decisão de arquitetura e stack
| Item | Detalhe |
|------|---------|
| **Agente** | `04-architecture-decision-advisor` |
| **Prompt** | `/decide-architecture` |
| **Objetivo** | Comparar 3+ opções de arquitetura/stack e recomendar com base em evidências |
| **Input opcional** | `docs/decisions/stakeholder-architecture-input.md` (dores, restrições, preferências) |
| **Artefatos gerados** | `docs/adr/ADR-0001-*.md`, `ADR-0002-*.md`, `specifications/target-architecture/system-architecture.md`, `module-boundaries.md`, `architecture-option-matrix.md` |
| **Bloqueio** | Perguntas obrigatórias pendentes no workshop ou decisões pendentes |
| **Checkpoint** | Humano aprova ADRs formalmente |

### Fase 5 — Especificação do produto alvo
| Item | Detalhe |
|------|---------|
| **Agente** | `05-target-product-spec-author` |
| **Prompt** | `/build-target-product-spec` (1x por módulo) |
| **Objetivo** | Definir o que será mantido, corrigido, removido ou redesenhado |
| **Artefatos gerados** | `specifications/target-product/<modulo>-target-behavior.md`, `intentional-changes.md`, `compatibility-decisions.md`, `system-scope.md` |
| **Bloqueio** | ADRs não aprovados ou decisões pendentes |
| **Checkpoint** | PO/product owner assina specs dos módulos críticos |

### Fase 6 — Planejamento do rewrite
| Item | Detalhe |
|------|---------|
| **Agente** | `06-rewrite-planner` |
| **Prompt** | `/plan-rewrite-slices` |
| **Objetivo** | Definir fatias verticais, roadmap, ordem, critérios de pronto e cutover |
| **Artefatos gerados** | `docs/plans/rewrite-roadmap.md`, `vertical-slices.md`, `dependency-map.md`, `cutover-strategy.md`, `definition-of-done.md` |
| **Bloqueio** | Specs alvo ou decisões pendentes |
| **Checkpoint** | Time aprova plano, ordem de fatias e estratégia de cutover |

### Fase 7 — Implementação por fatias
| Item | Detalhe |
|------|---------|
| **Agentes** | `07a-backend-rewriter`, `07b-frontend-rewriter`, `07t-pr-quality-reviewer` |
| **Prompts** | `/bootstrap-backend-slice`, `/bootstrap-frontend-slice`, `/review-pr-against-spec` |
| **Objetivo** | Implementar fatias end-to-end com rastreabilidade a spec e ADR |
| **Artefatos gerados** | Código + `docs/implementation/<fatia>-*.md` |
| **Bloqueio** | Spec da fatia ausente ou decisões pendentes |
| **Checkpoint** | PR revisada pelo `07t-pr-quality-reviewer` antes de merge |

### Fase 8 — Testes orientados por spec
| Item | Detalhe |
|------|---------|
| **Agente** | `08-test-oracle-engineer` |
| **Prompt** | `/generate-tests-from-spec` |
| **Objetivo** | Gerar testes a partir da spec, documentar diferenças legado vs. novo |
| **Artefatos gerados** | `docs/testing/spec-to-test-matrix.md`, `legacy-vs-modern-diff-log.md`, `test-strategy.md` |
| **Bloqueio** | Specs de target-product ou decisões pendentes |
| **Checkpoint** | Time aprova diff-log de diferenças intencionais |

### Fase 9 — Rollout e desligamento do legado
| Item | Detalhe |
|------|---------|
| **Agente** | `09-rollout-governor` |
| **Prompt** | `/prepare-cutover` |
| **Objetivo** | Preparar cutover, rollback, checklists e critérios de desligamento |
| **Artefatos gerados** | `docs/release/release-readiness-checklist.md`, `cutover-runbook.md`, `rollback-plan.md`, `legacy-decommission-checklist.md` |
| **Bloqueio** | Artefatos de teste e cutover ausentes ou decisões pendentes |
| **Checkpoint** | **Aprovação final antes do cutover. Rollback obrigatório < 30 min.** |

---

## Mecanismos de governança

### Decision Register
Arquivo: `docs/decisions/decision-register.md`

- Todo agente lê este arquivo antes de iniciar.
- Se houver itens com `Status = PENDENTE`, o agente **bloqueia**.
- Decisões são propostas pelo agente com recomendação e opções.
- O humano decide preenchendo: Decisão do revisor, Status, Responsável, Data.
- Decisões aprovadas não podem ser reabertas sem evidência material nova.

### Questions for Domain Workshop
Arquivo: `docs/review/questions-for-domain-workshop.md`

- Perguntas categorizadas: R (regra crítica), C (compatibilidade), A (ambiguidade), G (governança), E (expectativa).
- Cartões com `Obrigatória: SIM` e `Status: PENDENTE` bloqueiam **todos** os agentes da fase seguinte.
- O workshop é conduzido principalmente entre a Fase 3 e a Fase 4, mas novas perguntas podem surgir em fases posteriores.

### Cartão de Decisão
Template: `docs/templates/decision-card-template.md`

- Formato compacto para propor decisões bloqueantes.
- Sempre acompanhado de recomendação e opções objetivas.
- O resultado é registrado na tabela do decision-register.

---

## Regras de comportamento dos agentes

1. **Decidir antes de perguntar** — agentes propõem conclusões recomendadas, não listas de dúvidas.
2. **Máximo 3-5 decisões bloqueantes** por execução.
3. **Respeitar decisões anteriores** — não reabrir sem evidência material nova.
4. **Toda saída deve informar**: conclusão recomendada, decisões abertas, próximo agente, próximo artefato.
5. **Bloquear antes de continuar** — se faltar artefato ou houver decisão pendente.

---

## Como começar

1. Copie o conteúdo da pasta `package/` para o repositório do projeto de rewrite.
2. Preencha `docs/decisions/stakeholder-architecture-input.md` (opcional mas recomendado).
3. Abra o VS Code com GitHub Copilot habilitado.
4. Execute `/rewrite-kickoff` apontando para o repositório do sistema legado.
5. Siga o pipeline fase a fase, resolvendo checkpoints humanos entre cada etapa.

---

## Estrutura de pastas do projeto

```
.github/
  agents/           → Definições dos agentes de IA
  prompts/          → Prompt files executáveis
  instructions/     → Instruções contextuais por tipo de arquivo
  ISSUE_TEMPLATE/   → Templates de issues para rewrite e spec change
  workflows/        → GitHub Actions para qualidade de spec

docs/
  analysis/         → Artefatos de discovery (gerados na Fase 1)
  decisions/        → Decision register (usado em todas as fases)
  review/           → Achados de review e perguntas para workshop
  adr/              → Architecture Decision Records (gerados na Fase 4)
  plans/            → Roadmap e planos de rewrite (gerados na Fase 6)
  implementation/   → Notas de implementação (gerados nas Fases 7+)
  testing/          → Estratégia e matrizes de teste (gerados na Fase 8)
  release/          → Runbooks e checklists de rollout (gerados na Fase 9)
  templates/        → Templates de decisão, workshop e input de stakeholder
  guides/           → Este guia e outros materiais de apoio

specifications/
  current-behavior/ → Specs do comportamento atual (geradas na Fase 2)
  target-product/   → Specs do produto alvo (geradas na Fase 5)
  target-architecture/ → Specs de arquitetura alvo (geradas na Fase 4)
  templates/        → Templates base para specs e ADRs
```

---

## Como responder decisões

Você pode responder de forma curta:
- `DEC-003: SIM`
- `DEC-004: NÃO`
- `DEC-005: Opção B`

O agente seguinte lê a resposta e prossegue.

---

## Benefícios do kit

- Menos fricção no workshop com stakeholders.
- Continuidade entre agentes sem reinterpretação.
- Rastreabilidade de spec → ADR → código → teste.
- Redução de contradições entre etapas.
- Velocidade no bootstrap do rewrite com governança.
