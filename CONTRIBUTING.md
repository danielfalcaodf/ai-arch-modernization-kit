# Contribuindo para o AI-Powered Legacy Architecture Modernization Kit

Obrigado pelo interesse em contribuir! Este kit é open source e contribuições são bem-vindas.

---

## Como contribuir

### Reportar problemas

- Abra uma [issue](../../issues/new) descrevendo o problema encontrado.
- Inclua contexto: qual agente, qual fase, qual artefato.
- Se possível, descreva o comportamento esperado vs. o observado.

### Sugerir melhorias

- Abra uma issue com o prefixo `[Melhoria]` no título.
- Descreva o que poderia ser melhorado e por quê.
- Se possível, inclua uma proposta concreta.

### Enviar Pull Request

Este repositório segue **Git Flow**:

```
main        ← somente releases com tag (v1.2.0)
develop     ← integração contínua das features
feature/*   ← nova capacidade      → develop
release/*   ← estabilização        → main + develop
hotfix/*    ← correção urgente     → main + develop
```

1. Faça um fork deste repositório.
2. Crie a branch a partir de `develop`, com prefixo Git Flow:
   ```bash
   git checkout develop
   git checkout -b feature/nome-da-melhoria
   ```
3. Faça as alterações necessárias.
4. Faça commit seguindo **Conventional Commits**:
   ```bash
   git commit -m 'feat(agents): adiciona verificação de contrato de saída'
   ```
   Prefixos aceitos: `feat:`, `fix:`, `docs:`, `refactor:`, `chore:`, `test:`.
5. Envie para o fork:
   ```bash
   git push -u origin feature/nome-da-melhoria
   ```
6. Abra um Pull Request **para `develop`** descrevendo:
   - O que foi alterado.
   - Por que a alteração é necessária.
   - Como validar.
   - Link para o PRD ou ADR governante.

**Regras de commit obrigatórias:**

- Nunca commite direto em `main` ou `develop`.
- Commits **não podem conter** trailers de co-autoria (`Co-Authored-By:`, `Claude-Session:`)
  nem referência a modelo, sessão ou ferramenta de IA. A autoria é da pessoa responsável.

---

## Diretrizes

### Escopo de contribuições

Contribuições podem incluir:

- **Agentes** — melhorias nos prompts, verificação de pré-requisitos, saídas.
- **Templates** — novos templates ou ajustes nos existentes.
- **Documentação** — correções, clarificações, traduções.
- **Workflows** — melhorias nas automações GitHub Actions.
- **Prompts** — novos prompt files ou ajustes nos existentes.

### Convenções

- Mantenha a linguagem dos docs em **português brasileiro**, exceto nomes técnicos em inglês.
- O README principal usa **inglês** no título e **português** no conteúdo.
- Nomes de arquivos de agentes seguem o padrão: `NN-nome-do-agente.agent.md`.
- Nomes de prompts seguem o padrão: `nome-do-prompt.prompt.md`.
- Templates usam o sufixo `.template.md`.

### O que evitar

- Não inclua código específico de um projeto real.
- Não inclua credenciais, tokens ou dados sensíveis.
- Não altere a estrutura de fases sem discussão prévia em issue.

---

## Código de conduta

Seja respeitoso e construtivo. Este é um projeto colaborativo.
