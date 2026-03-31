---
agent: '06-rewrite-planner'
description: 'Fase 6 — Plano de rewrite por fatias verticais a partir das specs e ADRs'
---

# Fase 6 — Planejamento do rewrite por fatias

**Agente:** `06-rewrite-planner`  
**Pré-requisitos antes de executar:**
- Specs alvo de todos os módulos em `specifications/target-product/`
- ADRs aprovados em `docs/adr/`
- `docs/decisions/decision-register.md` sem itens `Status = PENDENTE`

---

## Passos desta fase

1. Leia `docs/decisions/decision-register.md` e bloqueie se houver PENDENTE.
2. Leia `specifications/target-product/system-scope.md` e todas as specs alvo.
3. Leia `docs/analysis/rewrite-seams.md` e a ordem dos pontos de corte.
4. Defina fatias verticais entregando valor end-to-end (não fatias por camada técnica).
5. Priorize fatias considerando: dependências, risco, valor de negócio, esforço.
6. Para cada fatia, defina: módulos cobertos, artefatos de entrada, critérios de pronto, agente executor.
7. Planeje a coexistência do legado durante o rewrite (strangler fig, roteamento, flags).
8. Defina a estratégia de cutover: gradual ou Big Bang, com plano de rollback.
9. Se surgir decisão sobre escopo ou ordem, registre em `docs/decisions/decision-register.md` usando **o formato de cartão do template**.

---

## Artefatos a gerar

- `docs/plans/rewrite-roadmap.md`
- `docs/plans/vertical-slices.md`
- `docs/plans/dependency-map.md`
- `docs/plans/cutover-strategy.md`
- `docs/plans/definition-of-done.md`

---

## Formato obrigatório da resposta

```
Conclusão recomendada: [resumo do plano, número de fatias, ordem sugerida]
Fatias definidas: [lista com nome, módulo, agente e prioridade]
Riscos do plano: [principais pontos de atenção]
Decisões abertas: [apenas bloqueantes, formato tabela decision-register]
Próximo agente recomendado: 07a-backend-rewriter e/ou 07b-frontend-rewriter
Próximo artefato esperado: docs/plans/vertical-slices.md
```

---

## ⚠️ Checkpoint humano — aprovação do plano obrigatória antes da Fase 7

Após esta fase, o time deve:
1. Revisar `docs/plans/vertical-slices.md` e confirmar a ordem de prioridade das fatias.
2. Revisar `docs/plans/definition-of-done.md` e validar os critérios de pronto.
3. Revisar `docs/plans/cutover-strategy.md` e aprovar a estratégia de coexistência.
4. Fechar itens PENDENTE no `docs/decisions/decision-register.md`.

**A Fase 7 bloqueia automaticamente se houver decisões pendentes.**

