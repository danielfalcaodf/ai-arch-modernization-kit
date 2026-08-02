# AI-Powered Legacy Architecture Modernization Kit

> Kit de modernização arquitetural assistido por IA — com capacidade de rewrite completo orientado por especificação.

Este kit fornece um processo disciplinado, rastreável e auditável para conduzir a modernização ou reescrita de sistemas legados usando GitHub Copilot como assistente principal.

O processo é orientado por especificação. Código só é produzido depois que o comportamento atual está documentado, regras de negócio foram extraídas e validadas, e decisões de arquitetura foram tomadas de forma explícita e registrada.

---

## O que este kit faz

- Organiza a modernização em fases obrigatórias e sequenciais, cada uma com entradas e saídas definidas.
- Fornece agentes especializados para cada fase, com verificação de pré-requisitos na inicialização.
- Bloqueia automaticamente o avanço quando houver decisões humanas pendentes.
- Rastreia todas as decisões arquiteturais e de negócio em registros versionados no repositório.
- Separa o comportamento atual (o que o sistema faz) da arquitetura nova (como o sistema novo vai funcionar).
- Suporta rewrite incremental por fatias, com planejamento de coexistência com o legado.

---

## Quando usar este kit

Use este kit quando:

- O sistema legado tem arquitetura que dificulta manutenção e evolução.
- O objetivo não é apenas portar código, mas redesenhar o produto e a arquitetura.
- É necessário preservar regras de negócio enquanto se redesenha a implementação.
- A equipe precisa de rastreabilidade entre decisões, specs e código produzido.
- Um processo de modernização estruturado é exigido por governança ou auditoria.

---

## Início rápido

```bash
# Clone este repositório
git clone https://github.com/danielfalcaodf/ai-arch-modernization-kit.git

# Copie o conteúdo de package/ para o repositório do projeto de modernização
cp -r ai-arch-modernization-kit/package/. /caminho/para/seu-projeto-legado/
```

Depois:

1. Leia [docs/01-metodologia-pratica.md](docs/01-metodologia-pratica.md).
2. Siga as instruções de instalação em [docs/06-como-instalar-no-github-copilot.md](docs/06-como-instalar-no-github-copilot.md).
3. Siga o guia passo a passo em [docs/10-playbook-de-execucao.md](docs/10-playbook-de-execucao.md).

---

## Estrutura deste repositório

```
docs/                  documentação operacional deste kit (guias de uso)
package/               conteúdo a copiar para o repositório-alvo
  .github/
    agents/            11 agentes especializados por fase
    prompts/           prompt files para VS Code e IDEs compatíveis
    instructions/      instruções por área (backend, frontend, specs, arquitetura)
    copilot-instructions.md  instruções globais do repositório para o Copilot
    CODEOWNERS         controle de revisão de specs e ADRs
    workflows/         automações GitHub Actions
  AGENTS.md            regras globais de comportamento dos agentes
  docs/
    guides/            guias de referência do kit
    templates/         templates reutilizáveis (decision-register, workshop, input)
  specifications/
    templates/         templates de spec, ADR e contratos de módulo
```

## Estrutura do projeto-alvo após instalação

```
.github/
  agents/              11 agentes especializados por fase
  prompts/             prompt files para VS Code e IDEs compatíveis
  instructions/        instruções por área (backend, frontend, specs, arquitetura)
  copilot-instructions.md  instruções globais do repositório para o Copilot
  CODEOWNERS           controle de revisão de specs e ADRs
  workflows/           automações GitHub Actions
AGENTS.md              regras globais de comportamento dos agentes
docs/
  analysis/            artefatos produzidos pelo discovery do legado
  decisions/           decision-register e input de stakeholders
  review/              perguntas do workshop de domínio e achados de spec
  plans/               plano de rewrite, fatias e estratégia de cutover
  testing/             matrizes de teste e diff legado x sistema novo
  release/             runbooks, checklists e plano de rollback
  templates/           templates reutilizáveis (decision-register, workshop, input)
  adr/                 registros de decisão arquitetural (ADRs)
specifications/
  current-behavior/    specs do comportamento atual do legado
  target-product/      specs do comportamento alvo do sistema novo
  target-architecture/ especificação de arquitetura alvo
  templates/           templates de spec, ADR e contratos de módulo
```

---

## Fases obrigatórias

| Fase | Nome | Agente | Entrada principal | Saída principal |
|------|------|--------|------------------|-----------------|
| 1 | Discovery do legado | `legacy-discovery-assessor` | Código e docs do legado | Inventário, mapa de integrações, SEAMS |
| 2 | Extração de regras | `business-rule-extractor` | Inventário da Fase 1 | Specs de comportamento atual por módulo |
| 3 | Verificação de specs | `specification-verifier` | Specs da Fase 2 | Achados, perguntas do workshop |
| 3.5 | Workshop de domínio | (humano) | Perguntas do workshop | Respostas de especialistas de domínio |
| 4 | Decisão de arquitetura | `architecture-decision-advisor` | Specs verificadas + respostas + input de stakeholders | ADRs, arquitetura alvo |
| 5 | Spec do produto alvo | `target-product-spec-author` | Specs atuais + ADRs | Specs do comportamento alvo |
| 6 | Planejamento do rewrite | `rewrite-planner` | Specs alvo + ADRs | Roadmap, fatias, DoD, cutover |
| 7 | Implementação | `backend-rewriter`, `frontend-rewriter` | Specs alvo + plano | Código por fatia |
| 7 (transversal) | Revisão de PR | `pr-quality-reviewer` | PR + spec + ADR | Aprovação com rastreabilidade |
| 8 | Validação | `test-oracle-engineer` | Specs + código | Matriz de testes, diff log |
| 9 | Cutover | `rollout-governor` | Validação + plano | Runbook, rollback, checklist de desligamento |

