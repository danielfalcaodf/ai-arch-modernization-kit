# Estrutura de specifications

## current-behavior/
Descreve o comportamento observado no legado, módulo a módulo.  
**Gerado na Fase 2** pelo agente `02-business-rule-extractor`.  
Template: `templates/current-behavior-spec.template.md`

Arquivos esperados por módulo:
- `<modulo>-current-behavior.md`
- `<modulo>-interfaces-and-events.md`
- `<modulo>-known-ambiguities.md`

Arquivos consolidados:
- `_module-dependency-map.md`
- `_migration-risk-matrix.md`

## target-product/
Descreve o que o sistema novo deve fazer, módulo a módulo.  
**Gerado na Fase 5** pelo agente `05-target-product-spec-author`.  
Template: `templates/target-product-spec.template.md`

Arquivos esperados:
- `system-scope.md`
- `<modulo>-target-behavior.md`
- `intentional-changes.md`
- `compatibility-decisions.md`

## target-architecture/
Descreve arquitetura, módulos, contratos de integração e decisões estruturais.  
**Gerado na Fase 4** pelo agente `04-architecture-decision-advisor`.  
Template: `templates/target-architecture-spec.template.md`

Arquivos esperados:
- `system-architecture.md`
- `module-boundaries.md`
- `architecture-option-matrix.md`

## templates/
Templates base para criar novas specs e ADRs.  
Os agentes devem usar estes templates ao gerar artefatos.

| Template | Usado por |
|----------|----------|
| `current-behavior-spec.template.md` | Agent 02 |
| `target-product-spec.template.md` | Agent 05 |
| `target-architecture-spec.template.md` | Agent 04 |
| `module-contract.template.md` | Agents 04, 07a |
| `adr.template.md` | Agent 04 |
