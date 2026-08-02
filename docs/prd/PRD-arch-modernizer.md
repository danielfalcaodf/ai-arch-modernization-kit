# PRD — `arch-modernizer`

**Product Requirements Document · Plugin Framework de IA para Modernização de Sistemas Legados**

| Campo | Valor |
|-------|-------|
| Documento | PRD-001 |
| Produto | `arch-modernizer` |
| Versão do documento | 1.0 |
| Status | `Needs Review` |
| Responsável | Daniel Falcão |
| Última atualização | 2026-08-02 |
| Documentos relacionados | [`CLAUDE.md`](../../CLAUDE.md) · [`docs/01-metodologia-pratica.md`](../01-metodologia-pratica.md) · [`docs/10-playbook-de-execucao.md`](../10-playbook-de-execucao.md) |

---

## 1. Sumário executivo

O `arch-modernizer` é um **plugin framework de IA para Claude Code** que transforma a
modernização de sistemas legados de um exercício artesanal e dependente de indivíduos em
um **processo executável, auditável e reprodutível**.

Ele empacota, em uma unidade instalável, quatro classes de componentes — **agentes**
(papéis especializados), **comandos** (entrypoints de fase), **skills** (método sob
demanda) e **hooks** (gates determinísticos de governança) — que juntos conduzem uma
equipe da arqueologia do legado até o desligamento do sistema antigo em produção.

A diferença estrutural em relação a "usar IA para reescrever código" é o **sequenciamento
obrigatório com bloqueio**: nenhum código é produzido antes de o comportamento atual estar
documentado, as regras de negócio validadas com especialistas de domínio, e as decisões de
arquitetura registradas em ADRs aprovados. O framework **impede** o atalho — não apenas
desaconselha.

---

## 2. Contexto e problema

### 2.1 O problema de negócio

Reescritas de sistemas legados falham com regularidade previsível. As causas dominantes não
são de capacidade técnica:

| Causa | Sintoma observável | Custo |
|-------|--------------------|-------|
| **Conhecimento não extraído** | Regra de negócio existe só no código ou na cabeça de uma pessoa | Regra perdida descoberta em produção |
| **Comportamento confundido com requisito** | Bug legado replicado como "é assim que funciona" | Dívida transportada para o sistema novo |
| **Arquitetura por preferência** | Stack escolhida por familiaridade ou tendência | Sistema novo insustentável em 24 meses |
| **Decisão informal** | "Combinamos no Slack" | Retrabalho, decisão reaberta indefinidamente |
| **Big bang** | Cutover único, sem convivência | Rollback impossível, janela de risco enorme |
| **Sem rastreabilidade** | Não se sabe qual código atende qual regra | Auditoria e compliance inviáveis |

### 2.2 O problema com IA aplicada ingenuamente

Assistentes de IA **aceleram** a produção de código — e, sem processo, aceleram também a
produção dos erros acima. O risco específico:

- IA traduz sintaxe com facilidade e **perde intenção** com a mesma facilidade.
- IA produz volume de artefato que ninguém revisa, criando **falsa sensação de cobertura**.
- Instruções em prompt são **sugestões**: o modelo pode ignorá-las sob pressão de contexto.

### 2.3 Por que o kit atual não basta

O repositório hoje entrega um kit para GitHub Copilot com 11 agentes, 12 prompts e 4
arquivos de instruções. Limitações estruturais medidas:

| # | Limitação | Consequência |
|---|-----------|--------------|
| L1 | Instalação por `cp -r package/.` | Sem versionamento, sem atualização, sem rollback |
| L2 | Bloqueio depende do modelo obedecer ao prompt | Governança contornável — o gate é retórico |
| L3 | Método misturado ao papel do agente | Prompts longos, contexto desperdiçado, manutenção duplicada |
| L4 | `applyTo` por glob (`.instructions.md`) | Conceito inexistente no Claude Code |
| L5 | Estado do pipeline implícito | Usuário não sabe em que fase está nem o que falta |
| L6 | Acoplado a uma única superfície | Não roda em Claude Code, CI, ou outros agentes |

**Este PRD trata da evolução que remove L1–L6.**

---

## 3. Visão de produto

> Instalar um plugin e ter, em minutos, uma esteira de modernização com governança
> executável — em vez de meses montando processo, templates e disciplina do zero.

