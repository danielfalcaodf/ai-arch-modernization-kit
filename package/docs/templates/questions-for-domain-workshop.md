# Perguntas para Workshop de Domínio

**Status do artefato:** `Draft` | `Needs Review` | `Approved`  
**Projeto:**  
**Fase de origem:**  
**Atualizado em:**  
**Facilitador do workshop:**  

---

## Para o facilitador: como usar este artefato

Este arquivo reúne perguntas que precisam ser respondidas por especialistas de domínio, Product Owner ou usuários-chave antes que o projeto possa avançar.

Cada pergunta tem um campo **Obrigatória**:

- **SIM** — bloqueia o pipeline automaticamente. Nenhum agente avança enquanto não houver resposta preenchida e status `RESPONDIDA`.
- **NÃO** — enriquece a especificação, mas não bloqueia o avanço.

**Como conduzir o workshop:**

1. Percorra as perguntas marcadas `Obrigatória: SIM` com prioridade.
2. Preencha o campo **Resposta** diretamente no cartão da pergunta correspondente.
3. Atualize o campo **Status** para `RESPONDIDA` ou `DISPENSADA`.
4. Preencha **Quem respondeu** e **Data**.

**Regra de bloqueio:** todo agente deve verificar este arquivo antes de iniciar. Se houver qualquer pergunta com `Obrigatória: SIM` e `Status: PENDENTE`, a execução é interrompida.

---

## Para os agentes: como escrever perguntas

Ao registrar uma pergunta neste arquivo, siga estas regras obrigatórias:

**1. Escreva em linguagem de negócio.**

Não use nomes de variáveis, funções, campos de banco de dados, nomes de tabelas ou qualquer termo que exija conhecer o código para entender.

> ❌ `O campo "type" aceita qualquer string? O seeder usa randomLetter().`  
> ✅ `O sistema permite diferentes tipos de produto? Se sim, quais são esses tipos e quem tem permissão para defini-los?`

> ❌ `O método processOrder() deve lançar exception ou retornar null em caso de estoque zerado?`  
> ✅ `O que deve acontecer quando um cliente tenta comprar um produto que está sem estoque? O pedido é recusado, fica em espera ou é parcialmente atendido?`

**2. Escreva como se fosse explicar para alguém que nunca viu o código.**

Se a pergunta exige saber "como o sistema foi construído" para ser entendida, ela precisa ser reescrita.

**3. Ofereça opções sempre que possível.**

Em vez de uma pergunta aberta, liste as possibilidades conhecidas e peça ao especialista que escolha ou corrija.

**4. Seja direto sobre o impacto.**

Diga o que fica bloqueado ou ambíguo se a pergunta não for respondida, em termos de negócio.

---

## Índice de perguntas

| ID | Módulo | Obrigatória | Status |
|----|--------|-------------|--------|
| WRK-001 | — | SIM | PENDENTE |

---

## Perguntas

---

### WRK-001

**Obrigatória:** SIM — bloqueia o pipeline  
**Fase:** —  
**Agente:** —  
**Módulo:** —  
**Status:** PENDENTE  

**Pergunta:**
> —

**Por que precisamos dessa resposta:**
—

**O que fica travado se não respondermos:**
—

**Tipo de resposta esperada:**
- [ ] Opção A: —
- [ ] Opção B: —
- [ ] Outro: ___________________

---

**✏️ Resposta do especialista / stakeholder:**
> *(aguardando preenchimento)*

**Quem respondeu:** —  
**Data:** —  
**Observações:** —

---

## Exemplo de preenchimento

---

### WRK-001 *(exemplo)*

**Obrigatória:** SIM — bloqueia o pipeline  
**Fase:** Fase 2 - Extração de regras  
**Agente:** business-rule-extractor  
**Módulo:** Aprovação de pedidos  
**Status:** RESPONDIDA  

**Pergunta:**
> Quando um cliente faz um pedido, o sistema permite aprovar apenas parte dos itens — por exemplo, aprovar 3 de 5 produtos — ou o pedido precisa ser aprovado ou recusado como um todo?

**Por que precisamos dessa resposta:**
O sistema atual parece ter os dois comportamentos em momentos diferentes, o que gera contradição. A resposta define qual é a regra real para o sistema novo.

**O que fica travado se não respondermos:**
Não conseguimos definir como a tela de aprovação deve funcionar nem como os testes de pedido devem ser escritos.

**Tipo de resposta esperada:**
- [x] Opção A: Aprovação total apenas (aprova ou recusa o pedido inteiro)
- [ ] Opção B: Aprovação parcial permitida (item a item)
- [ ] Outro: ___________________

---

**✏️ Resposta do especialista / stakeholder:**
> Apenas aprovação total. A aprovação parcial existia antes de 2021, mas foi removida. O sistema antigo ainda tem resquícios desse comportamento, mas ele não deve ser mantido no sistema novo.

**Quem respondeu:** Ana Paula (Product Owner)  
**Data:** 2024-03-12  
**Observações:** Verificar se existem pedidos com aprovação parcial na base histórica que precisem de migração.

---

## Categorias de pergunta

Use as categorias abaixo para priorizar o workshop. Inclua a categoria no campo **Módulo** quando relevante.

| Categoria | Descrição | Obrigatória? |
|-----------|-----------|-------------|
| **R — Regra de negócio** | Define comportamento central do sistema | Sempre SIM |
| **C — Compatibilidade** | O que deve ser mantido por contrato, integração ou expectativa do usuário | Sempre SIM |
| **A — Ambiguidade** | Comportamento do sistema atual que é incerto ou contraditório | SIM se afeta fluxos principais |
| **G — Governança** | Obrigações regulatórias, fiscais, contratuais ou de segurança | Sempre SIM |
| **E — Expectativa de produto** | O que stakeholders ou usuários esperam do sistema novo | Geralmente NÃO |

---

## Protocolo pós-workshop

1. Após o workshop, o facilitador preenche as respostas diretamente em cada cartão.
2. Atualiza o **Índice de perguntas** com os novos status.
3. O agente seguinte relê o arquivo e confirma que todas as perguntas obrigatórias estão `RESPONDIDA` antes de iniciar.
4. Perguntas dispensadas recebem `Status: DISPENSADA` e motivo em Observações.
