# Limitações conhecidas e cuidados operacionais

Este documento descreve as limitações técnicas do kit e os cuidados necessários para uso responsável.

---

## 1. Encadeamento entre agentes funciona por artefatos, não por handoff

O GitHub Copilot em GitHub.com ignora o campo `handoffs` em custom agents. Todo encadeamento deste kit é feito por artefatos versionados no repositório. Cada agente lê os artefatos da fase anterior e escreve os da fase atual.

**Consequência:** se um agente anterior não produziu um artefato esperado, o agente seguinte vai bloquear. Isso é comportamento esperado, não erro.

**Cuidado:** não interrompa um agente no meio de uma execução. Se a execução for interrompida antes de todos os artefatos serem gerados, execute o agente novamente e verifique quais artefatos foram produzidos antes de avançar.

---

## 2. Prompt files têm suporte limitado no GitHub.com

Os prompt files em `.github/prompts/` funcionam melhor em VS Code, Visual Studio e JetBrains. No GitHub.com, use os agentes diretamente em `.github/agents/` ou copie o conteúdo do prompt manualmente para o chat.

**Cuidado:** não tente usar prompt files no GitHub.com e esperar o mesmo comportamento do VS Code. Use os agentes diretamente.

---

## 3. A qualidade dos artefatos de entrada determina a qualidade dos artefatos de saída

Nenhum agente produz boas specs a partir de código não documentado, sistema sem cobertura de testes e sem especialistas de domínio disponíveis. O agente faz o melhor que pode com o contexto disponível, mas:

- specs geradas sem contexto de domínio terão lacunas;
- ADRs gerados sem input de stakeholders serão genéricos;
- planos gerados sem risco real mapeado serão otimistas.

**Cuidado:** invista tempo nos insumos antes de invocar os agentes. O workshop de domínio não é etapa opcional para sistemas com regras de negócio complexas.

---

## 4. Rewrite total continua sendo uma iniciativa de alto risco

Este kit reduz o risco por meio de especificação, rastreabilidade e planejamento incremental. Ele não elimina o risco.

Projetos de rewrite com baixo risco tendem a ter:
- domínio bem documentado antes de começar;
- especialistas de domínio disponíveis ao longo do projeto;
- tolerância para coexistência de sistemas legado e novo;
- equipe com experiência em rewrite;
- capacidade de execução de testes de regressão.

Se qualquer um desses fatores estiver ausente, o risco sobe.

---

## 5. O kit não substitui governança humana

Os agentes organizam o trabalho, propõem decisões e estruturam a rastreabilidade. Eles não substituem:

- validação de regras de negócio com especialistas de domínio;
- revisão de segurança e conformidade;
- análise de risco operacional e financeiro;
- governança de dados e conformidade regulatória;
- aprovação formal de arquitetura por responsáveis técnicos.

Toda decisão registrada no decision-register exige aprovação humana explícita antes que o agente da fase seguinte possa iniciar.

---

## 6. Extração de regras não garante comportamento completo

O agente `business-rule-extractor` analisa código, documentação e contexto fornecido. Ele não executa o sistema legado nem tem acesso a dados de produção. Regras implícitas no comportamento em tempo de execução (ex.: efeitos colaterais de race conditions, dependência de estado de banco, comportamentos de cache) podem não ser detectadas.

**Cuidado:** o workshop de domínio é o mecanismo para preencher essas lacunas. Perguntas marcadas como `Obrigatória = SIM` no arquivo de perguntas geralmente originam de ambiguidades desse tipo.

---

## 7. ADRs precisam ser revisados por humanos, não apenas gerados

O agente `architecture-decision-advisor` produz ADRs baseados nas evidências disponíveis. Um ADR gerado automaticamente:

- pode subestimar restrições de time e capacidade;
- pode não considerar dependências contratuais com fornecedores;
- pode recomendar tecnologias sem experiência no time;
- pode não capturar preferências implícitas de stakeholders.

**Cuidado:** ADRs devem ser revisados e aprovados por arquitetos e liderança técnica antes de serem referenciados como verdade pela fase seguinte.

---

## 8. Não use agentes de implementação sem spec aprovada

Os agentes `backend-rewriter`, `frontend-rewriter` e `pr-quality-reviewer` requerem spec alvo aprovada. Chamar esses agentes sem spec resulta em:

- código sem rastreabilidade;
- inconsistências entre módulos;
- decisões de arquitetura tomadas ad hoc pelo agente sem registro.

**Cuidado:** a mensagem de bloqueio `⛔ EXECUÇÃO BLOQUEADA` existe exatamente para evitar esse cenário. Não ignore o bloqueio contornando o agente.

