---
applyTo: "backend/**,src/backend/**,api/**,services/**"
---

Ao trabalhar em backend:

- implemente comportamento com base em `specifications/target-product/`;
- siga as decisões de `docs/adr/`;
- não crie acoplamentos desnecessários entre módulos;
- prefira arquitetura por caso de uso/vertical slice ou módulos de domínio;
- se a regra de negócio estiver misturada com infraestrutura, separe antes de expandir a funcionalidade;
- toda regra relevante precisa de teste;
- anote lacunas de especificação em vez de adivinhar.

Estrutura preferida:
- domínio / aplicação / infraestrutura claramente separados quando isso reduzir acoplamento;
- DTOs/contratos explícitos;
- validação de entrada consistente;
- tratamento de erro padronizado;
- logs estruturados;
- observabilidade prevista desde o início.
