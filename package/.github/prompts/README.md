# Como usar os prompt files

## Onde funcionam melhor
Os arquivos `.prompt.md` funcionam melhor em:
- VS Code
- Visual Studio
- JetBrains

## Como invocar
Cada arquivo vira um comando começando com `/`.
Exemplo:
- `/.github/prompts/rewrite-kickoff.prompt.md` vira `/rewrite-kickoff` no ambiente compatível.

## Ordem de execução do pipeline

| # | Prompt | Fase | Agente | Observação |
|---|--------|------|--------|------------|
| 1 | `/rewrite-kickoff` | Fase 1 — Discovery | 01-legacy-discovery-assessor | Ponto de partida |
| 2 | `/extract-current-behavior` | Fase 2 — Extração de regras | 02-business-rule-extractor | Executar uma vez por módulo |
| 3 | `/challenge-spec` | Fase 3 — Verificação | 03-specification-verifier | Após todos os módulos extraídos |
| — | **Workshop de domínio** | Entre Fase 3 e 4 | Humano | Obrigatório antes de avançar |
| 4 | `/decide-architecture` | Fase 4 — Arquitetura | 04-architecture-decision-advisor | |
| 5 | `/build-target-product-spec` | Fase 5 — Spec do produto alvo | 05-target-product-spec-author | Executar uma vez por módulo |
| 6 | `/plan-rewrite-slices` | Fase 6 — Planejamento | 06-rewrite-planner | |
| 7a | `/bootstrap-backend-slice` | Fase 7 — Implementação | 07a-backend-rewriter | Por fatia |
| 7b | `/bootstrap-frontend-slice` | Fase 7 — Implementação | 07b-frontend-rewriter | Por fatia |
| 8 | `/generate-tests-from-spec` | Fase 8 — Testes | 08-test-oracle-engineer | Por módulo/fatia |
| 9 | `/prepare-cutover` | Fase 9 — Rollout | 09-rollout-governor | |

### Prompt transversal

| Prompt | Agente | Quando usar |
|--------|--------|-------------|
| `/review-pr-against-spec` | 07t-pr-quality-reviewer | A qualquer momento durante as Fases 7-8, antes de merge de PRs |

## Checkpoints humanos obrigatórios

Entre cada fase, existe um checkpoint que exige ação humana:
- Fechar decisões `PENDENTE` em `docs/decisions/decision-register.md`
- Responder perguntas obrigatórias em `docs/review/questions-for-domain-workshop.md`
- Validar artefatos gerados pela fase anterior

**O pipeline bloqueia automaticamente se houver pendências.**

## Dica
Nos ambientes em que prompt files não estiverem disponíveis, copie o conteúdo do arquivo e use em chat com o agente apropriado.
