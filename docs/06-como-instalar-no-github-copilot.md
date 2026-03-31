# Instalação e uso no GitHub Copilot e no VS Code

Este documento explica como instalar o kit no seu repositório e como operar os agentes no GitHub Copilot (GitHub.com) e no VS Code.

---

## Instalação no repositório

### Estrutura de arquivos a copiar

Clone este repositório bootstrap e copie o conteúdo de `package/` para o repositório do projeto de modernização:

```bash
# Clone o bootstrap
git clone https://github.com/danielfalcaodf/ai-arch-modernization-kit.git

# Copie package/ para o repositório-alvo
cp -r ai-arch-modernization-kit/package/. /caminho/para/seu-projeto-legado/
```

A pasta `package/` contém exatamente a estrutura que deve ser instalada no projeto:

```
package/
  .github/
    copilot-instructions.md
    CODEOWNERS
    instructions/
    agents/
    prompts/
    workflows/
  AGENTS.md
  docs/
    templates/
  specifications/
    templates/
```

### Configuração inicial

1. **CODEOWNERS**: edite `.github/CODEOWNERS` com os nomes reais dos revisores (`@usuario` ou `@org/time`) responsáveis por aprovar mudanças em specs, ADRs e planos.
2. **Labels e templates de PR**: ajuste os templates em `.github/PULL_REQUEST_TEMPLATE.md` para exigir referência à spec e ao ADR na PR.
3. **Branch protection**: configure proteção de branch para exigir aprovação de CODEOWNERS antes de merge em `main`.
4. **Workflows**: ative os workflows em `.github/workflows/` conforme disponibilidade do plano GitHub Actions.

### Criar pastas de trabalho obrigatórias

Crie as pastas abaixo no repositório (podem estar vazias inicialmente):

```
docs/analysis/
docs/decisions/
docs/plans/
docs/review/
docs/testing/
docs/release/
specifications/current-behavior/
specifications/target-product/
specifications/target-architecture/
docs/adr/
```

### Copiar templates de decisão

Copie os templates para os caminhos de trabalho:

```
package/docs/templates/decision-register.md → docs/decisions/decision-register.md
package/docs/templates/questions-for-domain-workshop.md → docs/review/questions-for-domain-workshop.md
```

Preencha `docs/decisions/stakeholder-architecture-input.md` se houver dores e restrições já conhecidas (opcional, mas recomendado antes da Fase 4).

---

## Usar agentes no GitHub Copilot (GitHub.com)

Os agentes estão em `.github/agents/` e são chamados pelo nome no campo de agente do GitHub Copilot Chat.

### Como chamar um agente

1. Abrir GitHub Copilot Chat no repositório.
2. Selecionar o modo de agente (ícone de agente no campo de chat).
3. Digitar o nome do agente (ex.: `legacy-discovery-assessor`).
4. Escrever a instrução em linguagem natural. Por exemplo:
   - "Realize o inventário técnico completo do sistema legado e produza todos os artefatos esperados."
   - "Extraia as regras de negócio do módulo de pedidos e produza a spec em specifications/current-behavior/."

### Como fornecer contexto ao agente

O agente acessa automaticamente os arquivos do repositório. Para fornecer contexto adicional:

- Anexe documentos de domínio, diagramas ou contratos de API ao chat antes de invocar o agente.
- Inclua links explícitos para arquivos do repositório na instrução ("leia docs/analysis/legacy-inventory.md antes de começar").
- Se estiver usando GitHub Copilot Spaces, concentre no espaco os seguintes insumos:
  - README do sistema legado
  - Documentação de domínio
  - Exemplos de payloads e respostas de API
  - Diagramas de arquitetura existentes
  - Dumps de contratos ou schemas
  - Issues e PRs relevantes com contexto de negócio

### Como verificar se o agente foi bloqueado

Se o agente exibir a mensagem `⛔ EXECUÇÃO BLOQUEADA`, o motivo estará identificado logo abaixo. As causas mais comuns são:

- `docs/decisions/decision-register.md` tem itens com status `PENDENTE`
- Artefato de fase anterior está faltando
- Perguntas obrigatórias do workshop de domínio estão sem resposta

Para retomar: resolva o bloqueio, commite os artefatos atualizados e chame o agente novamente.

### Como retomar após bloqueio sem perder progresso

Os agentes leem o estado atual dos artefatos a cada execução. Não é necessário recomeçar do zero. Basta:

1. Resolver o item bloqueante (preencher decision-register, produzir artefato ausente, responder perguntas do workshop).
2. Commitar as alterações.
3. Chamar o agente novamente com a mesma instrução.

---

## Usar prompts no VS Code

Os prompt files em `.github/prompts/` podem ser invocados diretamente no VS Code com o GitHub Copilot ativo.

