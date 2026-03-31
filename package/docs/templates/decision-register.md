# Decision Register

**Status do artefato:** `Draft` | `Needs Review` | `Approved`  
**Projeto:**  
**Atualizado em:**  
**Responsável pelo registro:**  

---

## Para o revisor: como usar este artefato

Este arquivo concentra todas as decisões bloqueantes identificadas pelos agentes durante o pipeline.

**Regra de bloqueio:** todo agente lê este arquivo antes de iniciar. Se houver qualquer cartão com **Status: PENDENTE** e o campo **✏️ Decisão do revisor** não preenchido, a execução é interrompida.

**Como revisar e responder:**

1. Leia o **Contexto** e as **Opções consideradas** de cada cartão pendente.
2. Marque com `[x]` a opção escolhida no campo **✏️ Decisão do revisor**.
3. Preencha **Responsável**, **Data** e **Observações**.
4. Atualize o campo **Status final** para `APROVADO`, `RECUSADO` ou `ADIADO`.
5. Atualize o **Índice** no topo do arquivo com o novo status.

---

## Para os agentes: como registrar uma decisão

Quando identificar uma decisão bloqueante, adicione um **cartão individual** seguindo o formato do `decision-card-template.md`. Não use tabelas.

**Estrutura obrigatória de cada cartão:**

- Cabeçalho `### DEC-XXX` com campos Status, Fase, Agente de origem e Tema
- **Contexto:** 3 a 6 linhas explicando por que a decisão existe e qual é o impacto
- **Opções consideradas:** lista com checkboxes `[ ]`, descrição e impacto de cada opção
- **Recomendação do agente:** qual opção recomenda e por quê (1-2 linhas)
- **Recomendação padrão se não houver resposta:** caminho a seguir se não houver retorno humano
- **Riscos se não decidir:** o que trava ou piora se a decisão ficar em aberto
- Separador `---`
- Campos de decisão humana em branco: checkboxes de opção, Responsável, Data, Observações, Status final

Atualize o **Índice** no topo do arquivo com uma linha para cada novo DEC-XXX.

---

## Índice de decisões

| ID | Tema | Fase | Agente | Status |
|----|------|------|--------|--------|
| DEC-001 | — | — | — | PENDENTE |

---

## Decisões

---

### DEC-001

**Status:** PENDENTE  
**Fase:** —  
**Agente de origem:** —  
**Tema:** —  

**Contexto:**
> —

**Opções consideradas:**
- [ ] **Opção A:** —
  - Impacto: —
- [ ] **Opção B:** —
  - Impacto: —

**Recomendação do agente:** —

**Recomendação padrão se não houver resposta:** —

**Riscos se não decidir:**
> —

---

**✏️ Decisão do revisor:**
- [ ] Opção A
- [ ] Opção B
- [ ] Alternativa: ___________________
- [ ] Adiado

**Responsável:** —  
**Data:** —  
**Observações:** —  
**Status final:** `PENDENTE` → `APROVADO` / `RECUSADO` / `ADIADO`

---

## Exemplo de preenchimento

---

### DEC-001 *(exemplo)*

**Status:** APROVADO  
**Fase:** Fase 1 - Discovery  
**Agente de origem:** legacy-discovery-assessor  
**Tema:** Incluir módulo de relatórios no inventário inicial?  

**Contexto:**
> O módulo de relatórios possui lógica de negócio em SQL e é raramente modificado. Incluí-lo aumenta o tempo do discovery, mas pode revelar regras relevantes para o produto alvo. A decisão define o escopo da Fase 1 e impacta o que o extrator de regras vai cobrir na Fase 2.

**Opções consideradas:**
- [ ] **Opção A:** Incluir no inventário completo da Fase 1
  - Impacto: +3 dias, descoberta antecipada de possíveis regras fiscais
- [x] **Opção B:** Documentar superficialmente agora, aprofundar na Fase 2
  - Impacto: Fase 1 dentro do prazo; risco de lacuna no mapeamento inicial

**Recomendação do agente:** Opção B — o módulo pode ser aprofundado na Fase 2 sem bloquear o inventário principal.

**Recomendação padrão se não houver resposta:** Opção B após 2 dias úteis sem retorno.

**Riscos se não decidir:**
> O extrator de regras pode trabalhar com escopo incompleto e gerar specs parciais na Fase 2.

---

**✏️ Decisão do revisor:**
- [ ] Opção A
- [x] Opção B
- [ ] Alternativa: ___________________
- [ ] Adiado

**Responsável:** Arquiteto líder  
**Data:** 2024-03-10  
**Observações:** Reavaliar se o módulo de relatórios tiver regras fiscais vinculadas.  
**Status final:** APROVADO

---

## Regras de reabertura

Uma decisão aprovada só pode ser reaberta se ocorrer ao menos uma das seguintes condições:

1. **Conflito técnico material** descoberto depois da aprovação
2. **Impacto regulatório, financeiro, contratual ou operacional** relevante
3. **Incompatibilidade comprovada** com outra decisão aprovada

Ao reabrir, o agente deve registrar no novo cartão:
- qual decisão está sendo tensionada (ID)
- qual evidência nova surgiu
- qual risco existe se a decisão for mantida

---

## Histórico de decisões arquivadas

Mova aqui os cartões com status `APROVADO` ou `RECUSADO` há mais de 30 dias para manter a seção principal enxuta.

| ID | Tema | Decisão | Status | Data | Observações |
|----|------|---------|--------|------|-------------|
| — | — | — | — | — | — |
