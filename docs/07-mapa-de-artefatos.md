# Mapa de artefatos do kit

Este documento descreve todos os artefatos produzidos e consumidos por cada fase do processo. Use como referência para verificar dependências antes de invocar um agente.

---

## Artefatos de entrada (fornecidos pelo time)

| Artefato | Caminho | Fase em que é usado | Quem produz |
|----------|---------|---------------------|-------------|
| Código-fonte do legado | (repositório legado) | 1 | Time de engenharia |
| Documentação de domínio | (repositório legado ou anexo) | 1, 2, 3 | Time de produto / negócio |
| Input de stakeholders | `docs/decisions/stakeholder-architecture-input.md` | 4 | Liderança técnica + PO |
| Respostas do workshop | `docs/review/questions-for-domain-workshop.md` | 4, 5 | Especialistas de domínio |
| Decisões do revisor | `docs/decisions/decision-register.md` | todas as fases | Liderança técnica / arquiteto |

---

## Artefatos produzidos pelo kit

### Fase 1 — Discovery do legado (`legacy-discovery-assessor`)

| Artefato | Caminho | Consumido por |
|----------|---------|---------------|
| Inventário técnico | `docs/analysis/legacy-inventory.md` | Fase 2, Fase 4 |
| Mapa de integrações | `docs/analysis/integration-map.md` | Fase 2, Fase 4 |
| Hotspots de manutenção | `docs/analysis/maintenance-hotspots.md` | Fase 4 |
| Pontos de corte (SEAMS) | `docs/analysis/rewrite-seams.md` | Fase 2, Fase 6 |
| Perguntas abertas de domínio | `docs/review/questions-for-domain-workshop.md` | Fase 2, Fase 3, workshop |

### Fase 2 — Extração de regras (`business-rule-extractor`)

| Artefato | Caminho | Consumido por |
|----------|---------|---------------|
| Specs de comportamento atual (por módulo) | `specifications/current-behavior/<modulo>.md` | Fase 3, Fase 4, Fase 5, Fase 8 |
| Mapa de dependências entre módulos | `specifications/current-behavior/_module-dependency-map.md` | Fase 3, Fase 6 |
| Matriz de risco de migração | `specifications/current-behavior/_migration-risk-matrix.md` | Fase 4, Fase 6 |
| Perguntas do workshop | `docs/review/questions-for-domain-workshop.md` (acumula) | Fase 3, workshop |

### Fase 3 — Verificação de specs (`specification-verifier`)

| Artefato | Caminho | Consumido por |
|----------|---------|---------------|
| Achados de revisão | `docs/review/spec-review-findings.md` | Fase 4 |
| Checklist de lacunas por módulo | `docs/review/spec-gaps-checklist.md` | Fase 4 |
| Perguntas do workshop (consolidado) | `docs/review/questions-for-domain-workshop.md` | Workshop, Fase 4 |
| Status das specs | campo `status` nas specs de `specifications/current-behavior/` | Fase 4, Fase 5 |

### Template — Decision register

| Artefato | Caminho | Quem preenche |
|----------|---------|---------------|
| Template de decision-register | `package/docs/templates/decision-register.md` | (cópia inicial) |
| Decision register do projeto | `docs/decisions/decision-register.md` | Todos os agentes (geração) + humano (decisão) |

### Template — Workshop de domínio

| Artefato | Caminho | Quem preenche |
|----------|---------|---------------|
| Template de perguntas | `package/docs/templates/questions-for-domain-workshop.md` | (cópia inicial) |
| Perguntas do projeto | `docs/review/questions-for-domain-workshop.md` | Agentes (geração) + humano (resposta) |

### Template — Input de stakeholders

| Artefato | Caminho | Quem preenche |
|----------|---------|---------------|
| Input de stakeholders | `package/docs/templates/stakeholder-architecture-input.md` | Liderança técnica + PO (antes da Fase 4) |

