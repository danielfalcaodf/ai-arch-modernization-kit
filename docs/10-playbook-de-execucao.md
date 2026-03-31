# Guia operacional de execução — Passo a passo completo

Este guia descreve como operar o kit do início ao fim. Cada passo indica o que fazer, quem é responsável, quais ferramentas usar e o que verificar antes de avançar.

O kit é baseado em fases obrigatórias. Nenhuma fase pode ser truncada ou pulada para iniciar a próxima. O controle de progresso ocorre pelos artefatos versionados no repositório.

---

## Passo 1 — Preparar o repositório

**Responsável:** líder técnico ou engenheiro sênior  
**Quando:** antes de qualquer atividade com agentes

**Ações:**
1. Clonar ou criar o repositório-alvo do projeto de modernização.
2. Copiar o conteúdo de `package/` deste bootstrap para a raiz do repositório-alvo.
3. Instalar os agentes em `.github/agents/`.
4. Instalar os prompts em `.github/prompts/`.
5. Configurar `.github/CODEOWNERS` com os revisores das specs.
6. Ativar os workflows em `.github/workflows/`.
7. Criar as pastas `docs/analysis/`, `docs/decisions/`, `docs/plans/`, `docs/review/`, `docs/testing/`, `docs/release/`.
8. Copiar os templates para seu projeto:
   - `package/docs/templates/decision-register.md` → `docs/decisions/decision-register.md`
   - `package/docs/templates/questions-for-domain-workshop.md` → `docs/review/questions-for-domain-workshop.md`
   - `package/docs/templates/stakeholder-architecture-input.md` → `docs/decisions/stakeholder-architecture-input.md` (preencher se houver dores e restrições conhecidas)

**Critério de avanço:** repositório configurado, templates copiados, equipe alinhada.

---

## Passo 2 — Preencher o input de stakeholders (opcional, mas recomendado)

**Responsável:** product owner, líder técnico, arquiteto  
**Quando:** antes da Fase 4 (decisão de arquitetura)

**Ações:**
1. Abrir `docs/decisions/stakeholder-architecture-input.md`.
2. Preencher as seções:
   - Dores atuais do sistema (manutenção, performance, segurança, deploy, stack)
   - Expectativas e objetivos do sistema novo (negócio, produto, técnico)
   - Restrições conhecidas (prazo, equipe, tecnologia, integração)
   - Preferências técnicas do time (como insumo, não como determinação)
   - Itens que não devem ser reproduzidos no sistema novo
3. Registrar no campo "Responsável pela coleta" quem consolidou o documento.

**Critério de avanço:** documento preenchido e revisado. Não precisa estar completo neste momento — pode ser incrementado até a Fase 4.

---

## Passo 3 — Executar a Fase 1: Discovery forense do legado

**Responsável:** agente `01-legacy-discovery-assessor` + engenheiro sênior  
**Quando:** primeira fase de trabalho com o agente  
**Prompt a usar:** `/rewrite-kickoff`

**Como executar no GitHub Copilot / VS Code:**
1. Abrir o modo de agente no GitHub Copilot Chat.
2. Digitar `/rewrite-kickoff` no chat ou selecionar o prompt da lista de prompts.
3. Confirmar que o agente `01-legacy-discovery-assessor` está selecionado.
4. Fornecer acesso ao repositório do sistema legado ou anexar os arquivos relevantes.
5. Instruir: "Realize o inventário técnico completo do sistema legado e produza os artefatos esperados."

**O agente vai:**
- mapear módulos, tecnologias, estruturas e padrões
- identificar integrações (internas e externas)
- localizar hotspots de manutenção
- sugerir pontos de corte (SEAMS) para o rewrite
- registrar perguntas e decisões iniciais nos artefatos correspondentes

**Verificar após execução:**
- `docs/analysis/legacy-inventory.md` existe e está completo?
- `docs/analysis/rewrite-seams.md` lista claramente os pontos de corte?
- `docs/decisions/decision-register.md` foi atualizado se houve decisão pendente?

