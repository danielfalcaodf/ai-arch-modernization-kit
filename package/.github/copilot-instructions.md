# Instruções globais do repositório

Você está trabalhando em um repositório de **rewrite arquitetural guiado por especificação**.

## Regra de ouro
Antes de editar código, descubra qual artefato governa a mudança:

- `specifications/current-behavior/` para comportamento atual validado;
- `specifications/target-product/` para o que o novo sistema deve fazer;
- `specifications/target-architecture/` e `docs/adr/` para arquitetura e stack;
- `docs/plans/` para ordem e escopo de implementação.

Se o artefato não existir, não improvise o comportamento. Primeiro, proponha a criação ou atualização da especificação.

## Princípios do repositório
- comportamento e arquitetura são coisas diferentes;
- o legado é evidência, não verdade absoluta;
- bugs legados não devem ser perpetuados sem decisão explícita;
- cada mudança precisa ser testável;
- toda implementação precisa ser rastreável a spec e ADR.

## Quando estiver analisando o legado
Produza artefatos claros em `docs/analysis/` com:
- inventário técnico;
- dependências e integrações;
- regras de negócio observadas;
- riscos;
- ambiguidades;
- candidatos a bounded contexts ou módulos.

## Quando estiver propondo arquitetura
Não escolha stack por preferência. Faça matriz de decisão considerando:
- complexidade do domínio;
- perfil do time;
- escalabilidade real necessária;
- custo operacional;
- necessidade de modularidade;
- tipo de frontend;
- estratégia de testes e rollout.

## Quando estiver implementando
- siga vertical slice sempre que possível;
- prefira monólito modular antes de microservices, salvo justificativa clara;
- gere testes a partir da especificação;
- adicione comentários e documentação apenas quando melhorarem entendimento e manutenção;
- evite overengineering.

## Estrutura de escrita
Em documentos, use estas seções quando aplicável:
- Objetivo
- Contexto
- Entradas
- Saídas
- Decisões
- Riscos
- Critérios de aceite
- Próximo agente / próximo passo

## Saídas mínimas esperadas
Toda saída relevante deve informar:
- o que foi analisado;
- o que está confirmado;
- o que é hipótese;
- o que precisa de validação humana;
- qual artefato a próxima etapa deve consumir.