**Statement de posicionamento**

Para **times de engenharia responsáveis por reescrever sistemas críticos**,
que precisam **preservar regras de negócio enquanto redesenham arquitetura**,
o `arch-modernizer` é um **plugin framework de IA**
que **conduz e trava o processo em fases verificáveis**.
Diferente de **assistentes de código genéricos**, ele **trata especificação como fonte de
verdade e impede a produção de código sem lastro rastreável**.

---

## 4. Objetivos, não-objetivos e métricas

### 4.1 Objetivos

| ID | Objetivo | Métrica de sucesso |
|----|----------|--------------------|
| G1 | Reduzir o tempo de bootstrap de uma iniciativa de modernização | De semanas para **< 1 dia** até o primeiro inventário do legado |
| G2 | Garantir rastreabilidade `spec → ADR → código → teste` | **100%** dos PRs de implementação citam spec e ADR |
| G3 | Tornar a governança inviolável por engano | **0** merges de código de fatia com decisão obrigatória `PENDENTE` |
| G4 | Reduzir regressão de regra de negócio no cutover | **≥ 90%** das regras críticas com teste derivado de spec |
| G5 | Tornar o framework atualizável | Atualização de versão em **1 comando**, sem perder artefatos do projeto |
| G6 | Reduzir custo de contexto por execução | **≥ 40%** de redução de tokens de instrução vs. kit atual (via skills sob demanda) |

### 4.2 Não-objetivos

| # | Fora de escopo | Motivo |
|---|----------------|--------|
| N1 | Conversão automática de código legado (transpiler) | O produto é entendimento e decisão, não tradução sintática |
| N2 | Executar migração de dados | Depende de infraestrutura e dados reais do cliente |
| N3 | Substituir revisão humana | Checkpoints humanos são requisito, não fricção a eliminar |
| N4 | Hospedar ou executar o sistema modernizado | O framework produz artefatos e código; deploy é do time |
| N5 | Suporte a IDEs além de Claude Code e Copilot na v1 | Foco em profundidade antes de amplitude |
| N6 | Interface gráfica / dashboard web | v1 é nativa ao terminal e ao Git |

### 4.3 Métricas de adoção

| Métrica | Alvo v1 (90 dias pós-lançamento) |
|---------|----------------------------------|
| Instalações via marketplace | 200 |
| Projetos que chegam à Fase 4 (arquitetura decidida) | 30% dos instalados |
| Projetos que chegam à Fase 7 (código de fatia) | 15% dos instalados |
| Issues de bug críticas abertas | < 5 |

---

## 5. Personas e casos de uso

### 5.1 Personas

| Persona | Papel | Necessidade primária | Critério de sucesso pessoal |
|---------|-------|----------------------|------------------------------|
| **Ana — Arquiteta / Tech Lead** | Conduz o pipeline | Decidir arquitetura com evidência defensável | Consegue justificar cada escolha em comitê |
| **Bruno — Engenheiro sênior** | Implementa fatias | Saber exatamente o que implementar e por quê | Não descobre requisito em code review |
| **Clara — Product Owner** | Valida domínio | Entender perguntas sem ler código | Responde workshop sem tradutor técnico |
| **Diego — Especialista de domínio** | Fonte de verdade do negócio | Ser perguntado em linguagem que domina | Nenhuma regra crítica dele se perde |
| **Elisa — Governança / Auditoria** | Presta contas | Trilha de decisão íntegra | Consegue reconstruir qualquer decisão |

### 5.2 Casos de uso principais