**Ação humana:** revisar o decision-register. Se houver itens pendentes, preencher antes de avançar.

---

## Passo 4 — Revisar e fechar o decision-register

**Responsável:** líder técnico, arquiteto ou product owner (conforme o tipo de decisão)  
**Quando:** após cada fase que gera itens no decision-register

**Como fazer:**
1. Abrir `docs/decisions/decision-register.md`.
2. Ler cada item com status `PENDENTE`.
3. Para cada item: ler o contexto, as opções e a recomendação do agente.
4. Preencher as colunas: **Decisão do revisor**, **Status** (APROVADO/RECUSADO/ADIADO), **Responsável** e **Data**.
5. Salvar o arquivo e commitar a decisão.

**Critério de avanço:** nenhum item com status `PENDENTE` no decision-register.

**Importante:** agentes não continuam enquanto houver itens pendentes. Não tente avançar para a próxima fase sem fechar o decision-register.

---

## Passo 5 — Executar a Fase 2: Extração de regras e comportamento atual

**Responsável:** agente `02-business-rule-extractor` + engenheiro sênior ou tech lead  
**Quando:** após Fase 1 concluída e decision-register sem pendências  
**Prompt a usar:** `/extract-current-behavior`

**Como executar:**
1. Digitar `/extract-current-behavior` ou selecionar o agente `02-business-rule-extractor`.
2. Informar: "Extraia as regras de negócio e o comportamento atual de todos os módulos identificados no inventário. Produza as specs em specifications/current-behavior/."
3. Se a extração for por módulo, executar o agente uma vez por módulo, seguindo a ordem de SEAMS.

**O agente vai:**
- cobrir todos os módulos mapeados
- classificar regras como: confirmada / possível bug / dívida técnica / ambiguidade
- produzir specs por módulo
- gerar o mapa de dependências e a matriz de riscos de migração
- registrar perguntas de domínio no questions-for-domain-workshop

**Verificar após execução:**
- todos os módulos mapeados na Fase 1 possuem spec correspondente?
- `specifications/current-behavior/_module-dependency-map.md` existe?
- `specifications/current-behavior/_migration-risk-matrix.md` existe?
- `docs/review/questions-for-domain-workshop.md` foi atualizado com as perguntas?

---

## Passo 6 — Executar a Fase 3: Verificação e consolidação das specs

**Responsável:** agente `03-specification-verifier` + tech lead  
**Quando:** após Fase 2 concluída e decision-register sem pendências  
**Prompt a usar:** `/challenge-spec`

**Como executar:**
1. Digitar `/challenge-spec` ou selecionar o agente `03-specification-verifier`.
2. Instruir: "Revise as specs em specifications/current-behavior/, identifique lacunas e organize as perguntas para o workshop de domínio."

**O agente vai:**
- revisar completude, consistência e qualidade das specs
- identificar módulos sem cobertura
- adicionar perguntas no formato de **cartões individuais** em `docs/review/questions-for-domain-workshop.md`,  escritas em linguagem de negócio
- marcar specs com status: `Draft`, `Needs Review` ou `Approved`

**Verificar após execução:**
- `docs/review/spec-review-findings.md` existe com achados por módulo?
- `docs/review/questions-for-domain-workshop.md` tem cartões no formato correto (não tabela)?
- Quantos cartões estão marcados como `Obrigatória: SIM`?

---

## Passo 7 — Conduzir o workshop de domínio

**Responsável:** facilitador (tech lead, analista de sistemas ou PM) + especialistas de domínio  
**Quando:** após Fase 3 concluída

**Como fazer:**
1. Abrir `docs/review/questions-for-domain-workshop.md`.
2. Conduzir sessão com especialistas de domínio, priorizando cartões marcados `Obrigatória: SIM`.
3. Registrar respostas no campo **✏️ Resposta do especialista / stakeholder** de cada cartão.
4. Atualizar: **Status** (RESPONDIDA), **Quem respondeu**, **Data**.
5. Para perguntas dispensadas: alterar `Status: DISPENSADA` e registrar o motivo em Observações.
6. Atualizar o Índice de perguntas no início do arquivo.