### Como invocar um prompt

1. Abrir GitHub Copilot Chat no VS Code.
2. Digitar `/` seguido do nome do prompt. Por exemplo: `/rewrite-kickoff`.
3. O prompt carrega automaticamente as instruções e solicita o contexto necessário.

### Mapeamento prompt → agente

| Prompt | Agente correspondente | Fase |
|--------|----------------------|------|
| `/rewrite-kickoff` | `legacy-discovery-assessor` | 1 |
| `/extract-current-behavior` | `business-rule-extractor` | 2 |
| `/challenge-spec` | `specification-verifier` | 3 |
| `/decide-architecture` | `architecture-decision-advisor` | 4 |
| `/build-target-product-spec` | `target-product-spec-author` | 5 |
| `/plan-rewrite-slices` | `rewrite-planner` | 6 |
| `/bootstrap-backend-slice` | `backend-rewriter` | 7 |
| `/bootstrap-frontend-slice` | `frontend-rewriter` | 7 |
| `/generate-tests-from-spec` | `test-oracle-engineer` | 8 |
| `/prepare-cutover` | `rollout-governor` | 9 |
| `/review-pr-against-spec` | `pr-quality-reviewer` | transversal |

### Como usar o prompt com contexto específico

Ao chamar um prompt no VS Code, você pode passar contexto explícito:

- Abra o arquivo relevante antes de chamar o prompt (o Copilot inclui o arquivo ativo no contexto).
- Use `#arquivo` para referenciar arquivos específicos na instrução.
- Para módulos específicos: "use `/extract-current-behavior` para o módulo de faturamento. O código está em `src/billing/`."

---

## Preenchendo o decision-register

O decision-register em `docs/decisions/decision-register.md` é o ponto central de controle do kit.

### Quando um agente gera um item no decision-register

1. Abra `docs/decisions/decision-register.md`.
2. Localize o item com `Status = PENDENTE`.
3. Leia: Tema, Contexto, Opções consideradas, Recomendação do agente e Impactos.
4. Discuta internamente e tome a decisão.
5. Preencha as colunas obrigatórias:
   - **Decisão do revisor**: descreva a decisão tomada (não apenas "aprovado" — registre o *o quê* foi decidido).
   - **Status**: mude para `APROVADO`, `RECUSADO` ou `ADIADO`.
   - **Responsável**: nome da pessoa que decidiu.
   - **Data**: data da decisão.
6. Se necessário, adicione contexto em **Observações**.
7. Commite o arquivo com mensagem clara: `docs: decisão DEC-XXX registrada — [tema]`.

---

## Preenchendo as perguntas do workshop de domínio

O arquivo `docs/review/questions-for-domain-workshop.md` concentra todas as perguntas que precisam de resposta de especialistas de domínio, organizadas em **cartões individuais por pergunta**.

### Antes do workshop

1. Exporte o arquivo para leitura humana (PDF ou markdown renderizado).
2. Priorize cartões marcados como `Obrigatória: SIM` — esses bloqueiam o pipeline.
3. Distribua por especialista de domínio conforme o campo **Módulo** de cada cartão.

### Durante o workshop

1. Para cada cartão prioritário: ler os campos **Pergunta**, **Por que precisamos dessa resposta** e **O que fica travado se não respondermos**.
2. Registrar a resposta no campo **✏️ Resposta do especialista / stakeholder** do cartão correspondente.
3. Preencher **Quem respondeu**, **Data** e atualizar o **Status** do cartão para `RESPONDIDA`.
4. Atualizar o **Índice de perguntas** no início do arquivo com o novo status.

### Após o workshop

1. Perguntas não respondidas mas dispensadas: alterar `Status: DISPENSADA` e registrar o motivo em Observações.
2. Commitar o arquivo atualizado.
3. Só então invocar o agente da fase seguinte.

---

## Boas práticas operacionais

- **Não pule fases.** Agentes de implementação bloqueiam se os artefatos das fases anteriores estiverem ausentes.
- **Nunca use agentes de implementação como substitutos do discovery.** O resultado será código sem rastreabilidade e specs inconsistentes.
- **Não improvise quando houver ambiguidade.** Registre a ambiguidade no decision-register ou nas perguntas do workshop e bloqueie o avanço até que seja resolvida.
- **Commit frequente.** Cada artefato produzido por um agente deve ser commitado antes de invocar o agente seguinte.
- **Um módulo por vez nos agentes de extração.** Para sistemas grandes, prefira extrair módulo por módulo para garantir cobertura total.
- **Inicie por um módulo piloto de média complexidade.** Nunca comece pelo módulo mais crítico do sistema nem pelo mais trivial.
