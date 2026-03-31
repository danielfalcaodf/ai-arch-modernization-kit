---
agent: '04-architecture-decision-advisor'
description: 'Fase 4 — Decisão formal de arquitetura e stack com base em evidências'
---

# Fase 4 — Decisão de arquitetura e stack

**Agente:** `04-architecture-decision-advisor`  
**Pré-requisitos antes de executar:**
- Specs de todos os módulos em `specifications/current-behavior/` com status `Approved` ou `Needs Review`
- `docs/review/questions-for-domain-workshop.md` sem cartões com `Obrigatória: SIM` e `Status: PENDENTE`
- `docs/decisions/decision-register.md` sem itens `Status = PENDENTE`

---

## Passos desta fase

1. Leia `docs/decisions/decision-register.md` — bloqueie se houver PENDENTE.
2. Leia `docs/review/questions-for-domain-workshop.md` — bloqueie se houver perguntas obrigatórias sem resposta.
3. Se existir `docs/decisions/stakeholder-architecture-input.md`, leia antes de avaliar opções.
4. Analise: `docs/analysis/legacy-inventory.md`, `docs/analysis/maintenance-hotspots.md`, `docs/analysis/rewrite-seams.md` e todas as specs de `specifications/current-behavior/`.
5. Compare **ao menos 3 opções** de arquitetura/stack com trade-offs explícitos: manutenção, onboarding, testes, observabilidade, rollout, custo, escalabilidade real.
6. Recomende a opção mais adequada com justificativa baseada em evidências (não em preferência).
7. Produza os ADRs usando o template em `specifications/templates/adr.template.md`.
8. Registre trade-offs e riscos das opções não escolhidas em `docs/decisions/decision-register.md` usando **o formato de cartão do template**. Campo Agente de origem: `04-architecture-decision-advisor`.

---

## Artefatos a gerar

- `docs/adr/ADR-0001-arquitetura-alvo.md` (use template `specifications/templates/adr.template.md`)
- `docs/adr/ADR-0002-stack-principal.md` (use template `specifications/templates/adr.template.md`)
- `specifications/target-architecture/architecture-option-matrix.md`
- `specifications/target-architecture/system-architecture.md`
- `specifications/target-architecture/module-boundaries.md`

---

## Formato obrigatório da resposta

```
Conclusão recomendada: [arquitetura e stack escolhidas, com justificativa]
Opções consideradas: [lista das 3+ opções com trade-offs]
Decisões abertas: [apenas bloqueantes, formato tabela decision-register]
Próximo agente recomendado: 05-target-product-spec-author
Próximo artefato esperado: docs/adr/ADR-0001-arquitetura-alvo.md
```

---

## ⚠️ Checkpoint humano — revisão e aprovação de ADRs obrigatória antes da Fase 5

Após esta fase, o time deve:
1. Revisar os ADRs gerados em `docs/adr/`.
2. Aprovar formalmente cada ADR (adicionar `Status: Approved` e assinatura no arquivo do ADR).
3. Fechar itens PENDENTE no `docs/decisions/decision-register.md`.
4. Se a arquitetura recomendada for recusada, registrar a decisão alternativa e o motivo.

**A Fase 5 bloqueia automaticamente se houver decisões pendentes.**

