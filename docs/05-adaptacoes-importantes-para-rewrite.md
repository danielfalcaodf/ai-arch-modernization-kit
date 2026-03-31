# Adaptações do modelo SpecOps para rewrite arquitetural

Este kit é baseado na metodologia [SpecOps (Specification-Driven Legacy System Modernization)](https://github.com/spec-ops-method/spec-ops), adaptada para um cenário específico: modernização ou reescrita de sistemas legados onde o objetivo não é apenas portar o código, mas redesenhar a arquitetura e corrigir problemas estruturais. Veja também o site oficial: [spec-ops.ai](https://spec-ops.ai/).

Este documento descreve o que foi mantido, o que foi adaptado e por quê.

---

## O que foi mantido do SpecOps original

- **Especificação antes de código**: nenhum agente de implementação inicia sem spec aprovada.
- **Preservação de conhecimento antes de tradução**: o comportamento atual é capturado e validado antes de qualquer decisão sobre o sistema novo.
- **Especialistas de domínio validam as specs**: o workshop de domínio é etapa formal do processo.
- **IA assiste na análise e na implementação**: os agentes produzem artefatos e implementam fatias, mas decisões críticas são humanas.
- **Mudanças fluem pela especificação**: qualquer alteração de comportamento deve ser documentada nas specs antes de ser implementada.

---

## O que foi adaptado e por quê

### 1. Separação entre comportamento atual e produto alvo

No SpecOps clássico, a especificação tende a ser única, com foco na equivalência entre legado e sistema novo.

Neste kit, existem duas camadas distintas:

- `specifications/current-behavior/`: o que o sistema legado faz, incluindo bugs preservados por compatibilidade, ambiguidades e dívidas técnicas identificadas.
- `specifications/target-product/`: o que o sistema novo deve fazer, incluindo mudanças intencionais de comportamento.

**Por quê:** em rewrites arquiteturais, parte do legado não deve ser replicada. Misturar o que o legado faz com o que o sistema novo vai fazer gera specs inconsistentes e decisões de implementação ambíguas.

---

### 2. Fase formal obrigatória de decisão de arquitetura

O SpecOps clássico assume que a arquitetura do sistema novo já está definida. Neste kit, a Fase 4 (`architecture-decision-advisor`) é obrigatória e produz ADRs formais antes de qualquer implementação.

**Por quê:** o principal problema de muitos sistemas legados é arquitetural. Não faz sentido reescrever sobre a mesma arquitetura ruim. A decisão de arquitetura deve ser tomada com base em evidências e documentada de forma auditável.

---

### 3. Recomendação de stack baseada em evidências, não em preferência

O agente `architecture-decision-advisor` é instruído a comparar ao menos 3 opções antes de recomendar. Restrições consideradas obrigatoriamente:

- complexidade do domínio;
- perfil e experiência do time;
- custo operacional real;
- integrações existentes;
- exigências de escalabilidade comprovadas, não especulativas;
- tipo de frontend necessário;
- estratégia de testes e rollout.

**Por quê:** decisões de stack por preferência pessoal são uma das causas de novos sistemas que repetem os problemas do legado.

---

### 4. Encadeamento por artefatos versionados

Como o GitHub Copilot em GitHub.com não suporta handoffs em custom agents, o pipeline foi projetado para funcionar sem handoff automático. Cada agente lê os artefatos da fase anterior no repositório e escreve os da fase atual.

**Por quê:** artefatos versionados no repositório garantem rastreabilidade, reprodutibilidade e revisão humana a qualquer ponto do processo.

---

### 5. Preferência por fatias sobre Big Bang

Mesmo quando o sistema novo é construído do zero, o plano produzido pelo `rewrite-planner` deve priorizar fatias verticais com critérios de pronto definidos e estratégia de coexistência com o legado.

**Por quê:** rewrites Big Bang têm taxa de falha historicamente alta. Fatias verticais permitem validação contínua, feedback real e redução do risco de perda de progresso.

---

### 6. Bloqueio automático por decisão pendente

Todos os agentes verificam o estado do decision-register antes de iniciar. Se houver decisões pendentes, a execução para.

**Por quê:** agentes que avançam sem resolver decisões abertas geram artefatos inconsistentes, que precisarão ser refeitos.

---

### 7. Registro formal de decisões e workshop de domínio

O decision-register e as perguntas do workshop de domínio são artefatos formais do processo, versionados, revisados e referenciados pelos agentes das fases seguintes.

**Por quê:** em projetos de modernização de longa duração, as decisões tomadas no início são frequentemente esquecidas ou contestadas. O registro formal garante rastreabilidade histórica e evita que debates encerrados sejam reabertos sem nova evidência.