**Critério de avanço:** nenhum cartão com `Obrigatória: SIM` e `Status: PENDENTE`.

**Importante:** a Fase 4 (decisão de arquitetura) não pode iniciar enquanto perguntas obrigatórias estiverem abertas.

---

## Passo 8 — Executar a Fase 4: Decisão de arquitetura e stack

**Responsável:** agente `04-architecture-decision-advisor` + arquiteto + líder técnico  
**Quando:** após workshop concluído, decision-register sem pendências  
**Prompt a usar:** `/decide-architecture`

**Como executar:**
1. Garantir que `docs/decisions/stakeholder-architecture-input.md` está preenchido (se aplicável).
2. Digitar `/decide-architecture` ou selecionar o agente `04-architecture-decision-advisor`.
3. Instruir: "Analise as specs verificadas, os problemas do legado e as restrições do projeto. Compare ao menos 3 opções de arquitetura e stack e produza os ADRs."

**O agente vai:**
- ler dores do stakeholder-architecture-input (se existir)
- comparar ao menos 3 opções de arquitetura/stack
- documentar trade-offs por opção
- produzir ADRs e a especificação de arquitetura alvo

**Verificar após execução:**
- `docs/adr/ADR-0001-arquitetura-alvo.md` e `ADR-0002-stack-principal.md` existem?
- `specifications/target-architecture/system-architecture.md` existe?
- Os trade-offs negativos das opções recomendadas estão documentados?

**Ação humana:** revisar e aprovar os ADRs antes de avançar. Anotar aprovação explicitamente no decision-register se necessário.

---

## Passo 9 — Executar a Fase 5: Especificação do produto alvo

**Responsável:** agente `05-target-product-spec-author` + product owner + tech lead  
**Quando:** após ADRs aprovados e decision-register sem pendências  
**Prompt a usar:** `/build-target-product-spec`

**Como executar:**
1. Digitar `/build-target-product-spec` ou selecionar o agente `05-target-product-spec-author`.
2. Instruir: "Produza a especificação do produto alvo para todos os módulos, com base nas specs atuais, respostas do workshop e ADRs aprovados."

**O agente vai:**
- definir o escopo do sistema novo
- determinar o que é mantido, corrigido, removido ou redesenhado por módulo
- listar decisões de compatibilidade
- documentar mudanças intencionais de comportamento

**Verificar após execução:**
- `specifications/target-product/system-scope.md` existe?
- Cada módulo mapeado possui `<modulo>-target-behavior.md`?
- `specifications/target-product/intentional-changes.md` está preenchido?

---

## Passo 10 — Executar a Fase 6: Planejamento por fatias

**Responsável:** agente `06-rewrite-planner` + tech lead + product owner  
**Quando:** após Fase 5 concluída e decision-register sem pendências  
**Prompt a usar:** `/plan-rewrite-slices`

**Como executar:**
1. Digitar `/plan-rewrite-slices` ou selecionar o agente `06-rewrite-planner`.
2. Instruir: "Construa o roadmap de rewrite e o backlog de fatias com base nas specs e ADRs aprovados."

**Verificar após execução:**
- `docs/plans/vertical-slices.md` lista fatias ordenadas por prioridade e dependência?
- `docs/plans/definition-of-done.md` define critérios claros para "pronto"?
- `docs/plans/cutover-strategy.md` explica a estratégia de coexistência com o legado?

---

## Passo 11 — Implementar por fatias (Fase 7, iterada)

**Responsável:** agentes `07a-backend-rewriter` e/ou `07b-frontend-rewriter` + engenheiros  
**Quando:** após plano aprovado  
**Prompts a usar:** `/bootstrap-backend-slice`, `/bootstrap-frontend-slice`, `/review-pr-against-spec`