---

## Mecanismo de bloqueio

Todos os agentes verificam, antes de iniciar, se:

1. O `docs/decisions/decision-register.md` tem itens com `Status = PENDENTE`.
2. Os artefatos obrigatórios da fase anterior existem no repositório.
3. (Fases 4 em diante) As perguntas obrigatórias do workshop de domínio foram respondidas.

Se qualquer condição não for atendida, o agente exibe `⛔ EXECUÇÃO BLOQUEADA` e descreve o que precisa ser resolvido.

---

## Rastreabilidade

Toda implementação produzida pelos agentes deve referenciar:

- A spec ou seção que governa o comportamento implementado.
- O ADR que governa a decisão arquitetural aplicada.
- Os testes que provam o comportamento conforme a spec.
- As decisões aprovadas que restringem o escopo da implementação.

---

## Encadeamento entre agentes

Os agentes se encadeiam por artefatos versionados no repositório. Não há handoff automático entre agentes. O fluxo é:

```
legacy-discovery-assessor
  → [docs/analysis/*]
business-rule-extractor
  → [specifications/current-behavior/*]
specification-verifier
  → [docs/review/*]
(workshop de domínio — humano)
  → [docs/review/questions-for-domain-workshop.md atualizado]
architecture-decision-advisor
  → [docs/adr/*, specifications/target-architecture/*]
target-product-spec-author
  → [specifications/target-product/*]
rewrite-planner
  → [docs/plans/*]
backend-rewriter + frontend-rewriter + pr-quality-reviewer (iterado por fatia)
  → [código + PRs]
test-oracle-engineer
  → [docs/testing/*]
rollout-governor
  → [docs/release/*]
```

---

## Documentação operacional

| Documento | Conteúdo |
|-----------|----------|
| [docs/01-metodologia-pratica.md](docs/01-metodologia-pratica.md) | Metodologia, princípios e fases |
| [docs/02-como-funciona-o-pipeline.md](docs/02-como-funciona-o-pipeline.md) | Fluxograma e encadeamento de artefatos |
| [docs/03-papel-de-cada-agent.md](docs/03-papel-de-cada-agent.md) | Descrição detalhada de cada agente |
| [docs/04-como-usar-os-prompts.md](docs/04-como-usar-os-prompts.md) | Prompts disponíveis e quando usar cada um |
| [docs/05-adaptacoes-importantes-para-rewrite.md](docs/05-adaptacoes-importantes-para-rewrite.md) | Adaptações do SpecOps para rewrite arquitetural |
| [docs/06-como-instalar-no-github-copilot.md](docs/06-como-instalar-no-github-copilot.md) | Instalação e uso no GitHub Copilot e VS Code |
| [docs/07-mapa-de-artefatos.md](docs/07-mapa-de-artefatos.md) | Mapa completo de artefatos e dependências |
| [docs/08-research-notes.md](docs/08-research-notes.md) | Referências e fundamentos do kit |
| [docs/09-limitacoes-e-cuidados.md](docs/09-limitacoes-e-cuidados.md) | Limitações conhecidas e cuidados operacionais |
| [docs/10-playbook-de-execucao.md](docs/10-playbook-de-execucao.md) | Guia operacional passo a passo completo |

---

## Evolução: plugin framework de IA (`arch-modernizer`)

Este kit está evoluindo de uma coleção de arquivos copiados manualmente para um
**plugin framework instalável no Claude Code**, com agentes, comandos, skills e
governança executável por hooks.

| Documento | Conteúdo |
|-----------|----------|
| [CLAUDE.md](CLAUDE.md) | Arquitetura do framework em 5 camadas, anatomia dos componentes, convenções e regras do repositório |
| [docs/prd/PRD-arch-modernizer.md](docs/prd/PRD-arch-modernizer.md) | PRD completo: visão, personas, requisitos funcionais e não funcionais, roadmap, riscos e fundamentos bibliográficos |

Principais mudanças previstas em relação ao formato atual:

- **Instalação versionada** via marketplace, em vez de `cp -r package/.`
- **Governança determinística**: os bloqueios do pipeline passam a ser *hooks* que negam a
  operação, e não apenas instruções em prompt.
- **Camada de conhecimento**: o método sai dos prompts dos agentes e vira *skills*
  carregadas sob demanda.
- **Fonte canônica única**: a distribuição para GitHub Copilot passa a ser gerada por build.

---

## Contribuindo

Este é um projeto open source. Contribuições são bem-vindas:

O projeto segue **Git Flow** e **Conventional Commits**:

1. Faça um fork deste repositório.
2. Crie a branch a partir de `develop` (`git checkout -b feature/minha-melhoria`).
3. Faça commit das mudanças (`git commit -m 'feat: descrição breve'`).
4. Envie para o fork (`git push -u origin feature/minha-melhoria`).
5. Abra um Pull Request **para `develop`** descrevendo o que foi alterado, por quê e como validar.

Veja [CONTRIBUTING.md](CONTRIBUTING.md) para mais detalhes.

---

## Citação

Este kit é baseado na metodologia **SpecOps** (Specification-Driven Legacy System Modernization). Se você usar este kit em seu trabalho ou pesquisa, por favor cite a metodologia original:

- **SpecOps: Specification-Driven Legacy System Modernization**
  - Repositório: [https://github.com/spec-ops-method/spec-ops](https://github.com/spec-ops-method/spec-ops)
  - Site oficial: [https://spec-ops.ai/](https://spec-ops.ai/)

---

## Licença

Este projeto está licenciado sob a [MIT License](LICENSE).

