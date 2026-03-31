---
applyTo: "frontend/**,src/frontend/**,web/**,ui/**"
---

Ao trabalhar em frontend:

- trate a UI como projeção do produto alvo, não como espelho do legado;
- preserve fluxos relevantes do usuário, não necessariamente a mesma estrutura de telas;
- priorize consistência de estado, clareza de UX e desacoplamento da camada de dados;
- documente dependências com contratos de API e estados esperados;
- sempre explicite loading, erro, vazio e sucesso;
- não acople componentes à lógica de negócio que deveria estar em serviços, hooks ou camada de aplicação.

Quando redesenhar tela, registre:
- o fluxo legado equivalente;
- o ganho esperado de UX/manutenção;
- riscos de mudança de comportamento.
