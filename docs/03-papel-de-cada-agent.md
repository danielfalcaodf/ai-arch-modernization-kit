# Papel de cada agente no kit

Todos os agentes seguem o mesmo protocolo de verificação de pré-requisitos antes de iniciar qualquer tarefa:

1. Ler o `docs/decisions/decision-register.md` — se existir item pendente, a execução é interrompida.
2. Ler o `docs/review/questions-for-domain-workshop.md` — se houver qualquer cartão com **Obrigatória: SIM** e **Status: PENDENTE**, a execução é interrompida.
3. Verificar artefatos da fase anterior — se qualquer artefato obrigatório estiver ausente, a execução é interrompida.

---

## `legacy-discovery-assessor` — Fase 1

**Fase:** 1 — Discovery forense do legado  
**Tipo da fase:** Obrigatória  
**Melhor para:** iniciar qualquer modernização com entendimento profundo e sistemático do sistema atual.

**Pré-requisitos:**
- nenhum artefato de fase anterior
- repositório, documentação ou fonte equivalente do sistema legado disponíveis

**Saídas principais:**
- `docs/analysis/legacy-inventory.md`
- `docs/analysis/integration-map.md`
- `docs/analysis/maintenance-hotspots.md`
- `docs/analysis/rewrite-seams.md`
- entradas em `docs/review/questions-for-domain-workshop.md` (se necessário)
- entradas em `docs/decisions/decision-register.md` (se necessário)

---

## `business-rule-extractor` — Fase 2

**Fase:** 2 — Extração de regras e comportamento atual  
**Tipo da fase:** Obrigatória  
**Melhor para:** transformar evidências do sistema legado em especificações verificáveis, cobrindo **todos** os módulos mapeados.

**Pré-requisitos obrigatórios:**
- decision-register sem itens pendentes
- `docs/analysis/legacy-inventory.md`
- `docs/analysis/rewrite-seams.md`

**Responsabilidade obrigatória:** este agente não pode extrair regras de apenas parte dos módulos quando existe mapeamento completo disponível. A cobertura deve ser total.

**Saídas principais:**
- `specifications/current-behavior/<modulo>-current-behavior.md` — para cada módulo
- `specifications/current-behavior/_module-dependency-map.md`
- `specifications/current-behavior/_migration-risk-matrix.md`
- entradas em `docs/review/questions-for-domain-workshop.md`

---

## `specification-verifier` — Fase 3

**Fase:** 3 — Verificação e consolidação das specs  
**Tipo da fase:** Obrigatória  
**Melhor para:** elevar a qualidade das specs antes de envolver especialistas de domínio, e organizar as perguntas do workshop em formato estruturado.

**Pré-requisitos obrigatórios:**
- decision-register sem itens pendentes
- ao menos um módulo com spec em `specifications/current-behavior/`

**Responsabilidade obrigatória:** todas as perguntas de domínio geradas por este agente devem ser registradas em `docs/review/questions-for-domain-workshop.md` usando o formato de cartões do template. Perguntas em texto corrido ou em tabela não são aceitas. **Todas as perguntas devem ser escritas em linguagem de negócio, compreensíveis por PO ou cliente sem conhecimento do código.**

**Saídas principais:**
- `docs/review/spec-review-findings.md`
- `docs/review/spec-gaps-checklist.md`
- `docs/review/questions-for-domain-workshop.md` (cartões no formato do template)

---

## `architecture-decision-advisor` — Fase 4

**Fase:** 4 — Decisão de arquitetura e stack  
**Tipo da fase:** Obrigatória  
**Melhor para:** recomendar arquitetura e stack com base na realidade do projeto — não por preferência.

**Pré-requisitos obrigatórios:**
- decision-register sem itens pendentes
- questions-for-domain-workshop sem perguntas obrigatórias pendentes
- `docs/review/spec-review-findings.md` existente

**Entrada opcional:** `docs/decisions/stakeholder-architecture-input.md` — dores, expectativas e restrições de stakeholders e devs.

**Responsabilidade obrigatória:** comparar ao menos 3 opções de arquitetura/stack com trade-offs documentados. Não recomendar microservices sem justificativa concreta.

**Saídas principais:**
- `docs/adr/ADR-0001-arquitetura-alvo.md`
- `docs/adr/ADR-0002-stack-principal.md`
- `specifications/target-architecture/architecture-option-matrix.md`
- `specifications/target-architecture/system-architecture.md`
- `specifications/target-architecture/module-boundaries.md`

---

## `target-product-spec-author` — Fase 5

