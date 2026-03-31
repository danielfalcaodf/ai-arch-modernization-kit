---
agent: '01-legacy-discovery-assessor'
description: 'Fase 1 — Inventário técnico e forense do sistema legado'
---

# Fase 1 — Discovery forense do legado

**Agente:** `01-legacy-discovery-assessor`  
**Pré-requisitos antes de executar:**
- Acesso ao código-fonte ou artefatos do sistema legado
- `docs/decisions/decision-register.md` sem itens `Status = PENDENTE`

---

## Passos desta fase

1. Leia `docs/decisions/decision-register.md` e bloqueie se houver PENDENTE.
2. Mapeie todos os módulos, subsistemas e componentes.
3. Identifique integrações externas e internas (APIs, filas, bancos, jobs, webhooks).
4. Localize hotspots de manutenção (arquivos com maior complexidade, acoplamento, bugs históricos).
5. Proponha pontos de corte (SEAMS) para rewrite incremental.
6. Registre perguntas de domínio em `docs/review/questions-for-domain-workshop.md` usando **o formato de cartões do template** (cartão por pergunta com os campos: ID, Obrigatória, Fase, Agente, Módulo, Status, Pergunta em linguagem de negócio, Por que precisamos dessa resposta, O que fica travado se não respondermos, e campos de resposta em branco).
7. Se surgir decisão bloqueante, registre em `docs/decisions/decision-register.md` usando **o formato de cartão do template** (cartão por decisão com os campos: ID, Status, Fase, Agente de origem, Tema, Contexto objetivo, Opções consideradas, Recomendação do agente, Impactos / trade-offs, Riscos, Ação humana necessária, e campos de decisão do revisor em branco).

**Não faça nesta fase:** não proponha stack, não reescreva código, não assuma que o legado está correto.

---

## Artefatos a gerar

- `docs/analysis/legacy-inventory.md`
- `docs/analysis/integration-map.md`
- `docs/analysis/maintenance-hotspots.md`
- `docs/analysis/rewrite-seams.md`
- `docs/review/questions-for-domain-workshop.md` — perguntas iniciais de domínio (usando o formato de cartões do template)
- `docs/decisions/decision-register.md` — se houver decisão bloqueante

---

## Formato obrigatório da resposta

```
Conclusão recomendada: [resumo executivo, máx. 8 linhas]
Decisões abertas: [apenas bloqueantes, formato tabela decision-register]
Próximo agente recomendado: 02-business-rule-extractor
Próximo artefato esperado: docs/analysis/legacy-inventory.md
```

---

## ⚠️ Checkpoint humano — obrigatório antes de iniciar a Fase 2

Antes de executar o prompt `extract-current-behavior`, o time deve:
1. Abrir `docs/decisions/decision-register.md` e fechar todos os itens `Status = PENDENTE`.
2. Validar se `docs/analysis/legacy-inventory.md` cobre todos os módulos conhecidos.
3. Confirmar a ordem de SEAMS em `docs/analysis/rewrite-seams.md`.

**A Fase 2 bloqueia automaticamente se houver decisões pendentes.**