### Fase 4 — Decisão de arquitetura (`architecture-decision-advisor`)

| Artefato | Caminho | Consumido por |
|----------|---------|---------------|
| ADR — arquitetura alvo | `docs/adr/ADR-0001-arquitetura-alvo.md` | Fase 5, 6, 7, revisão de PR |
| ADR — stack principal | `docs/adr/ADR-0002-stack-principal.md` | Fase 5, 6, 7 |
| ADRs adicionais | `docs/adr/ADR-XXXX-*.md` | Conforme referenciados |
| Especificação de arquitetura alvo | `specifications/target-architecture/system-architecture.md` | Fase 5, 6, 7 |
| Matriz de opções de arquitetura | `specifications/target-architecture/architecture-option-matrix.md` | Referência / auditoria |

### Fase 5 — Spec do produto alvo (`target-product-spec-author`)

| Artefato | Caminho | Consumido por |
|----------|---------|---------------|
| Escopo do sistema alvo | `specifications/target-product/system-scope.md` | Fase 6, 7 |
| Specs de comportamento alvo (por módulo) | `specifications/target-product/<modulo>-target-behavior.md` | Fase 6, 7, 8 |
| Mudanças intencionais de comportamento | `specifications/target-product/intentional-changes.md` | Fase 8, validação |
| Decisões de compatibilidade | `specifications/target-product/compatibility-decisions.md` | Fase 7, 8 |

### Fase 6 — Planejamento (`rewrite-planner`)

| Artefato | Caminho | Consumido por |
|----------|---------|---------------|
| Roadmap de rewrite | `docs/plans/rewrite-roadmap.md` | Fase 7 |
| Fatias verticais | `docs/plans/vertical-slices.md` | Fase 7 |
| Mapa de dependências do plano | `docs/plans/dependency-map.md` | Fase 7 |
| Estratégia de cutover | `docs/plans/cutover-strategy.md` | Fase 9 |
| Definition of Done | `docs/plans/definition-of-done.md` | Fase 7, revisão de PR |

### Fase 7 — Implementação (agentes de rewrite + pr-quality-reviewer)

| Artefato | Caminho | Consumido por |
|----------|---------|---------------|
| Código do sistema novo | branches / PRs | Fase 8, produção |
| PRs revisadas | GitHub | Histórico / auditoria |

### Fase 8 — Validação (`test-oracle-engineer`)

| Artefato | Caminho | Consumido por |
|----------|---------|---------------|
| Matriz de testes (spec → test) | `docs/testing/spec-to-test-matrix.md` | Fase 9 |
| Matriz de cobertura de testes | `docs/testing/test-coverage-matrix.md` | Fase 9 |
| Estratégia de testes | `docs/testing/test-strategy.md` | Fase 9 |
| Diff log legado x sistema novo | `docs/testing/legacy-vs-modern-diff-log.md` | Fase 9, stakeholders |
| Relatório de ambiguidades | `docs/testing/spec-ambiguity-report.md` | Revisão / decision-register |

### Fase 9 — Cutover (`rollout-governor`)

| Artefato | Caminho | Consumido por |
|----------|---------|---------------|
| Checklist de prontidão | `docs/release/release-readiness-checklist.md` | Operação |
| Runbook de cutover | `docs/release/cutover-runbook.md` | Operação |
| Plano de rollback | `docs/release/rollback-plan.md` | Operação |
| Checklist de desligamento do legado | `docs/release/legacy-decommission-checklist.md` | Operação |

---

## Regra de bloqueio por artefato

Um agente só pode iniciar se os artefatos obrigatórios da fase anterior existirem no repositório. Artefatos faltantes são listados na mensagem de bloqueio `⛔ EXECUÇÃO BLOQUEADA — FASE ANTERIOR INCOMPLETA`.

Se um artefato não foi produzido, execute o agente da fase anterior antes de continuar.

