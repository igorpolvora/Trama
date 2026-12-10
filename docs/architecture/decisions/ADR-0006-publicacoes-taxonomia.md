# ADR-0006 — Modelo Unificado de Publicações e Taxonomia Hierárquica

- **Status:** Recomendado para o MVP
- **Data:** 2026-12-10

## Contexto

A plataforma precisa permitir artigos, projetos, pesquisas, perguntas, anotações e recursos sem criar uma implementação isolada para cada formato. Também precisa representar áreas do conhecimento e assuntos específicos.

## Decisão

Usar uma entidade central `posts` com um campo `type` e campos comuns (`title`, `body`, `status`, autoria e timestamps). Usar uma entidade `topics` com `parent_id` para representar hierarquia e uma tabela de junção `post_topics` para classificar publicações em múltiplos assuntos.

## Consequências positivas

- Feed, busca, comentários e moderação trabalham sobre um tipo comum;
- novos tipos podem ser adicionados sem duplicar todo o modelo;
- taxonomia pode crescer sem tabelas separadas para cada nível disciplinar;
- publicações podem ser descobertas por vários assuntos.

## Consequências negativas

- Tipos diferentes podem precisar de metadados específicos no futuro;
- a árvore de assuntos requer regras de validação para evitar ciclos e hierarquias inválidas;
- um único corpo de conteúdo não captura todas as estruturas acadêmicas possíveis.

## Regra de evolução

Adicionar campos ou tabelas específicas apenas quando um formato exigir comportamento significativamente distinto. Se isso acontecer, preservar a entidade central e explicitar a relação com o formato especializado.