| ID | Caso de uso | Ator | Resultado esperado |
|----|-------------|------|--------------------|
| UC-01 | Instalar o framework em um repositório de modernização | Ana | Estrutura, agentes, comandos e gates ativos |
| UC-02 | Levantar o inventário forense do legado | Ana | Módulos, integrações, hotspots e SEAMS mapeados |
| UC-03 | Extrair regras de negócio módulo a módulo | Bruno | Specs de comportamento atual versionadas |
| UC-04 | Desafiar specs e gerar perguntas de workshop | Ana | Cartões `WRK-*` em linguagem de negócio |
| UC-05 | Conduzir workshop e registrar respostas | Clara, Diego | Perguntas obrigatórias respondidas |
| UC-06 | Decidir arquitetura comparando ≥ 3 opções | Ana | ADRs aprovados + matriz de opções |
| UC-07 | Especificar o produto alvo | Clara, Ana | O que mantém, corrige, remove, redesenha |
| UC-08 | Planejar fatias verticais e cutover | Ana | Roadmap, DoD e estratégia de coexistência |
| UC-09 | Implementar uma fatia com rastreabilidade | Bruno | Código + testes citando spec e ADR |
| UC-10 | Revisar PR contra a spec | Bruno | Aprovação com rastreabilidade verificada |
| UC-11 | Gerar testes-oráculo e diff legado × novo | Bruno | Matriz spec→teste e diff log |
| UC-12 | Preparar cutover com rollback | Ana, Elisa | Runbook, rollback < 30 min, checklist |
| UC-13 | Auditar a cadeia de decisões | Elisa | Trilha completa reconstruída |
| UC-14 | Atualizar o framework sem perder artefatos | Ana | Componentes novos, artefatos do projeto intactos |

---

## 6. Arquitetura da solução

Referência completa em [`CLAUDE.md §3`](../../CLAUDE.md). Resumo para efeito de requisitos:

```
L5 · DISTRIBUIÇÃO   marketplace.json · plugin.json · SemVer
L4 · ORQUESTRAÇÃO   commands/ (12)  ·  agents/ (11)
L3 · CONHECIMENTO   skills/ (8)
L2 · GOVERNANÇA     hooks/ · scripts/ · rules/
L1 · ARTEFATOS      specifications/ · docs/  (estado no Git)
```

**Decisões arquiteturais fundadoras**

| ID | Decisão | Alternativa descartada | Razão |
|----|---------|------------------------|-------|
| A1 | Estado do pipeline no sistema de arquivos versionado | Estado em sessão / banco externo | Auditável, revisável em PR, sobrevive a troca de ferramenta |
| A2 | Governança em hooks determinísticos | Instrução em prompt | Prompt é sugestão; hook nega a chamada de ferramenta |
| A3 | Método em skills, papel em agentes | Tudo no prompt do agente | Reduz contexto, elimina duplicação, permite método profundo |
| A4 | Distribuição por plugin marketplace | `cp -r` de diretório | Versionamento, atualização e rollback |
| A5 | Fonte canônica única + build para Copilot | Manter duas árvores à mão | Elimina divergência entre superfícies |
| A6 | Handoff por artefato, sem orquestrador automático | Cadeia automática entre agentes | Preserva o checkpoint humano — que é o produto |

---

## 7. Requisitos funcionais

Prioridade: **P0** = obrigatório para v1 · **P1** = importante · **P2** = desejável.

### 7.1 Épico E1 — Distribuição e instalação

| ID | Requisito | Prioridade |
|----|-----------|------------|
| RF-001 | O framework DEVE ser distribuído como plugin instalável via `/plugin install arch-modernizer@ai-arch-modernization-kit` | P0 |
| RF-002 | O repositório DEVE expor `.claude-plugin/marketplace.json` válido na raiz | P0 |
| RF-003 | O plugin DEVE declarar `name`, `version`, `description`, `author`, `license` e `keywords` em `.claude-plugin/plugin.json` | P0 |
| RF-004 | O plugin DEVE seguir SemVer, com `CHANGELOG.md` por release | P0 |
| RF-005 | A atualização de versão NÃO DEVE alterar, sobrescrever ou remover artefatos gerados no repositório-alvo (`docs/**`, `specifications/**`) | P0 |
| RF-006 | O comando `/arch-modernizer:init` DEVE criar a árvore de diretórios do projeto-alvo e os arquivos-semente (decision register, workshop, stakeholder input) | P0 |
| RF-007 | `/arch-modernizer:init` DEVE ser idempotente: reexecução não sobrescreve arquivo existente com conteúdo | P0 |
| RF-008 | O framework DEVE detectar instalação prévia e reportar a versão em uso | P1 |
| RF-009 | O repositório DEVE gerar a distribuição GitHub Copilot (`package/`) a partir da fonte canônica por script de build | P1 |
| RF-010 | O build Copilot DEVE falhar se `package/` estiver divergente da fonte (verificação em CI) | P2 |

