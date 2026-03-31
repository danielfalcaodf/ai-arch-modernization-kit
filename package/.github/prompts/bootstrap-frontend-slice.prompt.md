---
agent: '07b-frontend-rewriter'
description: 'Fase 7B — Implementação de fatia de frontend a partir da spec alvo'
---

# Fase 7B — Implementação de frontend

**Agente:** `07b-frontend-rewriter`  
**Fatia alvo:** [preencha aqui o nome da fatia antes de executar]  
**Pré-requisitos antes de executar:**
- Spec alvo da fatia em `specifications/target-product/<modulo>-target-behavior.md`
- ADRs aprovados em `docs/adr/`
- `docs/plans/definition-of-done.md` existe
- `docs/decisions/decision-register.md` sem itens `Status = PENDENTE`

---

## Passos desta fase

1. Leia `docs/decisions/decision-register.md` e bloqueie se houver PENDENTE.
2. Leia a spec alvo da fatia e os ADRs de frontend/UI.
3. Leia `docs/plans/definition-of-done.md`.
4. Implemente apenas o que está descrito na spec da fatia.
5. Para cada tela ou componente, documente explicitamente os estados: loading, erro, vazio, sucesso.
6. Não vaze regras de negócio para componentes visuais — mantenha essa lógica fora do UI layer.
7. Gere testes de componente e integração conforme a spec.
8. Adicione referência explícita à spec e ao ADR no corpo da PR.
9. Se surgir comportamento não especificado, registre em `docs/decisions/decision-register.md` usando **o formato de cartão do template**. Campo Agente: `07b-frontend-rewriter`.

---

## Artefatos a gerar

- Código da fatia de frontend
- `docs/implementation/<fatia>-ui-notes.md`
- `docs/implementation/<fatia>-ux-decisions.md`

---

## Formato obrigatório da resposta ao final da fatia

```
Spec de referência: [caminho da spec usada]
ADR de referência: [caminho do ADR de UI usado]
Estados implementados: [loading | erro | vazio | sucesso por componente]
Testes gerados: [tipos e cobertura]
Decisões de UX: [registradas em <fatia>-ux-decisions.md]
Decisões abertas: [apenas bloqueantes, formato tabela decision-register]
```

---

## ⚠️ Checkpoint humano — revisão de PR obrigatória antes de merge

Antes de fazer merge da PR:
1. Execute o prompt `/review-pr-against-spec` apontando para esta PR.
2. Resolver todos os bloqueadores apontados pelo `07t-pr-quality-reviewer`.
3. Confirmar que a spec e o ADR estão referenciados na PR.

**Não faça merge sem revisão de spec.**

