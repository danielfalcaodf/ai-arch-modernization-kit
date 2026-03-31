---
agent: '08-test-oracle-engineer'
description: 'Fase 8 — Geração de testes a partir da spec e documentação de diferenças legado vs. novo'
---

# Fase 8 — Validação e testes orientados por spec

**Agente:** `08-test-oracle-engineer`  
**Módulo alvo:** [preencha aqui o nome do módulo antes de executar]  
**Pré-requisitos antes de executar:**
- Specs alvo completas em `specifications/target-product/`
- Código da fatia implementado e mergeado
- `docs/decisions/decision-register.md` sem itens `Status = PENDENTE`

---

## Passos desta fase

1. Leia `docs/decisions/decision-register.md` e bloqueie se houver PENDENTE.
2. Leia a spec alvo do módulo em `specifications/target-product/`.
3. Leia `specifications/target-product/intentional-changes.md` para saber quais diferenças de comportamento são intencionais.
4. Para cada regra na spec, gere o(s) teste(s) correspondente(s).
5. Compare o comportamento implementado com o legado e documente:
   - diferenças **intencionais** (documentadas na spec como mudança)
   - diferenças **não planejadas** (possíveis bugs no sistema novo)
6. Identifique cenários que exigem shadow mode ou parallel run.
7. Se descuberta diferença não planejada importante, registre em `docs/decisions/decision-register.md` usando **o formato de cartão do template**.

---

## Artefatos a gerar

- `docs/testing/test-coverage-matrix.md`
- `docs/testing/spec-to-test-matrix.md`
- `docs/testing/legacy-vs-modern-diff-log.md`
- `docs/testing/test-strategy.md`
- `docs/testing/spec-ambiguity-report.md` (se houver ambiguidades na spec)

---

## Formato obrigatório da resposta

```
Spec de referência: [caminho da spec usada]
Cobertura gerada: [quantidade de cenários, tipos de teste]
Diferenças intencionais: [listadas e referenciadas]
Diferenças não planejadas: [listadas com análise de impacto]
Ambiguidades de spec encontradas: [registradas no relatório]
Decisões abertas: [apenas bloqueantes, formato tabela decision-register]
Próximo agente recomendado: 09-rollout-governor (após validação completa)
```

---

## ⚠️ Checkpoint humano — aprovação do diff log obrigatória antes da Fase 9

Após esta fase, o time deve:
1. Revisar `docs/testing/legacy-vs-modern-diff-log.md` e aprovar cada diferença intencional.
2. Resolver diferenças não planejadas (corrigir o código ou atualizar a spec com decisão explicitando por que a diferença foi aceita).
3. Fechar itens PENDENTE no `docs/decisions/decision-register.md`.

**A Fase 9 bloqueia automaticamente se houver decisões pendentes.**

