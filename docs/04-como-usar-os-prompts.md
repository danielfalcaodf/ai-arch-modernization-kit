# Como usar os prompts do kit

Os prompts em `.github/prompts/` são atalhos reutilizáveis que invocam os agentes com o contexto correto. Funcionam em VS Code, Visual Studio e JetBrains com GitHub Copilot ativo.

Para uso no GitHub.com (Copilot Chat ou Coding Agent), use os agentes diretamente em `.github/agents/`.

---

## Quando usar prompt file

Use prompt files quando:
- Estiver no VS Code, Visual Studio ou JetBrains.
- Quiser um atalho reutilizável com contexto pré-configurado.
- Precisar de consistência entre múltiplas execuções da mesma fase.

## Quando usar o agente direto

Use agentes diretamente quando:
- Estiver no GitHub.com (Copilot Chat ou Coding Agent).
- Precisar de mais controle sobre a instrução (ex.: especificar módulo ou fatia).
- Estiver depurando um passo específico de uma fase.

---

## Mapeamento prompt → agente → fase

| Prompt | Agente correspondente | Fase | Pré-requisitos |
|--------|----------------------|------|----------------|
| `/rewrite-kickoff` | `legacy-discovery-assessor` | 1 | Acesso ao código do legado |
| `/extract-current-behavior` | `business-rule-extractor` | 2 | `docs/analysis/legacy-inventory.md` |
| `/challenge-spec` | `specification-verifier` | 3 | Specs em `specifications/current-behavior/` |
| `/decide-architecture` | `architecture-decision-advisor` | 4 | Specs verificadas + workshop respondido |
| `/build-target-product-spec` | `target-product-spec-author` | 5 | ADRs aprovados |
| `/plan-rewrite-slices` | `rewrite-planner` | 6 | Specs alvo + ADRs |
| `/bootstrap-backend-slice` | `backend-rewriter` | 7 | Plano de fatias |
| `/bootstrap-frontend-slice` | `frontend-rewriter` | 7 | Plano de fatias |
| `/generate-tests-from-spec` | `test-oracle-engineer` | 8 | Specs alvo + código implementado |
| `/prepare-cutover` | `rollout-governor` | 9 | Validação completa |
| `/review-pr-against-spec` | `pr-quality-reviewer` | transversal | PR aberta + spec correspondente |

---

## Boas práticas ao usar prompts

- **Garanta os pré-requisitos antes de chamar o prompt.** Os agentes bloqueiam automaticamente se artefatos da fase anterior estiverem faltando.
- **Forneça contexto de módulo explícito.** Ao usar `/extract-current-behavior` ou `/bootstrap-backend-slice`, indique qual módulo está sendo processado: "extraia o comportamento do módulo de faturamento."
- **Não pule a fase de decisão de arquitetura.** O prompt `/decide-architecture` é obrigatório quando o objetivo inclui redesenho de arquitetura — não apenas porte de código.
- **Não use prompts de implementação sem specs aprovadas.** `/bootstrap-backend-slice` e `/bootstrap-frontend-slice` requerem spec alvo aprovada e ADRs registrados.
- **Em caso de ambiguidade:** peça ao agente que registre a ambiguidade no decision-register ou nas perguntas do workshop, em vez de improvizar comportamento.

---

## Comportamento de bloqueio nos prompts

Todos os prompts herdam o comportamento de bloqueio dos agentes correspondentes. Se o agente detectar:

- itens com `Status = PENDENTE` no decision-register, ou
- artefatos obrigatórios da fase anterior ausentes, ou
- perguntas obrigatórias do workshop sem resposta (fases 4+)

... o prompt exibe `⛔ EXECUÇÃO BLOQUEADA` e descreve o que precisa ser resolvido antes de continuar.