### 7.2 Épico E2 — Agentes especializados

| ID | Requisito | Prioridade |
|----|-----------|------------|
| RF-011 | O plugin DEVE fornecer 11 agentes, um por papel de fase, conforme §6 do `CLAUDE.md` | P0 |
| RF-012 | Cada agente DEVE declarar frontmatter com `name`, `description`, `tools` e `model` | P0 |
| RF-013 | O `description` de cada agente DEVE indicar a fase e a condição de uso, permitindo delegação correta | P0 |
| RF-014 | Cada agente DEVE declarar entradas obrigatórias como caminhos de artefato explícitos | P0 |
| RF-015 | Cada agente DEVE declarar saídas obrigatórias como caminhos de artefato explícitos | P0 |
| RF-016 | Cada agente DEVE encerrar com o contrato de saída: `Conclusão recomendada`, `Decisões abertas`, `Decisões aprovadas consideradas`, `Próximo agente recomendado`, `Próximo artefato esperado` | P0 |
| RF-017 | Agentes de análise (Fases 1–6) NÃO DEVEM ter permissão de escrita fora de `docs/**` e `specifications/**` | P0 |
| RF-018 | Agentes DEVEM operar com o princípio "decidir antes de perguntar": conclusão recomendada + no máximo 3 opções objetivas | P0 |
| RF-019 | Um agente NÃO DEVE gerar mais de 5 decisões pendentes por execução | P0 |
| RF-020 | Agentes NÃO DEVEM reabrir decisão aprovada sem declarar a evidência material nova | P0 |
| RF-021 | O agente de arquitetura DEVE comparar no mínimo 3 opções de arquitetura/stack com critérios explícitos | P0 |
| RF-022 | O agente de arquitetura NÃO DEVE recomendar microservices como padrão; se recomendar, DEVE justificar por que monólito modular é insuficiente | P0 |

### 7.3 Épico E3 — Comandos (entrypoints)

| ID | Requisito | Prioridade |
|----|-----------|------------|
| RF-023 | O plugin DEVE fornecer um comando por transição de fase (9) mais os transversais (`review-pr`, `status`, `init`) | P0 |
| RF-024 | Cada comando DEVE declarar `description`, `argument-hint` e `allowed-tools` no frontmatter | P0 |
| RF-025 | Cada comando DEVE informar, ao final, o checkpoint humano obrigatório antes da fase seguinte | P0 |
| RF-026 | O comando `/arch-modernizer:status` DEVE reportar fase atual, artefatos presentes, artefatos faltantes, decisões `PENDENTE` e próximo passo recomendado | P0 |
| RF-027 | Comandos DEVEM aceitar argumento opcional de escopo (módulo ou fatia) quando aplicável | P1 |
| RF-028 | O comando `/arch-modernizer:audit` DEVE emitir relatório de rastreabilidade `spec → ADR → código → teste` com lacunas identificadas | P1 |

### 7.4 Épico E4 — Skills (camada de conhecimento)

| ID | Requisito | Prioridade |
|----|-----------|------------|
| RF-029 | O plugin DEVE fornecer as 8 skills da tabela em `CLAUDE.md §5.3` | P0 |
| RF-030 | Cada `SKILL.md` DEVE ter frontmatter com `name` e `description` que descreva as condições de ativação | P0 |
| RF-031 | Cada skill DEVE conter: método passo a passo, critérios de qualidade da saída, antipadrões e referência bibliográfica | P0 |
| RF-032 | Skills NÃO DEVEM criar artefatos por conta própria — apenas instruem o agente que as invoca | P0 |
| RF-033 | Uma skill NÃO DEVE exceder 500 linhas; conteúdo extenso vai para arquivos de referência carregados sob demanda | P1 |
| RF-034 | A skill `legacy-forensics` DEVE cobrir identificação de seams, characterization tests e análise de hotspot por histórico Git | P0 |
| RF-035 | A skill `architecture-evaluation` DEVE exigir matriz de trade-off com critérios ponderados e registro explícito de trade-offs negativos da opção recomendada | P0 |
| RF-036 | A skill `test-oracle` DEVE cobrir golden master, diff testing legado × novo e classificação de diferenças em intencionais/regressões | P0 |
| RF-037 | A skill `cutover-and-rollout` DEVE exigir plano de rollback com objetivo de execução em menos de 30 minutos | P0 |

