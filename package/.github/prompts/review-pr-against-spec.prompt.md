---
agent: '07t-pr-quality-reviewer'
description: 'Transversal (Fase 7) — Revisão de PR contra spec, ADR, testes e definition-of-done'
---

# Fase 7 (Transversal) — Revisão de PR contra especificação

**Agente:** `07t-pr-quality-reviewer`  
**PR alvo:** [informe o número ou link da PR antes de executar]  
**Pré-requisitos antes de executar:**
- A PR aponta para uma fatia com spec alvo definida em `specifications/target-product/`
- `docs/decisions/decision-register.md` sem itens `Status = PENDENTE`

---

## Passos desta fase

1. Leia `docs/decisions/decision-register.md` e bloqueie se houver PENDENTE.
2. Localize a spec alvo referenciada pela PR (ou informe qual spec usar).
3. Localize os ADRs referenciados pela PR (ou informe quais ADRs usar).
4. Leia `docs/plans/definition-of-done.md`.
5. Revise cada arquivo alterado na PR contra a spec e os ADRs.

**Checklist de revisão obrigatório:**
- [ ] A PR referencia a spec correta? (`specifications/target-product/<modulo>-target-behavior.md`)
- [ ] A PR referencia o(s) ADR(s) aplicáveis? (`docs/adr/ADR-XXXX-*.md`)
- [ ] Há mudança de comportamento não documentada na spec?
- [ ] Os testes cobrem o cenário principal da spec?
- [ ] Os testes cobrem edge cases documentados na spec?
- [ ] Houve regressão arquitetural (violação de limites de módulo do ADR)?
- [ ] Há acoplamento desnecessariamente novo?
- [ ] A mudança está dentro do escopo da fatia planejada?
- [ ] Todos os itens do `definition-of-done.md` foram atendidos?

---

## Formato obrigatório da revisão

```
Status geral: APROVADA | BLOQUEADA | APROVADA COM RESSALVAS

Bloqueadores:
  - [item bloqueante com linha de código e motivo]

Melhorias importantes (não bloqueantes):
  - [itens]

Observações menores:
  - [itens]

Rastreabilidade:
  Spec referenciada: [nome do arquivo]
  ADR referenciado: [nome do arquivo]
  Definition-of-done: [status de cada item]
```

---

## ⚠️ Checkpoint humano — obrigatório antes de merge

O autor da PR deve:
1. Resolver todos os **Bloqueadores** antes de solicitar novo review.
2. Avaliar as **Melhorias importantes** e decidir se são aceitas ou rejeitadas (com justificativa).
3. Não fazer merge sem Status = APROVADA ou APROVADA COM RESSALVAS com ressalvas aceitas.
4. Se houver comportamento não especificado descoberto, registrar em `docs/decisions/decision-register.md`.