**Por fatia:**
1. Verificar se a spec do módulo existe em `specifications/target-product/`.
2. Digitar `/bootstrap-backend-slice` ou `/bootstrap-frontend-slice` conforme o tipo da fatia.
3. Instruir: "Implemente a fatia [nome] seguindo a spec de [módulo] e respeitando o ADR de arquitetura."
4. Revisar a PR com `/review-pr-against-spec` (agente `07t-pr-quality-reviewer`).
5. Iterar até aprovação.
6. Avançar para a próxima fatia.

**O agente `07t-pr-quality-reviewer` verifica em cada PR:**
- referência à spec
- referência ao ADR
- escopo dentro da fatia
- presença de testes
- ausência de mudança não documentada
- atendimento ao definition-of-done

---

## Passo 12 — Validar com a Fase 8

**Responsável:** agente `08-test-oracle-engineer` + QA  
**Quando:** todas as fatias planejadas implementadas  
**Prompt a usar:** `/generate-tests-from-spec`

**Como executar:**
1. Digitar `/generate-tests-from-spec` ou selecionar o agente `08-test-oracle-engineer`.
2. Instruir: "Produza a matriz de testes a partir das specs e documente as diferenças entre o sistema legado e o novo."

**Verificar após execução:**
- `docs/testing/legacy-vs-modern-diff-log.md` lista todas as diferenças?
- Diferenças intencionais estão marcadas e aprovadas?
- Diferenças não planejadas estão identificadas para correção ou decisão?

**Ação humana:** revisar o diff-log e aprovar as diferenças intencionais antes do cutover.

---

## Passo 13 — Preparar e executar o cutover (Fase 9)

**Responsável:** agente `09-rollout-governor` + engenheiro de plataforma + liderança técnica  
**Quando:** validação concluída e diff-log aprovado  
**Prompt a usar:** `/prepare-cutover`

**Como executar:**
1. Digitar `/prepare-cutover` ou selecionar o agente `09-rollout-governor`.
2. Instruir: "Prepare o runbook de cutover, o plano de rollback e o checklist de desligamento do legado."

**Verificar antes do cutover:**
- `docs/release/release-readiness-checklist.md` sinaliza tudo verde?
- `docs/release/rollback-plan.md` é executável em até 30 minutos?
- Observabilidade está ativa no sistema novo?
- Roteamento gradual ou cutover total está definido?

**Após o cutover:**
- Monitorar por período definido antes de iniciar o desligamento do legado.
- Desligar o legado apenas quando toda a lista em `legacy-decommission-checklist.md` estiver marcada.

---

## Bloqueios mais comuns e como resolver

| Bloqueio | Causa | Resolução |
|---------|-------|-----------|
| Agente para na verificação de pré-requisitos | Artefato de fase anterior faltando | Executar a fase anterior antes de continuar |
| Agente para por decision-register pendente | Decisão humana não registrada | Preencher as colunas obrigatórias do decision-register |
| Agente para por workshop pendente | Perguntas obrigatórias sem resposta | Conduzir workshop com especialistas de domínio |
| PR bloqueada pelo 07t-pr-quality-reviewer | PR sem rastreabilidade a spec ou ADR | Adicionar referências à spec e ao ADR na PR |
| Spec gerada parcialmente (módulos faltando) | Extração não cobriu todos os módulos | Executar 02-business-rule-extractor para os módulos ausentes |
| ADR não aprovado | Time não revisou a decisão de arquitetura | Marcar aprovação explicitamente no decision-register |

---

## Retomando após um bloqueio

1. Identificar qual artefato está faltando ou qual decisão está pendente.
2. Produzir o artefato faltante ou preencher a decisão pendente.
3. Commitar as alterações.
4. Chamar o agente novamente. Ele irá re-verificar os pré-requisitos e prosseguir.

**Não é necessário recomeçar do zero.** Os agentes leem o estado atual dos artefatos e continuam de onde pararam.