### 7.5 Épico E5 — Governança executável (hooks)

| ID | Requisito | Prioridade |
|----|-----------|------------|
| RF-038 | Um hook `SessionStart` DEVE injetar no contexto: fase atual, pendências e próximo passo | P0 |
| RF-039 | Um hook `UserPromptSubmit` DEVE injetar os IDs de decisão com `Status: PENDENTE` | P0 |
| RF-040 | Um hook `PreToolUse` em `Write`/`Edit` DEVE **negar** escrita de código-fonte quando não existir spec alvo e ADR governantes | P0 |
| RF-041 | Um hook `PreToolUse` DEVE **negar** operações de fase 4+ quando houver cartão de workshop com `Obrigatória: SIM` e `Status: PENDENTE` | P0 |
| RF-042 | Toda negação DEVE informar: o que bloqueou, o ID pendente, o arquivo a editar e a ação humana necessária | P0 |
| RF-043 | Um hook `PostToolUse` DEVE validar o formato de specs escritas em `specifications/**` contra o template correspondente | P1 |
| RF-044 | Um hook `SubagentStop` DEVE verificar a presença do contrato de saída (RF-016) e sinalizar ausência | P1 |
| RF-045 | Gates DEVEM ser desabilitáveis individualmente por configuração explícita e auditável em `settings.json` | P1 |
| RF-046 | Scripts de hook DEVEM resolver caminhos via `${CLAUDE_PLUGIN_ROOT}` e nunca assumir o diretório de trabalho | P0 |
| RF-047 | Um script de hook DEVE encerrar em menos de 2 segundos; ao exceder, DEVE liberar a operação e registrar aviso (fail-open com log) | P0 |
| RF-048 | Nenhum hook DEVE realizar chamada de rede | P0 |

### 7.6 Épico E6 — Artefatos e templates

| ID | Requisito | Prioridade |
|----|-----------|------------|
| RF-049 | O plugin DEVE fornecer templates de: current-behavior spec, target-product spec, target-architecture spec, module contract, ADR, decision card e workshop question | P0 |
| RF-050 | Cartões de decisão DEVEM seguir formato individual (não tabela) com campos em branco para preenchimento humano | P0 |
| RF-051 | Cartões de workshop DEVEM ser escritos em linguagem de negócio, sem nomes de variável, tabela, função ou campo técnico | P0 |
| RF-052 | Todo artefato gerado DEVE carregar `Status` (`Draft`, `Needs Review`, `Approved`, `Superseded`) | P0 |
| RF-053 | Toda ambiguidade DEVE ser marcada com `Assunção:`, `Lacuna:` ou `Decisão pendente:` | P0 |
| RF-054 | Todo ADR DEVE conter contexto, decisão, alternativas consideradas, consequências e critérios de reabertura | P0 |
| RF-055 | Comportamento observado no legado DEVE ser classificado como: desejado, bug preservado por compatibilidade, dívida a remover, ou ambiguidade a validar | P0 |

### 7.7 Épico E7 — Rastreabilidade e auditoria

| ID | Requisito | Prioridade |
|----|-----------|------------|
| RF-056 | Toda implementação de fatia DEVE citar spec governante, ADR governante, testes que provam o comportamento e decisões aprovadas que restringem o escopo | P0 |
| RF-057 | O revisor de PR DEVE recusar PR sem as quatro citações de RF-056 | P0 |
| RF-058 | O framework DEVE manter índice navegável de decisões (`DEC-*`) e de perguntas (`WRK-*`) no topo dos respectivos arquivos | P0 |
| RF-059 | O relatório de auditoria DEVE identificar specs sem teste, testes sem spec e código sem ADR governante | P1 |
| RF-060 | Diferenças de comportamento entre legado e sistema novo DEVEM ser registradas e classificadas como intencionais ou regressões | P0 |

---

## 8. Requisitos não funcionais

### 8.1 Confiabilidade e segurança

