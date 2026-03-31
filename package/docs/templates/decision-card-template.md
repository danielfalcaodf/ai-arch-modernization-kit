# Decision Card Template

Use este formato para registrar uma decisão bloqueante em `docs/decisions/decision-register.md`.

Cada decisão é um **cartão individual** dentro do arquivo, identificado por `### DEC-XXX`. O arquivo também mantém um Índice compacto no topo para visão geral.

---

## Estrutura do cartão

---

### DEC-XXX

**Status:** PENDENTE  
**Fase:** [Fase 1 - Discovery | Fase 2 - Extração de regras | ...]  
**Agente de origem:** [nome do agente]  
**Tema:** [título curto, máx. 10 palavras]  

**Contexto:**
> 3 a 6 linhas explicando por que essa decisão existe e qual é o impacto se não for tomada agora.

**Opções consideradas:**
- [ ] **Opção A:** [descrição breve]
  - Impacto: [custo, prazo, risco, qualidade]
- [ ] **Opção B:** [descrição breve]
  - Impacto: [custo, prazo, risco, qualidade]
- [ ] **Opção C** (se aplicável): [descrição breve]
  - Impacto: [custo, prazo, risco, qualidade]

**Recomendação do agente:** Opção [X] — [justificativa em 1-2 linhas]

**Recomendação padrão se não houver resposta:** [qual caminho seguir automaticamente após [prazo]]

**Riscos se não decidir:**
> [O que pode dar errado ou travar o pipeline se a decisão ficar em aberto.]

---

**✏️ Decisão do revisor:**
- [ ] Opção A
- [ ] Opção B
- [ ] Opção C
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
