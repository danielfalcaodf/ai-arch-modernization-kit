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

1. Faça um fork deste repositório.
2. Crie uma branch para sua feature ou correção:
   ```bash
   git checkout -b minha-melhoria
   ```
3. Faça as alterações necessárias.
4. Faça commit das mudanças com uma mensagem descritiva:
   ```bash
   git commit -m 'Melhoria: descrição breve do que foi alterado'
   ```
5. Envie para o fork:
   ```bash
   git push origin minha-melhoria
   ```
6. Abra um Pull Request descrevendo:
   - O que foi alterado.
   - Por que a alteração é necessária.
   - Quais arquivos foram afetados.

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
