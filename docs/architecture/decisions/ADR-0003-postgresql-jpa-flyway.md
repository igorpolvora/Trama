# ADR-0003 — PostgreSQL, JPA/Hibernate e Flyway

- **Status:** Aceito como direção inicial
- **Data:** 2026-12-10

## Contexto

O domínio possui relações claras entre perfis, publicações, assuntos, comentários, seguidores, reações, favoritos e denúncias. Integridade referencial e consultas relacionais são importantes.

## Decisão

Usar PostgreSQL como fonte principal dos dados; Spring Data JPA/Hibernate para persistência no backend e Flyway para migrations versionadas.

## Consequências positivas

- Integridade referencial e constraints no banco;
- bom suporte a relações e consultas;
- ferramentas maduras no ecossistema Java;
- migrations revisáveis e reproduzíveis;
- busca inicial pode ser atendida pelos recursos do PostgreSQL.

## Consequências negativas

- É necessário compreender SQL, índices, transações e comportamento do ORM;
- JPA pode gerar consultas ineficientes se usado sem análise;
- migrations precisam ser mantidas em sincronia com o modelo.

## Regras

- Não expor entidades JPA diretamente na API.
- Não usar `ddl-auto=update` como mecanismo de evolução em ambientes compartilhados/produção.
- Criar migrations para alterações de esquema.
- Testar consultas críticas e monitorar problemas N+1.
- Adicionar índices com base em consultas reais e planos de execução.
