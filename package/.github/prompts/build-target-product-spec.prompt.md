---
agent: '05-target-product-spec-author'
description: 'Fase 5 — Especificação do produto alvo a partir das specs atuais e ADRs aprovados'
---

# Fase 5 — Especificação do produto alvo

**Agente:** `05-target-product-spec-author`  
**Módulo alvo:** [preencha aqui o nome do módulo antes de executar]  
**Pré-requisitos antes de executar:**
- ADRs em `docs/adr/` aprovados (campo `Status: Approved`)
- Specs em `specifications/current-behavior/` completas
- `docs/decisions/decision-register.md` sem itens `Status = PENDENTE`

---

## Passos desta fase

1. Leia `docs/decisions/decision-register.md` e bloqueie se houver PENDENTE.
2. Leia `docs/review/questions-for-domain-workshop.md` — bloqueie se houver perguntas obrigatórias pendentes.
3. Leia os ADRs aprovados em `docs/adr/` e a arquitetura alvo em `specifications/target-architecture/`.
4. Para cada módulo, defina explicitamente o que será:
   - **Mantido** — comportamento preservado sem alteração
   - **Corrigido** — bug ou inconsistência que será sanado
   - **Removido** — comportamento descontinuado com justificativa
   - **Redesenhado** — comportamento novo alinhado à arquitetura alvo
5. Documente mudanças intencionais de comportamento em `specifications/target-product/intentional-changes.md`.
6. Se surgir conflito entre comportamento atual e ADR, registre em `docs/decisions/decision-register.md` usando **o formato de cartão do template**. Campo Agente: `05-target-product-spec-author`.

---

## Artefatos a gerar por módulo

- `specifications/target-product/system-scope.md`
- `specifications/target-product/<modulo>-target-behavior.md` (use template `specifications/templates/target-product-spec.template.md`)
- `specifications/target-product/intentional-changes.md`
- `specifications/target-product/compatibility-decisions.md`

---

## Formato obrigatório da resposta

```
Conclusão recomendada: [o que muda e o que permanece no módulo]
Mudanças intencionais: [lista com justificativa]
Decisões abertas: [apenas bloqueantes, formato tabela decision-register]
Próximo agente recomendado: 06-rewrite-planner (após todos os módulos)
Próximo artefato esperado: specifications/target-product/<modulo>-target-behavior.md
```

---

## ⚠️ Checkpoint humano — obrigatório antes de iniciar a Fase 6

Após esta fase, o time deve:
1. Revisar as specs de comportamento alvo e confirmar as mudanças intencionais.
2. Validar que `specifications/target-product/intentional-changes.md` está completo.
3. Fechar itens PENDENTE no `docs/decisions/decision-register.md`.
4. PO/product owner deve assinar (ou registrar aprovação) nas specs alvo dos módulos críticos.

**A Fase 6 bloqueia automaticamente se houver decisões pendentes.**

