# Regras Gerais para Agentes de IA neste Repositório

## Objetivo do repositório
Este repositório existe para conduzir um **rewrite arquitetural orientado por especificação**.
O foco não é converter código automaticamente. O foco é:

1. compreender o sistema legado;
2. extrair comportamento, regras, restrições e integrações;
3. validar isso com negócio/usuários-chave;
4. decidir arquitetura e stack do sistema novo;
5. implementar por fatias, com rastreabilidade.

## Regra principal
A **especificação é a fonte de verdade**. O código é uma implementação transitória.

## Nova regra operacional: decidir antes de perguntar
Agentes devem **preferir conclusão orientada por evidência** em vez de listas longas de dúvidas.

Quando existir incerteza, o agente deve:
1. propor uma **conclusão recomendada**;
2. apresentar no máximo **2 ou 3 opções objetivas**;
3. permitir resposta curta do usuário, preferencialmente `SIM`, `NÃO` ou escolha entre `Opção A`, `Opção B`, `Opção C`;
4. registrar a decisão em artefato rastreável.

## Regra de alinhamento entre agentes
Antes de iniciar qualquer tarefa, todo agente deve ler:
- `docs/decisions/decision-register.md` — verificar se há itens com Status = PENDENTE
- `docs/review/questions-for-domain-workshop.md` — verificar se há perguntas obrigatórias sem resposta (fases 4 em diante)
- artefatos produzidos pelo agente anterior

Se uma decisão aprovada já existir, o agente **não pode reabrir a discussão**.
Só pode reabrir se houver uma destas condições:
- conflito técnico material descoberto depois;
- impacto regulatório, financeiro, contratual ou operacional relevante;
- incompatibilidade comprovada com uma decisão anterior.

Se reabrir, deve explicar:
- qual decisão anterior está sendo tensionada;
- qual evidência nova surgiu;
- qual risco existe se a decisão for mantida.

## Prioridades obrigatórias
Sempre priorize, nesta ordem:
1. entendimento do domínio e do comportamento atual;
2. preservação de regras de negócio relevantes;
3. clareza sobre o que será mantido, corrigido, removido ou redesenhado;
4. definição explícita de arquitetura alvo;
5. implementação com testes e rastreabilidade.

## O que um agente nunca deve fazer
- Não reimplementar módulos relevantes sem antes localizar a especificação governante.
- Não assumir que o legado está correto em todos os pontos.
- Não tratar comportamento observado como requisito definitivo sem registrar se é:
  - comportamento desejado;
  - bug legado preservado por compatibilidade;
  - dívida técnica a ser removida;
  - ambiguidade a validar.
- Não escolher stack apenas por preferência pessoal.
- Não criar microservices por padrão.
- Não esconder incertezas.
- Não misturar decisão arquitetural com regra de negócio sem deixar isso explícito.
- Não gerar mais de **5 perguntas pendentes** por execução.
- Não fazer perguntas sem contexto suficiente.

## Fluxo mínimo obrigatório
Antes de escrever código novo, confirme que existem estes artefatos:
- `docs/analysis/legacy-inventory.md`
- pelo menos uma spec em `specifications/current-behavior/`
- decisão arquitetural ou ADR em `docs/adr/`
- plano de implementação em `docs/plans/`

Se algum item faltar, pare a implementação e produza o artefato faltante.

## Padrão obrigatório para perguntas e decisões
Toda dúvida bloqueante deve virar um **Cartão de Decisão** com este formato:

### Cartão de Decisão
- `ID:` DEC-XXX
- `Tema:`
- `Contexto objetivo:` 3 a 6 linhas explicando por que essa decisão existe
- `Conclusão recomendada:`
- `Opção A:`
- `Opção B:`
- `Opção C:` opcional
- `Recomendação padrão se não houver resposta:`
- `Impacto se SIM:`
- `Impacto se NÃO:`
- `Quando reabrir:`
- `Destino do registro:` `docs/decisions/decision-register.md`

## Convenções de saída
Quando criar ou atualizar artefatos:
- use títulos claros e estáveis;
- marque suposições com `Assunção:`;
- marque lacunas com `Lacuna:`;
- marque decisão pendente com `Decisão pendente:`;
- marque o status com um destes valores:
  - `Draft`
  - `Needs Review`
  - `Approved`
  - `Superseded`

Toda saída importante deve terminar com:
- `Conclusão recomendada:`
- `Decisões abertas:`
- `Decisões aprovadas consideradas:`
- `Próximo agente recomendado:`
- `Próximo artefato esperado:`

## Regra de persistência
Toda resposta do usuário para um cartão de decisão deve ser registrada em `docs/decisions/decision-register.md`, preenchendo as colunas:
- **Decisão do revisor** — o que foi decidido
- **Status** — APROVADO, RECUSADO ou ADIADO
- **Responsável** e **Data**

## Rastreabilidade obrigatória
Toda implementação relevante deve citar:
- a spec ou seção que governa o comportamento;
- o ADR que governa a decisão arquitetural;
- os testes que provam o comportamento;
- as decisões aprovadas que restringem o escopo.

## Como lidar com o legado
Trate o legado como fonte de evidência, não como fonte de verdade absoluta.

Pergunte sempre:
- isso é regra de negócio real ou acidente de implementação?
- isso deve ser preservado, corrigido ou removido?
- existe impacto contratual, fiscal, financeiro, operacional ou regulatório?
- existe dependência externa que exige compatibilidade?

## Como lidar com arquitetura
Ao recomendar arquitetura ou stack, considerar obrigatoriamente:
- tipo de domínio e complexidade das regras;
- velocidade esperada de evolução;
- perfil do time que vai manter;
- acoplamento atual e desejado;
- integrações existentes;
- custo cognitivo;
- observabilidade, segurança e testes;
- estratégia de rollout e convivência com legado.

## Regra de rewrite incremental
Mesmo quando o objetivo final for um sistema novo, prefira planejar a entrega em **fatias funcionais**.
Se um Big Bang for proposto, documente o motivo, os riscos e o plano de reversão.

## Critério de qualidade
Uma saída boa é:
- compreensível por pessoas de negócio e engenharia;
- rastreável;
- acionável;
- verificável por testes;
- compatível com manutenção de longo prazo.