| ID | Requisito | Critério de verificação |
|----|-----------|-------------------------|
| RNF-001 | Nenhum componente do framework realiza chamada de rede não declarada | Auditoria de scripts; ausência de cliente HTTP |
| RNF-002 | O framework nunca envia código do sistema legado a serviço externo além do provedor de modelo já em uso pelo usuário | Revisão de código dos scripts |
| RNF-003 | Agentes de análise operam sem permissão de escrita em código-fonte | Declaração de `tools` + gate `spec-required` |
| RNF-004 | Falha de script de hook não pode travar a sessão do usuário | Fail-open com log (RF-047) |
| RNF-005 | Nenhum artefato do framework contém credencial, token ou hostname interno | Secret scanning em CI |

### 8.2 Desempenho e custo de contexto

| ID | Requisito | Alvo |
|----|-----------|------|
| RNF-006 | Overhead de contexto do plugin em sessão ociosa | ≤ 5.000 tokens |
| RNF-007 | Latência adicional por gate de hook | ≤ 2s (p95) |
| RNF-008 | Redução de tokens de instrução vs. kit Copilot atual | ≥ 40% |
| RNF-009 | Tempo de `/arch-modernizer:init` em repositório limpo | ≤ 30s |

### 8.3 Usabilidade

| ID | Requisito |
|----|-----------|
| RNF-010 | Toda mensagem de bloqueio informa causa, ID, arquivo e ação humana necessária — nunca apenas "bloqueado" |
| RNF-011 | Um usuário sem conhecimento prévio do framework consegue executar a Fase 1 lendo apenas a saída de `/arch-modernizer:status` |
| RNF-012 | Perguntas dirigidas a não-técnicos são compreensíveis sem acesso ao código |
| RNF-013 | Toda saída de agente cabe em leitura de até 5 minutos; detalhamento vai para artefato |

### 8.4 Manutenibilidade e extensibilidade

| ID | Requisito |
|----|-----------|
| RNF-014 | Adicionar um agente não exige alterar agentes existentes |
| RNF-015 | Adicionar uma skill não exige alterar agentes existentes |
| RNF-016 | Fonte canônica única; distribuições derivadas são geradas por build (RF-009) |
| RNF-017 | Validação estrutural de manifestos e frontmatter executável localmente e em CI |
| RNF-018 | O projeto segue Git Flow e Conventional Commits |
| RNF-019 | Commits e PRs não contêm trailers de co-autoria nem referência a ferramenta ou modelo de IA |

### 8.5 Portabilidade

| ID | Requisito |
|----|-----------|
| RNF-020 | O framework não assume linguagem, framework ou stack do sistema legado |
| RNF-021 | Scripts de hook rodam em Linux, macOS e Windows (WSL) sem dependência nativa |
| RNF-022 | Nenhuma dependência de runtime além de Node.js LTS |

### 8.6 Documentação e licenciamento

| ID | Requisito |
|----|-----------|
| RNF-023 | Todo componente possui documentação de propósito, entradas e saídas |
| RNF-024 | O `CHANGELOG.md` registra mudanças que quebram compatibilidade de artefato |
| RNF-025 | Licença MIT mantida; atribuição à metodologia SpecOps preservada |

---

## 9. Fundamentos bibliográficos

O método não é invenção do framework — é a codificação de literatura consolidada em
componentes executáveis. Rastreabilidade entre conceito e implementação:

| Fonte | Conceito aplicado | Onde vive no framework |
|-------|-------------------|------------------------|
| Feathers — *Working Effectively with Legacy Code* | Seams, characterization tests, código legado = código sem teste | `legacy-forensics`, `test-oracle`, Fase 1 e 8 |
| Fowler — *Strangler Fig Application* / *Branch by Abstraction* | Substituição incremental com coexistência | `slicing-and-strangler`, Fases 6 e 9 |
| Evans — *Domain-Driven Design* | Linguagem ubíqua, bounded contexts | `domain-modeling`, Fases 2 e 4 |
| Vernon — *Implementing DDD* | Fronteiras de módulo e agregados | `domain-modeling`, Fase 4 |
| Newman — *Monolith to Microservices* | Decomposição orientada a valor, não a moda | `slicing-and-strangler`, RF-022 |
| Richards & Ford — *Software Architecture: The Hard Parts* | Análise de trade-off explícita | `architecture-evaluation`, RF-021 |
| Ford, Parsons & Kua — *Building Evolutionary Architectures* | Fitness functions, arquitetura verificável | `architecture-evaluation`, gates de L2 |
| Nygard — *Documenting Architecture Decisions* | ADR com contexto, consequência e reabertura | Template de ADR, RF-054 |
| Nygard — *Release It!* | Padrões de estabilidade, cutover, rollback | `cutover-and-rollout`, Fase 9 |
| Humble & Farley — *Continuous Delivery* | Deployment pipeline, reversibilidade | `cutover-and-rollout`, RF-037 |
| Adzic — *Specification by Example* | Spec executável e verificável | `spec-authoring`, `test-oracle` |
| Wiegers & Beatty — *Software Requirements* | Ambiguidade explícita, critérios de aceite | `spec-authoring`, RF-053 |
| Tornhill — *Your Code as a Crime Scene* | Hotspot por histórico de mudança | `legacy-forensics`, RF-034 |
| Kim, Humble, Debois & Willis — *DevOps Handbook* | Fluxo, feedback e aprendizado contínuo | Estrutura de fases e checkpoints |
| **SpecOps** (metodologia base) | Modernização orientada por especificação | Arquitetura completa do pipeline |

