---
agent: '03-specification-verifier'
description: 'Fase 3 — Verificação e consolidação das specs antes do workshop de domínio'
---

# Fase 3 — Verificação de especificações

**Agente:** `03-specification-verifier`  
**Pré-requisitos antes de executar:**
- Todos os módulos de `docs/analysis/legacy-inventory.md` têm spec em `specifications/current-behavior/`
- `docs/decisions/decision-register.md` sem itens `Status = PENDENTE`

---

## Passos desta fase

1. Leia `docs/decisions/decision-register.md` e bloqueie se houver PENDENTE.
2. Para cada spec em `specifications/current-behavior/`, verifique:
   - contradições internas;
   - linguagem vaga ou não testável;
   - critérios que misturam comportamento atual com intenção futura;
   - edge cases ausentes;
   - módulos sem cobertura.
3. Proponha correções para as specs com problemas.
4. Consolidar **todas** as perguntas de domínio existentes em `docs/review/questions-for-domain-workshop.md` como **cartões individuais** no formato do template. Escrever perguntas em linguagem de negócio, sem termos técnicos de código. Campo Agente: `03-specification-verifier`.
5. Marque cada spec com status: `Draft`, `Needs Review` ou `Approved`.
6. Somente abra nova decisão quando houver mais de uma leitura viável — use **o formato de cartão do template** do decision-register.

---

## Artefatos a gerar

- `docs/review/spec-review-findings.md`
- `docs/review/spec-gaps-checklist.md`
- `docs/review/questions-for-domain-workshop.md` (atualizado/consolidado)
- `docs/decisions/decision-register.md` (atualizado, se necessário)

---

## Formato obrigatório da resposta

```
Conclusão recomendada: [avaliação geral da qualidade das specs]
Achados críticos: [por módulo, com correção recomendada]
Perguntas para o workshop: [quantidade de itens, quantas obrigatórias]
Decisões abertas: [apenas bloqueantes, formato tabela decision-register]
Próximo passo recomendado: Conduzir workshop de domínio
Próximo agente (após workshop): 04-architecture-decision-advisor
```

---

## ⚠️ Checkpoint humano — workshop de domínio obrigatório antes de iniciar a Fase 4

Após esta fase, o time deve:
1. Fechar itens PENDENTE no `docs/decisions/decision-register.md`.
2. Conduzir workshop de domínio respondendo **todos** os cartões com `Obrigatória: SIM` em `docs/review/questions-for-domain-workshop.md`.
3. Preencher nos cartões: campo **✏️ Resposta do especialista / stakeholder**, **Status: RESPONDIDA**, **Quem respondeu**, **Data**.
4. Verificar se alguma spec precisa ser corrigida com base nas respostas.

**A Fase 4 bloqueia automaticamente enquanto houver perguntas obrigatórias pendentes.**
