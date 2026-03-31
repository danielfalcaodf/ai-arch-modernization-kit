---
agent: '07a-backend-rewriter'
description: 'Fase 7A — Implementação de fatia de backend a partir da spec e ADR aprovados'
---

# Fase 7A — Implementação de backend

**Agente:** `07a-backend-rewriter`  
**Fatia alvo:** [preencha aqui o nome da fatia antes de executar]  
**Pré-requisitos antes de executar:**
- Spec alvo da fatia em `specifications/target-product/<modulo>-target-behavior.md`
- ADRs aprovados em `docs/adr/`
- `docs/plans/definition-of-done.md` existe
- `docs/decisions/decision-register.md` sem itens `Status = PENDENTE`

---

## Passos desta fase

1. Leia `docs/decisions/decision-register.md` e bloqueie se houver PENDENTE.
2. Leia a spec alvo da fatia e os ADRs aplicados.
3. Leia `docs/plans/definition-of-done.md` para saber o que é considerado pronto.
4. Implemente somente o que está descrito na spec da fatia — não invente comportamento ausente.
5. Separe domínio, aplicação e infraestrutura conforme a arquitetura definida no ADR.
6. Gere testes junto com o código (unitários + integração).
7. Adicione referência explícita à spec e ao ADR em comentário ou no corpo da PR.
8. Se surgir comportamento não especificado, **não assuma** — registre como decisão pendente em `docs/decisions/decision-register.md` usando **o formato de cartão do template**. Campo Agente: `07a-backend-rewriter`.

---

## Artefatos a gerar

- Código da fatia (conforme estrutura da arquitetura alvo)
- `docs/implementation/<fatia>-backend-implementation-notes.md`

---

## Formato obrigatório da resposta ao final da fatia

```
Spec de referência: [caminho da spec usada]
ADR de referência: [caminho do ADR usado]
Comportamento implementado: [resumo do que foi feito]
Comportamento omitido (se houver): [com motivo]
Testes gerados: [tipos e cobertura]
Decisões abertas: [apenas bloqueantes, formato tabela decision-register]
Critérios de pronto atendidos: [lista do definition-of-done com status]
```

---

## ⚠️ Checkpoint humano — revisão de PR obrigatória antes de merge

Antes de fazer merge da PR:
1. Execute o prompt `/review-pr-against-spec` apontando para esta PR.
2. Resolver todos os bloqueadores apontados pelo `07t-pr-quality-reviewer`.
3. Confirmar que a spec e o ADR estão referenciados na PR.
4. Confirmar que os testes passaram.

**Não faça merge sem revisão de spec.**

