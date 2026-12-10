# ADR-0007 — Feed Cronológico e Paginação por Cursor

- **Status:** Recomendado para o MVP
- **Data:** 2026-12-10

## Contexto

O feed é central para a descoberta. A primeira versão não tem dados, métricas ou escala suficientes para justificar um algoritmo complexo de recomendação.

## Decisão

Começar com um feed cronológico de publicações publicadas, ordenado por `published_at DESC` e um identificador estável como desempate. Implementar paginação baseada em cursor com limite máximo por requisição.

## Consequências positivas

- Comportamento simples de entender e testar;
- consultas previsíveis;
- menos carga e complexidade que paginação por offset em listas que mudam com frequência;
- cria baseline para comparar futuras melhorias de relevância.

## Consequências negativas

- Pode haver menos personalização;
- usuários novos podem ver conteúdo pouco relevante se não houver conteúdo inicial suficiente;
- mudanças de ordenação futuras exigirão métricas e migração cuidadosa.

## Evolução

Primeiro adicionar filtro por tópico e feed de pessoas seguidas. Só depois considerar ranking baseado em sinais de interesse, diversidade, qualidade e feedback de usuários.
