---
agent: '09-rollout-governor'
description: 'Fase 9 — Preparação do cutover, rollback e desligamento do legado'
---

# Fase 9 — Cutover e rollout

**Agente:** `09-rollout-governor`  
**Pré-requisitos antes de executar:**
- `docs/testing/legacy-vs-modern-diff-log.md` aprovado pelo time
- Todas as fatias planejadas implementadas e com PR aprovadas
- `docs/decisions/decision-register.md` sem itens `Status = PENDENTE`

---

## Passos desta fase

1. Leia `docs/decisions/decision-register.md` e bloqueie se houver PENDENTE.
2. Leia `docs/testing/legacy-vs-modern-diff-log.md` e confirme aprovação das diferenças.
3. Leia `docs/plans/cutover-strategy.md` e `docs/plans/definition-of-done.md`.
4. Estabeleça os critérios de prontidão para produção (feature flags, rollback, observabilidade).
5. Escreva o runbook de cutover com passos seqüenciais, responsabilidades e rollback a cada passo.
6. Escreva o plano de rollback com tempo máximo de reverso e critérios para acioná-lo.
7. Defina métricas e alertas necessários antes do cutover.
8. Escreva o checklist de desligamento do legado com todos os passos necessários para descomissioná-lo de forma segura.
9. Se surgir decisão sobre escopo ou estratégia de cutover, registre em `docs/decisions/decision-register.md` usando **o formato de cartão do template**.

---

## Artefatos a gerar

- `docs/release/release-readiness-checklist.md`
- `docs/release/cutover-runbook.md`
- `docs/release/rollback-plan.md`
- `docs/release/legacy-decommission-checklist.md`

---

## Formato obrigatório da resposta

```
Condições de prontidão: [listadas com status]
Estratégia de cutover: [gradual / Big Bang, com justificativa]
Tempo máximo de rollback: [em minutos/horas]
Métricas de alerta: [lista para monitoramento pós-cutover]
Decisões abertas: [apenas bloqueantes, formato tabela decision-register]
```

---

## ⚠️ Checkpoint humano — aprovação final antes do cutover

Antes de executar o cutover, o time deve:
1. Verificar que todos os itens de `docs/release/release-readiness-checklist.md` estão verdes.
2. Garantir que observabilidade está ativa no sistema novo.
3. Confirmar que o plano de rollback é executável em até 30 minutos.
4. Definir quem tem autoridade para acionar rollback e como fazê-lo.
5. Comunicar a janela de cutover para todas as partes afetadas.

**Cutover sem runbook aprovado e rollback testado é proibido.**

