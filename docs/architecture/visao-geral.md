# Visão Geral da Arquitetura

## 1. Decisão de alto nível

Construir uma aplicação web responsiva e uma API independente como **monólito modular**. O frontend e o backend podem ser publicados separadamente, mas o backend começa como uma única aplicação Spring Boot conectada a um banco PostgreSQL.

## 2. Stack de referência

- Web: Next.js, React e TypeScript.
- Backend: Java e Spring Boot.
- API: REST, prefixada por `/api/v1`.
- Persistência: PostgreSQL, Spring Data JPA/Hibernate.
- Migrações: Flyway.
- Testes: JUnit, Mockito e Testcontainers.
- Identidade: provedor OIDC gerenciado, ainda não escolhido.
- Arquivos: armazenamento de objetos quando anexos forem implementados.
- Execução local: Docker Compose.
- Deploy: aplicação web e API em serviços gerenciados separados, com PostgreSQL gerenciado.

A versão exata de Java, Spring Boot, Next.js e demais dependências será fixada durante a criação dos projetos, após verificar compatibilidade e suporte vigente. Não copiar versões de exemplo sem confirmar a documentação oficial.

## 3. Princípios

1. **Simplicidade proporcional:** evitar infraestrutura distribuída sem necessidade comprovada.
2. **Módulos por capacidade de negócio:** conteúdo, perfis, taxonomia, social, feed e moderação.
3. **Regras no backend:** a interface não é uma fronteira de segurança.
4. **Contrato explícito:** endpoints, erros e DTOs devem ter formatos documentados.
5. **Banco relacional como fonte principal:** não introduzir uma segunda base sem caso de uso concreto.
6. **Migrações versionadas:** mudanças no esquema são revisadas e rastreáveis.
7. **Teste por risco:** cobrir especialmente autorização, publicação, feed e moderação.
8. **Evolução orientada a evidência:** adicionar infraestrutura quando métricas, escala ou requisitos exigirem.

## 4. Módulos do backend

- `profile`: perfil público e preferências do usuário.
- `content`: publicações, estados, autoria e leitura/escrita.
- `taxonomy`: assuntos hierárquicos e classificação.
- `social`: seguir, comentários, reações e itens salvos.
- `feed`: composição e paginação das timelines.
- `moderation`: denúncias, revisão e ocultação de conteúdo.

Os módulos podem compartilhar o mesmo processo e o mesmo banco no início. Dependências entre módulos devem ser explícitas e direcionadas; evite que qualquer módulo consulte livremente tabelas e repositórios internos de todos os demais.

## 5. Comunicação

- Navegador ↔ aplicação web: HTTPS.
- Aplicação web ↔ API Spring Boot: HTTPS e JSON REST.
- API ↔ PostgreSQL: conexão privada e credenciais de aplicação.
- Autenticação: fluxo com provedor OIDC; a escolha de armazenamento de sessão/tokens deve ser resolvida em ADR antes da implementação de login.
- Uploads: quando habilitados, arquivos vão para object storage; o banco guarda metadados e chave do objeto.

## 6. Decisões ainda abertas

- Provedor específico de autenticação e desenho de sessão entre navegador, Next.js e API;
- Host e estratégia de deploy;
- Serviço de object storage;
- Suporte inicial a anexos além de links externos;
- Política de visibilidade para perfis e publicações;
- Metas de desempenho com base em carga realista;
- Estratégia de exclusão/retention de contas e conteúdo.

Consulte os ADRs em `decisions/` para o contexto e os trade-offs das decisões já recomendadas.