**Fase:** 5 — Especificação do produto alvo  
**Tipo da fase:** Obrigatória  
**Melhor para:** produzir a spec do sistema novo deixando claro o que é mantido, corrigido, removido ou redesenhado.

**Pré-requisitos obrigatórios:**
- decision-register sem itens pendentes
- questions-for-domain-workshop sem perguntas obrigatórias pendentes
- ADRs de arquitetura e stack existentes

**Saídas principais:**
- `specifications/target-product/system-scope.md`
- `specifications/target-product/<modulo>-target-behavior.md` por módulo
- `specifications/target-product/compatibility-decisions.md`
- `specifications/target-product/intentional-changes.md`

---

## `rewrite-planner` — Fase 6

**Fase:** 6 — Planejamento por fatias  
**Tipo da fase:** Obrigatória quando há implementação  
**Melhor para:** converter specs e ADRs em um plano executável por engenharia com roadmap, backlog e estratégia de coexistência.

**Pré-requisitos obrigatórios:**
- decision-register sem itens pendentes
- `specifications/target-product/system-scope.md`
- `specifications/target-architecture/system-architecture.md`

**Saídas principais:**
- `docs/plans/rewrite-roadmap.md`
- `docs/plans/vertical-slices.md`
- `docs/plans/dependency-map.md`
- `docs/plans/cutover-strategy.md`
- `docs/plans/definition-of-done.md`

---

## `backend-rewriter` — Fase 7

**Fase:** 7 — Implementação por fatias (backend)  
**Tipo da fase:** Obrigatória por fatia  
**Melhor para:** implementar módulos de backend com rastreabilidade a specs e ADRs aprovados.

**Pré-requisitos obrigatórios por fatia:**
- decision-register sem itens pendentes
- questions-for-domain-workshop sem perguntas obrigatórias pendentes
- spec do módulo em `specifications/target-product/<modulo>-target-behavior.md`
- `docs/plans/vertical-slices.md` existente

---

## `frontend-rewriter` — Fase 7

**Fase:** 7 — Implementação por fatias (frontend)  
**Tipo da fase:** Obrigatória por fatia  
**Melhor para:** implementar a experiência do sistema novo com rastreabilidade a specs aprovadas.

**Pré-requisitos obrigatórios por fatia:**
- decision-register sem itens pendentes
- questions-for-domain-workshop sem perguntas obrigatórias pendentes
- spec do módulo em `specifications/target-product/<modulo>-target-behavior.md`

---

## `test-oracle-engineer` — Fase 8

**Fase:** 8 — Validação orientada por especificação  
**Tipo da fase:** Obrigatória antes do cutover  
**Melhor para:** provar que o sistema novo atende à spec e documentar diferenças intencionais ou não planejadas em relação ao legado.

**Pré-requisitos obrigatórios:**
- decision-register sem itens pendentes
- questions-for-domain-workshop sem perguntas obrigatórias pendentes
- specs aprovadas em `specifications/current-behavior/` e `specifications/target-product/`

**Saídas principais:**
- `docs/testing/spec-to-test-matrix.md`
- `docs/testing/legacy-vs-modern-diff-log.md`
- `docs/testing/test-strategy.md`

---

## `rollout-governor` — Fase 9

**Fase:** 9 — Cutover e transferência de conhecimento  
**Tipo da fase:** Obrigatória quando o sistema for para produção  
**Melhor para:** transformar uma implementation tecnicamente pronta em uma transição segura e controlada.

**Pré-requisitos obrigatórios:**
- decision-register sem itens pendentes
- questions-for-domain-workshop sem perguntas obrigatórias pendentes
- `docs/plans/cutover-strategy.md`
- `docs/testing/test-strategy.md`
- `docs/testing/legacy-vs-modern-diff-log.md`

**Saídas principais:**
- `docs/release/release-readiness-checklist.md`
- `docs/release/cutover-runbook.md`
- `docs/release/rollback-plan.md`
- `docs/release/legacy-decommission-checklist.md`

---

## `pr-quality-reviewer` — Transversal (Fase 7)

**Fase:** Transversal — ativo durante toda a Fase 7  
**Melhor para:** garantir que cada PR seja rastreável à especificação, aos ADRs e aos critérios de pronto.

**Verifica em cada PR:**
- referência à spec do módulo
- referência ao ADR aplicável
- escopo dentro da fatia planejada
- presença e qualidade de testes
- ausência de mudança de comportamento não documentada
- atendimento ao `definition-of-done.md`

