# Como funciona o pipeline completo

## Fluxograma geral do processo

```mermaid
flowchart TD
    F0[Fase 0 — Preparação do repositório] --> F1

    F1[Fase 1 — Discovery forense do legado\nagente: legacy-discovery-assessor] --> DR1

    DR1{Decision-register\ntem itens pendentes?}
    DR1 -->|SIM| BLOCO1[⛔ Bloqueado — Resolver decisões humanas]
    DR1 -->|NÃO| F2

    F2[Fase 2 — Extração de regras\nagente: business-rule-extractor\nCobre todos os módulos mapeados] --> DR2

    DR2{Decision-register\ntem itens pendentes?}
    DR2 -->|SIM| BLOCO2[⛔ Bloqueado — Resolver decisões humanas]
    DR2 -->|NÃO| F3

    F3[Fase 3 — Verificação e consolidação\nagente: specification-verifier\nGera questions-for-domain-workshop] --> WS

    WS{Workshop de domínio:\nperguntas obrigatórias\nrespondi das?}
    WS -->|NÃO| BLOCOWS[⛔ Bloqueado — Realizar workshop com especialistas]
    WS -->|SIM| F4

    F4[Fase 4 — Decisão de arquitetura e stack\nagente: architecture-decision-advisor\nInput opcional: stakeholder-architecture-input.md] --> ADR

    ADR{ADRs aprovados\npela equipe?}
    ADR -->|NÃO| BLOCO3[⛔ Bloqueado — Aprovar ADRs]
    ADR -->|SIM| F5

    F5[Fase 5 — Spec do produto alvo\nagente: target-product-spec-author] --> F6

    F6[Fase 6 — Planejamento por fatias\nagente: rewrite-planner] --> F7

    F7[Fase 7 — Implementação por fatia\nagentes: backend-rewriter / frontend-rewriter] --> PR

    PR[Revisão de PR\nagente: pr-quality-reviewer] --> F7_OK

    F7_OK{Fatia aprovada?}
    F7_OK -->|NÃO| F7
    F7_OK -->|SIM| F7_MAIS

    F7_MAIS{Mais fatias\na implementar?}
    F7_MAIS -->|SIM| F7
    F7_MAIS -->|NÃO| F8

    F8[Fase 8 — Validação por especificação\nagente: test-oracle-engineer] --> F9

    F9[Fase 9 — Cutover e transferência\nagente: rollout-governor]

    style BLOCO1 fill:#ff6b6b,color:#fff
    style BLOCO2 fill:#ff6b6b,color:#fff
    style BLOCOWS fill:#ff6b6b,color:#fff
    style BLOCO3 fill:#ff6b6b,color:#fff
    style DR1 fill:#ffd166,color:#000
    style DR2 fill:#ffd166,color:#000
    style WS fill:#ffd166,color:#000
    style ADR fill:#ffd166,color:#000
```

## Legenda do fluxograma

| Elemento | Descrição |
|----------|-----------|
| Retângulo simples | Fase do pipeline com agente responsável |
| Losango amarelo | Ponto de decisão humana — pode bloquear o pipeline |
| Bloco vermelho | Bloqueio formal — execução interrompida até resolução |
| Seta contínua | Fluxo quando a condição é atendida |

## Como os agentes se encadeiam

### Regra de encadeamento

Os agentes não passam o controle diretamente uns aos outros. A passagem ocorre por **artefatos versionados em Git**: cada agente lê o que o anterior escreveu, verifica pré-requisitos, e escreve o que o próximo vai precisar.

Isso significa que:
- qualquer agente pode ser pausado e retomado;
- o estado do pipeline está sempre nos arquivos do repositório;
- a revisão humana está integrada ao fluxo por meio do decision-register e do questions-for-domain-workshop.

### Fase 1 — `legacy-discovery-assessor`

Lê o repositório do legado e escreve os artefatos iniciais em `docs/analysis/`:
- `legacy-inventory.md` — inventário de módulos, tecnologias e estruturas
- `integration-map.md` — mapa de integrações externas e internas
- `maintenance-hotspots.md` — áreas de maior custo de manutenção
- `rewrite-seams.md` — pontos de corte sugeridos para o rewrite

### Fase 2 — `business-rule-extractor`

Lê `docs/analysis/` e escreve specs em `specifications/current-behavior/` **para todos os módulos mapeados**, além de:
- `_module-dependency-map.md` — dependências entre módulos
- `_migration-risk-matrix.md` — riscos de migração por regra e módulo
- Entradas em `docs/review/questions-for-domain-workshop.md`

### Fase 3 — `specification-verifier`

Lê as specs e produz artefatos em `docs/review/`:
- `spec-review-findings.md` — achados da revisão técnica
- `spec-gaps-checklist.md` — checklist de lacunas por módulo
- `questions-for-domain-workshop.md` — tabela estruturada de perguntas para especialistas de domínio

### Fase 4 — `architecture-decision-advisor`

Lê specs, artefatos de discovery e (opcionalmente) `stakeholder-architecture-input.md`, e produz:
- `docs/adr/ADR-0001-arquitetura-alvo.md`
- `docs/adr/ADR-0002-stack-principal.md`
- `specifications/target-architecture/architecture-option-matrix.md`
- `specifications/target-architecture/system-architecture.md`
- `specifications/target-architecture/module-boundaries.md`

### Fase 5 — `target-product-spec-author`

Converte o entendimento atual, respostas do workshop e ADRs no produto alvo, escrevendo em `specifications/target-product/`:
- `system-scope.md`
- `<modulo>-target-behavior.md` por módulo
- `compatibility-decisions.md`
- `intentional-changes.md`

### Fase 6 — `rewrite-planner`

Transforma specs e ADRs em backlog e roadmap em `docs/plans/`:
- `rewrite-roadmap.md`
- `vertical-slices.md`
- `dependency-map.md`
- `cutover-strategy.md`
- `definition-of-done.md`

### Fase 7 — `backend-rewriter` / `frontend-rewriter`

Implementam fatias usando specs, ADRs e plano. Cada fatia passa pela revisão do `pr-quality-reviewer` antes de avançar.

### Fase 8 — `test-oracle-engineer`

Gera a matriz de testes e documenta diferenças entre legado e novo:
- `spec-to-test-matrix.md`
- `legacy-vs-modern-diff-log.md`
- `test-strategy.md`

### Fase 9 — `rollout-governor`

Prepara cutover, rollback e desligamento do legado:
- `release-readiness-checklist.md`
- `cutover-runbook.md`
- `rollback-plan.md`
- `legacy-decommission-checklist.md`

### `pr-quality-reviewer`

Ativo durante toda a Fase 7. Revisa aderência de PRs a specs, ADRs, definition-of-done e rastreabilidade.

## Critérios de avanço entre fases

| De → Para | Condição obrigatória |
|-----------|---------------------|
| Fase 1 → Fase 2 | decision-register sem pendências; artefatos de analysis existentes |
| Fase 2 → Fase 3 | decision-register sem pendências; ao menos um módulo com spec |
| Fase 3 → Fase 4 | decision-register sem pendências; workshop de domínio concluído (perguntas obrigatórias respondidas) |
| Fase 4 → Fase 5 | decision-register sem pendências; ADRs formalmente revisados |
| Fase 5 → Fase 6 | decision-register sem pendências; spec do produto alvo revisada |
| Fase 6 → Fase 7 | decision-register sem pendências; plano de rewrite aprovado |
| Fase 7 → Fase 8 | todas as fatias planejadas implementadas e aprovadas em PR |
| Fase 8 → Fase 9 | diff-log revisado; diferenças intencionais aprovadas |





