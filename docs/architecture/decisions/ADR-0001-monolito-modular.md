# ADR-0001 — Começar com Monólito Modular

- **Status:** Aceito como direção inicial
- **Data:** 2026-12-10

## Contexto

O produto será desenvolvido por uma pessoa assistida por IA. O MVP precisa de perfis, publicações, taxonomia, feed, interações e moderação, mas ainda não possui requisitos de escala que justifiquem sistemas distribuídos.

## Decisão

Construir o backend como uma única aplicação Spring Boot, organizada em módulos por capacidade de negócio. A web e a API podem ser implantadas separadamente, mas não haverá microsserviços no primeiro MVP.

## Consequências positivas

- Menos infraestrutura para desenvolver e operar;
- transações locais mais simples;
- debug e testes mais diretos;
- fronteiras de domínio são praticadas sem o custo de sistemas distribuídos;
- possibilidade de extrair um módulo mais tarde, se existir uma razão mensurável.

## Consequências negativas e riscos

- Fronteiras mal definidas podem criar dependências internas excessivas;
- a aplicação é implantada como uma unidade;
- módulos podem precisar de refatoração se surgirem necessidades diferentes de escala.

## Alternativas consideradas

- **Microsserviços desde o início:** rejeitado por custo operacional e ausência de necessidade demonstrada.
- **Backend sem módulos definidos:** rejeitado porque tende a misturar regras e dificultar a evolução.

## Condições para reconsiderar

Reavaliar se houver gargalos claros de escala, necessidades de deploy independente, requisitos de isolamento ou limitações comprovadas de uma única aplicação.
