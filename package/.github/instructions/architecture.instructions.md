---
applyTo: "docs/adr/**/*.md,specifications/target-architecture/**/*.md,infra/**"
---

Ao produzir decisões de arquitetura:

- proponha sempre pelo menos 2 opções viáveis;
- documente trade-offs;
- evite escolher microservices sem motivo operacional real;
- considere manutenção, onboarding, testes, observabilidade, segurança, custo e rollout;
- relacione a decisão com problemas concretos do legado;
- diferencie claramente decisão de produto, decisão de arquitetura e restrição operacional.

Toda decisão arquitetural deve responder:
- qual problema do legado esta decisão resolve?
- quais novos problemas ela introduz?
- quais capacidades organizacionais ela exige?
- como validar se ela foi boa após 3 a 6 meses?
