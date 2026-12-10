# Requisitos do Produto — MVP

**Status:** baseline inicial para validação. Os requisitos podem mudar após entrevistas e testes com usuários.

## 1. Objetivo

Entregar uma aplicação web responsiva na qual pessoas possam publicar conhecimentos, descobrir conteúdos por interesse, interagir com autores e construir conexões intelectuais.

## 2. Personas iniciais

- **Estudante/autodidata:** compartilha projetos, perguntas, anotações e descobertas.
- **Professor/pesquisador:** publica artigos, recursos ou discussões e interage com leitores.
- **Leitor/colaborador:** descobre conteúdos, comenta, salva publicações e segue autores ou assuntos.
- **Moderador:** analisa denúncias e limita conteúdos que violem as regras da plataforma.

Uma pessoa pode exercer mais de um desses papéis. No MVP, não há necessidade de tipos rígidos de conta para estudante, professor ou pesquisador.

## 3. Requisitos funcionais

Prioridades: **P0** = necessário para o primeiro MVP; **P1** = importante após o fluxo central estar estável; **P2** = posterior.

### Identidade e perfis

- **RF-001 — Autenticação (P0):** permitir entrar e sair da conta por meio de um provedor de identidade gerenciado. O provedor específico ainda será escolhido.
- **RF-002 — Criar perfil (P0):** após a autenticação, criar um perfil associado à identidade externa.
- **RF-003 — Editar perfil (P0):** permitir alterar nome público, identificador (`handle`), biografia e interesses.
- **RF-004 — Visualizar perfil (P0):** exibir perfil público, assuntos de interesse e publicações publicadas.
- **RF-005 — Privacidade básica (P0):** não expor e-mail, identificadores internos do provedor ou outros campos privados em respostas públicas.

### Publicações

- **RF-006 — Criar publicação (P0):** permitir criar conteúdo com tipo, título, corpo e assuntos associados.
- **RF-007 — Tipos de publicação (P0):** suportar inicialmente `ARTICLE`, `PROJECT`, `RESEARCH`, `QUESTION`, `NOTE` e `RESOURCE`.
- **RF-008 — Rascunhos (P0):** permitir salvar uma publicação como rascunho, visível apenas ao autor.
- **RF-009 — Publicar (P0):** permitir tornar uma publicação pública após validação.
- **RF-010 — Editar e remover (P0):** somente o autor pode editar ou remover sua publicação; autorização deve ser verificada no backend.
- **RF-011 — Visualizar publicação (P0):** exibir conteúdo, autor, tipo, assuntos, data e interações permitidas.
- **RF-012 — Referências/links (P0):** permitir incluir links externos no corpo ou em uma lista simples de referências. Upload de documentos avançado não é requisito do primeiro corte.

### Taxonomia e descoberta

- **RF-013 — Árvore de assuntos (P0):** representar áreas, subáreas e assuntos por uma taxonomia hierárquica.
- **RF-014 — Classificar publicação (P0):** associar uma publicação a um ou mais assuntos existentes.
- **RF-015 — Feed recente (P0):** listar publicações públicas em ordem cronológica, com paginação.
- **RF-016 — Busca (P0):** pesquisar publicações por texto e filtrar por tipo e assunto usando recursos do PostgreSQL.
- **RF-017 — Feed de seguidos (P1):** oferecer uma visão de publicações de pessoas seguidas.
- **RF-018 — Recomendações (P2):** recomendações personalizadas mais avançadas não fazem parte do MVP.

### Interações sociais

- **RF-019 — Seguir/deixar de seguir (P0):** permitir seguir outros perfis e remover essa relação.
- **RF-020 — Comentar (P0):** permitir criar, listar, editar e remover comentários, com autorização de autoria. No MVP, comentários não precisam de respostas aninhadas.
- **RF-021 — Reagir (P1):** permitir uma reação simples por usuário e publicação. A reação inicial pode ser um único tipo, como “curtir”.
- **RF-022 — Salvar publicação (P1):** permitir que cada usuário mantenha sua lista privada de publicações salvas.

### Segurança e moderação

- **RF-023 — Denunciar conteúdo (P0):** permitir denunciar publicação, comentário ou perfil, informando um motivo.
- **RF-024 — Revisar denúncias (P0):** oferecer uma interface administrativa mínima para analisar denúncias e ocultar conteúdo quando necessário.
- **RF-025 — Bloqueio e mensagens privadas (P2):** ficam fora do MVP inicial, salvo se a validação revelar uma necessidade imediata.

## 4. Requisitos não funcionais

- **RNF-001 — Responsividade:** as principais jornadas devem funcionar em celular, tablet e desktop.
- **RNF-002 — Segurança por padrão:** validar entrada, verificar autorização no backend e não confiar em dados enviados pelo cliente.
- **RNF-003 — Gestão de segredos:** credenciais e chaves ficam em variáveis de ambiente/gestor de segredos, nunca no Git.
- **RNF-004 — Proteção contra abuso:** aplicar limites de requisições e limites de tamanho para publicações, comentários e uploads quando habilitados.
- **RNF-005 — Consistência:** constraints do banco devem impedir duplicações e relações inválidas relevantes, como seguir a si mesmo.
- **RNF-006 — Migrações reproduzíveis:** toda alteração do banco deve ser versionada em Flyway.
- **RNF-007 — Testabilidade:** regras de domínio e casos de uso devem ser testáveis sem depender de serviços externos reais.
- **RNF-008 — Observabilidade básica:** logs úteis de aplicação e erros sem registrar tokens, senhas ou conteúdo sensível desnecessário.
- **RNF-009 — Recuperação:** escolher um serviço de banco com backup e documentar como validar a restauração antes de produção.
- **RNF-010 — Acessibilidade:** seguir semântica HTML, navegação por teclado, estados de foco visíveis e contraste adequado; aproximar-se de WCAG 2.2 AA.
- **RNF-011 — Desempenho:** usar paginação, evitar consultas N+1 e medir endpoints principais em ambiente de teste. Definir metas quantitativas após estabelecer o primeiro baseline.
- **RNF-012 — Evolução:** manter API versionada e módulos separados, evitando dependências circulares entre módulos.
- **RNF-013 — Internacionalização futura:** começar em português; evitar acoplar regras de negócio a textos exibidos na interface.
- **RNF-014 — Privacidade:** definir política de privacidade, retenção e exclusão de dados antes de abrir o produto ao público.

## 5. Fora do escopo inicial

- Aplicativo mobile nativo;
- Mensagens privadas e chat em tempo real;
- Grupos com permissões complexas;
- Edição colaborativa de documentos;
- Marketplace, cursos pagos ou monetização;
- Algoritmos de recomendação com machine learning;
- Microsserviços, service mesh ou orquestração Kubernetes;
- Motor de busca distribuído separado do PostgreSQL.

## 6. Critérios de aceitação do primeiro fluxo vertical

O primeiro fluxo completo será “criar perfil → criar rascunho → publicar → visualizar publicação”. Deve satisfazer todos os pontos:

1. Um usuário autenticado consegue criar ou completar seu perfil.
2. Uma publicação válida é persistida com autor e timestamps.
3. Uma publicação em rascunho não aparece em páginas públicas nem em busca pública.
4. Uma publicação publicada aparece para outros usuários.
5. Um usuário não consegue editar, publicar ou remover conteúdo de outro usuário alterando o ID enviado à API.
6. Dados inválidos resultam em respostas de erro consistentes e não deixam dados parciais.
7. Há testes automatizados para o caso de sucesso, validação e autorização.
