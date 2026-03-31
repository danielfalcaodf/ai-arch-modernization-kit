# Referências e fundamentos do kit

Este documento registra as referências metodológicas e técnicas que fundamentam as decisões de design do kit.

---

## Ecossistema SpecOps considerado

> **Citação:** Este kit é baseado na metodologia **SpecOps: Specification-Driven Legacy System Modernization**.
> Repositório: [https://github.com/spec-ops-method/spec-ops](https://github.com/spec-ops-method/spec-ops) | Site oficial: [https://spec-ops.ai/](https://spec-ops.ai/)

Os seguintes repositórios e materiais do ecossistema SpecOps foram analisados como base:

- [`spec-ops-method/spec-ops`](https://github.com/spec-ops-method/spec-ops) — metodologia principal
- `spec-ops-method/spec-ops-agents-file` — padrões de comportamento para agentes
- `spec-ops-method/spec-ops-action` — automação via GitHub Actions
- `spec-ops-method/spec-ops-demo` — demonstração prática da metodologia
- `spec-ops-method/hercules` — discovery de sistemas legados complexos
- `spec-ops-method/modernize-your-legacy-code-with-github-copilot` — guia de modernização
- `spec-ops.ai` e `spec-ops.ai/llms.txt` — documentação pública do ecossistema
- `github/spec-kit` — kit oficial de especificações
- Artigo GitHub Blog sobre modernização com Copilot
- GitHub Docs: custom agents, custom instructions, prompt files, code review

---

## Princípios adotados do SpecOps principal

- A especificação é o artefato principal do processo; código é consequência.
- Conhecimento do domínio deve ser preservado antes de qualquer tradução de código.
- Especialistas de domínio verificam e aprovam as specs antes da implementação.
- A metodologia suporta integração com padrões como Strangler Fig para rewrite incremental.

---

## Princípios adotados do `spec-ops-agents-file`

- Agentes leem specs antes de agir; comportamento não especificado vira proposta de atualização de spec.
- Mudanças de spec são rastreáveis e revisáveis por humanos.
- Agentes não improvisam comportamento quando há ambiguidade — registram a dúvida.

---

## Contribuições do `spec-ops-action`

- Mudanças em specs podem gerar issues automaticamente para revisão.
- Fluxos spec-first são automatizáveis via GitHub Actions.
- O pipeline de aprovação de spec pode ser parte do CI/CD do repositório.

---

## Contribuições do `hercules`

- Discovery de legado pode exigir emulação ou ambiente específico para sistemas muito antigos ou host-dependent.
- A separação entre discovery, spec, implementação moderna e validação é uma prática comprovada para sistemas de alto risco.

---

## Contribuições de `modernize-your-legacy-code` e artigos GitHub

- `@workspace`, `#file` e slash commands melhoram a qualidade da análise de código pelo Copilot.
- Gerar plano de testes antes de reimplementar reduz risco de divergência de comportamento.
- A conversão deve ser iterativa, com contexto claro e rastreabilidade entre versões.

---

## Dados técnicos do ecossistema GitHub Copilot

- Custom agents usam arquivos `.agent.md` com YAML frontmatter em `.github/agents/`.
- Instruções de repositório ficam em `.github/copilot-instructions.md` e `.github/instructions/*.instructions.md`.
- Prompt files ficam em `.github/prompts/*.prompt.md` e funcionam melhor em VS Code, Visual Studio e JetBrains.
- O campo `handoffs` em custom agents não é suportado no GitHub.com — encadeamento deve ser feito por artefatos.
- Code review automático e customização por instruções estão disponíveis como parte do pipeline do Copilot.

