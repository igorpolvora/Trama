# ADR-0002 — Stack Web e Backend

- **Status:** Recomendado; validar versões e compatibilidade na criação dos projetos
- **Data:** 2026-12-10

## Contexto

A pessoa desenvolvedora quer aprender arquitetura e backend em profundidade, enquanto constrói um produto real e mantém a possibilidade de lançar um aplicativo mobile futuramente.

## Decisão

- Frontend web: Next.js, React e TypeScript.
- Backend: Java e Spring Boot.
- Integração: API REST versionada.
- Banco: PostgreSQL.
- Persistência: Spring Data JPA/Hibernate.
- Migrações: Flyway.
- Testes de backend: JUnit, Mockito e Testcontainers.

## Justificativa

Java/Spring Boot oferece prática explícita com APIs, validação, transações, segurança, persistência e testes. TypeScript/React/Next.js permite criar a experiência web responsiva e mantém separada a apresentação da regra de negócio. Uma API REST pode ser reutilizada por um cliente mobile futuro.

## Trade-offs

- Será necessário manter dois projetos tecnológicos e compreender a integração entre eles.
- A stack exige mais configuração do que uma plataforma backend integrada.
- Next.js não deve virar um segundo backend de domínio; a lógica essencial permanece na API Java.

## Alternativas consideradas

- Next.js + Supabase: menor esforço operacional, mas oferece menos prática com backend Java.
- Java server-rendered: reduz separação entre frontend e backend, mas não atende tão diretamente ao plano de compartilhar uma API com aplicativo mobile.

## Condição de revisão

Revisar se a implementação se tornar excessivamente lenta ou se houver mudança real de prioridade. Fixar versões específicas apenas depois de verificar a compatibilidade oficial.