---

## 10. Requisitos por caso de uso — critérios de aceite

Amostra dos fluxos críticos. Formato Given/When/Then.

### UC-01 · Instalar o framework

```gherkin
Dado um repositório de projeto sem o framework instalado
Quando o usuário executa /plugin install arch-modernizer@ai-arch-modernization-kit
Então os 11 agentes ficam disponíveis para delegação
E os 12 comandos ficam disponíveis como /arch-modernizer:<nome>
E os gates de governança ficam ativos
E nenhum arquivo do repositório-alvo é modificado antes de /arch-modernizer:init
```

### UC-09 · Implementar fatia com governança ativa

```gherkin
Dado um decision register com o cartão DEC-007 em Status PENDENTE
Quando um agente tenta escrever um arquivo em src/
Então a operação de escrita é negada
E a mensagem informa: DEC-007, o arquivo docs/decisions/decision-register.md,
    e que o revisor precisa preencher a decisão
E nenhum arquivo de código é criado ou alterado
```

```gherkin
Dado que todas as decisões estão APROVADAS
E que não existe spec em specifications/target-product/ para o módulo "faturamento"
Quando um agente tenta implementar a fatia de faturamento
Então a operação de escrita é negada
E a mensagem indica a spec faltante e o agente responsável por produzi-la
```

### UC-06 · Decidir arquitetura

```gherkin
Dado que existe pergunta de workshop com Obrigatória SIM e Status PENDENTE
Quando o usuário executa /arch-modernizer:decide-architecture
Então a execução é bloqueada
E os WRK-IDs bloqueantes são listados
```

```gherkin
Dado que todas as perguntas obrigatórias estão RESPONDIDAS
Quando o usuário executa /arch-modernizer:decide-architecture
Então ao menos 3 opções de arquitetura são comparadas com critérios explícitos
E os trade-offs negativos da opção recomendada são registrados
E ADR-0001 e ADR-0002 são criados com Status Needs Review
```

### UC-14 · Atualizar o framework

```gherkin
Dado um projeto na Fase 5 com artefatos em docs/ e specifications/
Quando o usuário atualiza o plugin para uma versão nova
Então os componentes do framework são substituídos
E nenhum arquivo em docs/ ou specifications/ é alterado ou removido
E o CHANGELOG indica mudanças que exigem ação do usuário
```

---

## 11. Roadmap

| Marco | Escopo | Critério de saída |
|-------|--------|-------------------|
| **M0 — Fundação** | Estrutura do plugin, manifestos, marketplace, CI de validação | `/plugin install` funciona a partir de marketplace local |
| **M1 — Orquestração** | 11 agentes + 12 comandos migrados para componentes nativos | Pipeline completo executável ponta a ponta |
| **M2 — Conhecimento** | 8 skills extraídas dos prompts atuais | RNF-008 (≥ 40% de redução de contexto) verificado |
| **M3 — Governança** | Hooks e scripts de gate; `/status` e `/audit` | UC-09 e UC-06 passam nos critérios de aceite |
| **M4 — Distribuição** | Marketplace público, versionamento, `CHANGELOG`, docs de instalação | Instalação por terceiro sem suporte humano |
| **M5 — Paridade Copilot** | Build gerando `package/` a partir da fonte canônica | Verificação de divergência em CI (RF-010) |

