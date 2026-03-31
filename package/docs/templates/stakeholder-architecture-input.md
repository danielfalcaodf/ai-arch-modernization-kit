# Stakeholder and Developer Architecture Input

**Status do artefato:** `Draft` | `Needs Review` | `Approved`  
**Projeto:**  
**Atualizado em:**  
**Responsável pela coleta:**  

---

## Propósito

Este artefato reúne, de forma estruturada, as dores, restrições, expectativas e preferências que stakeholders de negócio e membros do time técnico levantaram sobre o sistema atual e sobre o sistema futuro.

O agente `architecture-decision-advisor` deve ler este arquivo quando ele existir.  
As informações aqui registradas complementam os artefatos de discovery e especificação, e ajudam a fundamentar as decisões de arquitetura com evidências reais do contexto do projeto.

Este arquivo é **opcional**, mas **altamente recomendado** em projetos com:

- alta dívida técnica ou arquitetural acumulada
- restrições de equipe, prazo ou orçamento
- problemas de segurança, compliance ou performance
- stakeholders com expectativas divergentes
- necessidade formal de justificativa de escolha de stack

---

## Seção 1 — Dores atuais do sistema

> Liste os problemas que o time e os stakeholders sentem no dia a dia com o sistema legado.

### 1.1 Problemas de manutenção

| Problema | Frequência | Impacto | Relatado por |
|----------|-----------|---------|-------------|
| — | — | — | — |

### 1.2 Problemas de performance

| Área afetada | Sintoma observado | Frequência | Impacto no negócio | Relatado por |
|-------------|-------------------|-----------|-------------------|-------------|
| — | — | — | — | — |

### 1.3 Problemas de segurança e compliance

| Área afetada | Risco identificado | Gravidade (Alta/Média/Baixa) | Requisito regulatório associado | Relatado por |
|-------------|-------------------|------------------------------|--------------------------------|-------------|
| — | — | — | — | — |

### 1.4 Problemas de deploy e operação

| Problema | Frequência | Impacto no time | Relatado por |
|----------|-----------|----------------|-------------|
| — | — | — | — |

### 1.5 Limitações da stack atual

| Limitação | Área afetada | Impacto na evolução | Relatado por |
|-----------|-------------|---------------------|-------------|
| — | — | — | — |

---

## Seção 2 — Expectativas e objetivos do sistema novo

> O que stakeholders e o time esperam que o sistema novo entregue?

### 2.1 Expectativas de negócio

| Expectativa | Prioridade (Alta/Média/Baixa) | Contexto / justificativa | Relatado por |
|-------------|------------------------------|--------------------------|-------------|
| — | — | — | — |

### 2.2 Expectativas de produto e experiência do usuário

| Expectativa | Prioridade | Público alvo | Relatado por |
|-------------|-----------|-------------|-------------|
| — | — | — | — |

### 2.3 Expectativas do time técnico

| Expectativa | Área de impacto | Prioridade | Relatado por |
|-------------|----------------|-----------|-------------|
| — | — | — | — |

---

## Seção 3 — Restrições conhecidas

> Restrições que a arquitetura nova deve respeitar, independente da decisão técnica.

### 3.1 Restrições de prazo e orçamento

| Restrição | Impacto na arquitetura | Negociável? | Relatado por |
|-----------|----------------------|------------|-------------|
| — | — | — | — |

### 3.2 Restrições de equipe e capacidade

| Restrição | Detalhe | Impacto estimado | Relatado por |
|-----------|---------|----------------|-------------|
| — | — | — | — |

### 3.3 Restrições de tecnologia ou infraestrutura

| Restrição | Origem (contratual, licença, infra, etc.) | Obrigatória? | Relatado por |
|-----------|------------------------------------------|-------------|-------------|
| — | — | — | — |

### 3.4 Restrições de integração e compatibilidade

| Sistema externo | Tipo de integração | Contrato ou SLA existente | Pode ser renegociado? | Relatado por |
|----------------|-------------------|--------------------------|----------------------|-------------|
| — | — | — | — | — |

---

## Seção 4 — Preferências técnicas do time

> Preferências informadas pelo time de engenharia com base em experiência e contexto.

> **Nota:** preferências técnicas são um insumo para a decisão de arquitetura, não uma determinação. O agente `architecture-decision-advisor` avalia essas preferências em conjunto com todos os outros fatores.

| Preferência | Justificativa | Área de impacto | Quem levantou |
|------------|--------------|----------------|--------------|
| — | — | — | — |

---

## Seção 5 — Itens que não devem ser reproduzidos no sistema novo

> O que o time e os stakeholders querem **explicitamente** que não apareça no sistema novo?

| Item a eliminar | Contexto | Impacto esperado ao eliminar | Relatado por |
|----------------|---------|------------------------------|-------------|
| — | — | — | — |

---

## Seção 6 — Informações adicionais relevantes

> Contexto livre que não se encaixa nas seções anteriores mas que pode influenciar a decisão de arquitetura.

---

## Como o agente `architecture-decision-advisor` usa este arquivo

O agente lê este arquivo e incorpora as informações nas seguintes etapas:

1. **Dores atuais (Seção 1):** identificar problemas que a nova arquitetura precisa resolver estruturalmente
2. **Expectativas (Seção 2):** entender o contexto de valor esperado para calibrar a complexidade da solução
3. **Restrições (Seção 3):** filtrar opções arquiteturais inviáveis e ajustar recomendações
4. **Preferências técnicas (Seção 4):** considerar como insumo, não como decisão final
5. **Itens a eliminar (Seção 5):** documentar como requisitos negativos explícitos na arquitetura alvo

O agente **não** deve seguir preferências técnicas cegamente. Ele deve avaliá-las contra os critérios de manutenção, maturidade do ecossistema, risco e aderência ao domínio.
