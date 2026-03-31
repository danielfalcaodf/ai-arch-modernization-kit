# Metodologia: Modernização Assistida por IA com Reescrita Controlada

## O que é este kit

Este kit é um método estruturado para modernização de sistemas legados com uso de agentes de IA, prompts reutilizáveis e governança de decisões baseada em artefatos versionados.

Ele é inspirado na metodologia [SpecOps (Specification-Driven Legacy System Modernization)](https://github.com/spec-ops-method/spec-ops), adaptado para o contexto específico de **rewrites arquiteturais com decisão explícita de nova stack e manutenção controlada de comportamento**. Veja também o site oficial: [spec-ops.ai](https://spec-ops.ai/).

O método não é um conversor automático de código. É um processo deliberado que:

1. documenta o comportamento atual de todo o sistema com rigor;
2. extrai regras de negócio de todos os módulos mapeados;
3. fundamenta decisões de arquitetura em evidência concreta;
4. planeja a reescrita em fatias incrementais rastreáveis;
5. mantém a implementação vinculada à especificação aprovada durante todo o processo.

## Para que serve

Este kit é adequado quando:

- o sistema legado dificulta a manutenção e a evolução de novas funcionalidades;
- existe dívida técnica ou arquitetural significativa acumulada;
- a equipe precisa reescrever o sistema sem perder comportamentos críticos de negócio;
- é necessário tomar decisões arquiteturais fundamentadas antes de implementar;
- o projeto requer auditabilidade e rastreabilidade entre código, decisão e especificação.

## Diferença para o SpecOps clássico

O SpecOps clássico trabalha com seis fases: discovery, specification, verification, implementation, testing e deployment.

Este kit mantém essa estrutura e adiciona duas diferenciações fundamentais:

1. **Separação explícita entre "comportamento atual" e "produto alvo"** — os dois são artefatos distintos com ciclos de aprovação independentes.
2. **Fase formal de decisão arquitetural e de stack** — a decisão de arquitetura não é delegada à implementação. É um passo obrigatório com ADRs formais, comparação de opções e aprovação humana.

## As 9 fases do kit

### Fase 0 — Preparação do repositório
**Tipo:** Obrigatória
Agente: nenhum (configuração humana)
Objetivo: instalar agentes, instruções, templates, workflows e governança.
Saídas: `copilot-instructions.md`, `AGENTS.md`, agentes em `.github/agents/`, prompts em `.github/prompts/`, templates, CODEOWNERS, PR template.

### Fase 1 — Discovery forense do legado
**Tipo:** Obrigatória
**Agente:** `01-legacy-discovery-assessor`
**Prompt:** `/rewrite-kickoff`
Objetivo: entender o sistema atual e identificar módulos, integrações, hotspots e pontos de corte para rewrite.
Saídas: `legacy-inventory.md`, `integration-map.md`, `maintenance-hotspots.md`, `rewrite-seams.md`.
**Checkpoint humano:** revisar `docs/decisions/decision-register.md` e fechar todos os itens antes da Fase 2.

### Fase 2 — Extração de regras e comportamento atual
**Tipo:** Obrigatória
**Agente:** `02-business-rule-extractor`
**Prompt:** `/extract-current-behavior`
Objetivo: capturar o comportamento observável de **todos os módulos** em specs verificáveis por negócio e engenharia.
Saídas: specs por módulo em `specifications/current-behavior/`, `_module-dependency-map.md`, `_migration-risk-matrix.md`, entradas em `questions-for-domain-workshop.md`.
**Checkpoint humano:** revisar `docs/decisions/decision-register.md` e fechar todos os itens antes da Fase 3.

### Fase 3 — Verificação e consolidação das specs
**Tipo:** Obrigatória
**Agente:** `03-specification-verifier`
**Prompt:** `/challenge-spec`
Objetivo: revisar specs, identificar lacunas e estruturar o questions-for-domain-workshop em cartões individuais por pergunta.
Saídas: `spec-review-findings.md`, `spec-gaps-checklist.md`, `questions-for-domain-workshop.md` (cartões).
**Checkpoint humano obrigatório:** realizar workshop de domínio — responder todas as perguntas obrigatórias em `docs/review/questions-for-domain-workshop.md` antes de avançar para a Fase 4.

### Fase 4 — Decisão de arquitetura e stack
**Tipo:** Obrigatória
**Agente:** `04-architecture-decision-advisor`
**Prompt:** `/decide-architecture`
Objetivo: avaliar opções com base no legado, nas specs e nas restrições reais do projeto.
Entrada opcional: `stakeholder-architecture-input.md` — dores, expectativas e restrições de stakeholders e devs.
Saídas: ADRs, `architecture-option-matrix.md`, `system-architecture.md`, `module-boundaries.md`.
**Checkpoint humano obrigatório:** aprovar ADRs em `docs/adr/` e fechar todos os itens no `decision-register.md` antes de avançar para a Fase 5.

### Fase 5 — Especificação do produto alvo
**Tipo:** Obrigatória
**Agente:** `05-target-product-spec-author`
**Prompt:** `/build-target-product-spec`
Objetivo: transformar o entendimento atual, respostas do workshop e ADRs na spec do sistema novo.
Saídas: `system-scope.md`, specs por módulo em `specifications/target-product/`, `compatibility-decisions.md`, `intentional-changes.md`.
**Checkpoint humano:** revisar specs alvo e confirmar alinhamento com produto e negócio antes da Fase 6.

### Fase 6 — Planejamento por fatias
**Tipo:** Obrigatória quando há implementação
**Agente:** `06-rewrite-planner`
**Prompt:** `/plan-rewrite-slices`
Objetivo: converter specs e ADRs em roadmap executável com fatias, dependências e estratégia de coexistência.
Saídas: `rewrite-roadmap.md`, `vertical-slices.md`, `dependency-map.md`, `cutover-strategy.md`, `definition-of-done.md`.
**Checkpoint humano:** revisar e aprovar o roadmap de fatias antes de iniciar a implementação.

### Fase 7 — Implementação por fatias
**Tipo:** Obrigatória quando há implementação
**Agentes:** `07a-backend-rewriter`, `07b-frontend-rewriter`
**Prompts:** `/bootstrap-backend-slice`, `/bootstrap-frontend-slice`
Objetivo: implementar o sistema novo de forma incremental e rastreável, fatia a fatia.
Saídas: código, `implementation-notes.md`, `ui-notes.md`, testes.
**Checkpoint humano obrigatório por fatia:** revisão de PR via agente `07t-pr-quality-reviewer` (prompt `/review-pr-against-spec`) antes de cada merge. PR sem aprovação bloqueia avanço.

### Fase 8 — Validação orientada por especificação
**Tipo:** Obrigatória antes do cutover
**Agente:** `08-test-oracle-engineer`
**Prompt:** `/generate-tests-from-spec`
Objetivo: provar que o sistema novo atende à spec e documentar diferenças intencionais ou não planejadas.
Saídas: `spec-to-test-matrix.md`, `legacy-vs-modern-diff-log.md`, `test-strategy.md`.
**Checkpoint humano:** revisar diferenças documentadas e decidir o que é intencional antes do cutover.

### Fase 9 — Cutover e transferência de conhecimento
**Tipo:** Obrigatória quando o sistema for para produção
**Agente:** `09-rollout-governor`
**Prompt:** `/prepare-cutover`
Objetivo: preparar e executar a transição segura do legado para o sistema novo.
Saídas: `release-readiness-checklist.md`, `cutover-runbook.md`, `rollback-plan.md`, `legacy-decommission-checklist.md`.
**Checkpoint humano obrigatório:** aprovar o cutover runbook e os critérios de rollback antes de iniciar a transição em produção.

## Sequência oficial de execução

```
Fase 0 → Fase 1 → Fase 2 → [Revisar decision-register]
→ Fase 3 → [Workshop de domínio] → Fase 4 → [Aprovar ADRs]
→ Fase 5 → Fase 6 → Fase 7 (por fatia) → Fase 8 → Fase 9
```

Nenhuma fase pode ser pulada. Um agente executado com artefatos da fase anterior ausentes interrompe a execução com mensagem de bloqueio.

## Princípios operacionais

| Princípio | Descrição |
|-----------|-----------|
| O legado é evidência | Ajuda a entender regras e integrações, mas não dita a arquitetura nova nem preserva bugs. |
| Specs atual e alvo são distintas | A spec atual documenta o sistema hoje. A spec alvo documenta o sistema novo. Responsabilidades separadas. |
| Stack vem depois do domínio | A decisão de stack é tomada após entender domínio, time, operação e risco — nunca por preferência. |
| Bloqueio por decisão humana | Todo agente verifica o decision-register. Itens pendentes bloqueiam a execução. |
| Bloqueio por domínio sem resposta | Agentes dependentes de domínio verificam o questions-for-domain-workshop. Perguntas obrigatórias pendentes bloqueiam a execução. |
| Rastreabilidade é obrigatória | Código sem referência a spec, ADR e testes é considerado incompleto. |
| Cobertura total de módulos | O extrator de regras cobre todos os módulos mapeados, sem exceção. |

