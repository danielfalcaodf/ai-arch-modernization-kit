---
agent: '02-business-rule-extractor'
description: 'Fase 2 — Extração de regras de negócio e comportamento atual por módulo'
---

# Fase 2 — Extração de regras de negócio

**Agente:** `02-business-rule-extractor`  
**Módulo alvo:** [preencha aqui o nome do módulo antes de executar]  
**Pré-requisitos antes de executar:**
- `docs/analysis/legacy-inventory.md` existe
- `docs/analysis/rewrite-seams.md` existe
- `docs/decisions/decision-register.md` sem itens `Status = PENDENTE`

---

## Passos desta fase

1. Leia `docs/decisions/decision-register.md` e bloqueie se houver PENDENTE.
2. Leia `docs/analysis/legacy-inventory.md` e `docs/analysis/rewrite-seams.md`.
3. Para o módulo alvo, analise: código, testes, queries, migrations, jobs, eventos, contratos de API.
4. Descreva o comportamento observável — não a estrutura interna do código.
5. Classifique cada regra como: `confirmada` / `possível bug legado` / `dívida técnica` / `ambiguidade`.
6. Documente fluxos principais, alternativos e exceções.
7. Registre perguntas de domínio em `docs/review/questions-for-domain-workshop.md` usando **o formato de cartão do template** (cartão por pergunta com os campos: ID, Obrigatória, Fase, Agente, Módulo, Status, Pergunta em linguagem de negócio, Por que precisamos dessa resposta, O que fica travado se não respondermos, e campos de resposta em branco). Campo Agente: `02-business-rule-extractor`.
8. Se surgir decisão bloqueante, registre em `docs/decisions/decision-register.md` usando **o formato de cartão do template**. Campo Agente de origem: `02-business-rule-extractor`.

**Execute um módulo por vez.** Repita este prompt para cada módulo mapeado no inventário.

---

## Artefatos a gerar por módulo

- `specifications/current-behavior/<modulo>-current-behavior.md`
- `specifications/current-behavior/<modulo>-interfaces-and-events.md`
- `specifications/current-behavior/<modulo>-known-ambiguities.md`

**Após todos os módulos:**
- `specifications/current-behavior/_module-dependency-map.md`
- `specifications/current-behavior/_migration-risk-matrix.md`

---

## Formato obrigatório da resposta

```
Conclusão recomendada: [leitura do comportamento atual do módulo]
Ambiguidades bloqueantes: [registradas no questions-for-domain-workshop]
Decisões abertas: [apenas bloqueantes, formato tabela decision-register]
Próximo agente recomendado: 03-specification-verifier (após todos os módulos)
Próximo artefato esperado: specifications/current-behavior/<modulo>-current-behavior.md
```

---

## ⚠️ Checkpoint humano — obrigatório antes de iniciar a Fase 3

Após extrair todos os módulos, o time deve:
1. Validar se todos os módulos de `docs/analysis/legacy-inventory.md` têm spec correspondente.
2. Fechar itens PENDENTE no `docs/decisions/decision-register.md`.
3. Verificar se `docs/review/questions-for-domain-workshop.md` foi atualizado.

**A Fase 3 bloqueia automaticamente se houver decisões pendentes.**