**Sequenciamento é obrigatório.** M3 depende de M1 (não há o que travar sem pipeline);
M5 depende de M2 (a fonte canônica precisa estar estável antes de gerar derivadas).

---

## 12. Riscos

| ID | Risco | Prob. | Impacto | Mitigação |
|----|-------|-------|---------|-----------|
| R1 | Gates percebidos como fricção e desligados em massa | Alta | Alto | Mensagem de bloqueio sempre acionável; desligamento explícito e auditável (RF-045) |
| R2 | Agentes produzem volume de artefato que ninguém revisa | Alta | Alto | Limite de 5 decisões por execução; saídas de leitura ≤ 5 min (RNF-013) |
| R3 | Especificação do formato de plugin do Claude Code evolui | Média | Médio | Validador de manifesto em CI; `CHANGELOG` de compatibilidade |
| R4 | Workshop de domínio não acontece e o pipeline trava | Média | Alto | Recomendação padrão por cartão quando não houver resposta |
| R5 | Divergência entre distribuição Claude Code e Copilot | Média | Médio | Fonte canônica única + verificação de divergência em CI (RF-010) |
| R6 | Falso senso de segurança: gate passa, mas a spec é rasa | Média | Alto | `spec-lint` (RF-043) + revisão humana obrigatória em checkpoint |
| R7 | Custo de contexto cresce com o número de skills | Baixa | Médio | Progressive disclosure; teto de 500 linhas por skill (RF-033) |

---

## 13. Dependências

| Dependência | Tipo | Observação |
|-------------|------|------------|
| Claude Code com suporte a plugins | Externa, bloqueante | Superfície primária |
| Node.js LTS | Externa | Único runtime dos scripts de hook |
| Git | Externa | Estado do pipeline e análise de hotspot |
| Metodologia SpecOps | Conceitual | Atribuição obrigatória (RNF-025) |
| GitHub Copilot / VS Code | Externa, não bloqueante | Superfície derivada (M5) |

---

## 14. Questões em aberto

| ID | Questão | Impacto se não resolvida | Recomendação padrão |
|----|---------|--------------------------|---------------------|
| Q1 | Gates devem vir ligados ou desligados por padrão? | Adoção vs. eficácia | **Ligados.** Governança contornável não é governança |
| Q2 | Quem valida a suficiência do workshop de domínio? | Pipeline avança com spec rasa | Papel explícito de aprovador no `decision-register` |
| Q3 | O framework deve suportar múltiplos sistemas legados no mesmo repositório? | Escopo de M1 | Não em v1; um repositório = uma iniciativa |
| Q4 | Publicar como marketplace independente ou usar um agregador? | Descoberta | Marketplace próprio no repositório em v1 |
| Q5 | Migração dos projetos que já usam o kit Copilot | Base instalada existente | Guia de migração em M5 |

---

## 15. Glossário

| Termo | Definição |
|-------|-----------|
| **ADR** | Architecture Decision Record — registro imutável de decisão arquitetural com contexto, alternativas e consequências |
| **Cartão de decisão** | Unidade `DEC-XXX` com opções, recomendação do agente e campos em branco para decisão humana |
| **Characterization test** | Teste que documenta o comportamento atual do legado, sem julgar se está correto |
| **Cutover** | Transição operacional do legado para o sistema novo |
| **Fatia vertical** | Recorte funcional end-to-end (UI → dados) entregável de forma independente |
| **Gate** | Verificação determinística que nega uma operação quando pré-condições não são atendidas |
| **Golden master** | Registro de saídas conhecidas do legado usado como oráculo de comparação |
| **Progressive disclosure** | Carregar conhecimento sob demanda, mantendo baixo o custo de contexto |
| **SEAM** | Ponto do sistema onde comportamento pode ser alterado sem editar o local de origem |
| **Spec governante** | Especificação que rege um comportamento implementado; citada obrigatoriamente pelo código |
| **Strangler Fig** | Padrão de substituição incremental do legado com convivência dos dois sistemas |
| **Workshop de domínio** | Sessão humana obrigatória entre Fases 3 e 4 para validar regras com especialistas |
