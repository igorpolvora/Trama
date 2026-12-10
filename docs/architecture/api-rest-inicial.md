# Contrato Inicial da API REST

**Estado:** proposta para orientar o MVP. Não é um contrato OpenAPI final.

## Convenções

- Prefixo: `/api/v1`.
- Corpo JSON para operações que recebem dados.
- Datas em ISO 8601/UTC.
- IDs internos como UUID.
- Paginação baseada em cursor, com `limit` limitado no servidor.
- Erros em formato consistente, preferencialmente inspirado em RFC 9457 Problem Details.
- O backend valida autenticação, autorização, tamanho dos dados e regras de negócio.

## Perfis

| Método | Endpoint | Acesso | Finalidade |
|---|---|---|---|
| `GET` | `/api/v1/profiles/{handle}` | Público | Consultar perfil público |
| `PATCH` | `/api/v1/me/profile` | Autenticado | Editar o próprio perfil |
| `GET` | `/api/v1/profiles/{handle}/posts` | Público | Listar publicações públicas do perfil |
| `POST` | `/api/v1/profiles/{profileId}/follows` | Autenticado | Seguir perfil |
| `DELETE` | `/api/v1/profiles/{profileId}/follows` | Autenticado | Deixar de seguir perfil |

## Publicações

| Método | Endpoint | Acesso | Finalidade |
|---|---|---|---|
| `POST` | `/api/v1/posts` | Autenticado | Criar rascunho |
| `GET` | `/api/v1/posts/{postId}` | Público se publicado; privado para o autor se rascunho | Consultar publicação |
| `PATCH` | `/api/v1/posts/{postId}` | Autor | Editar publicação |
| `POST` | `/api/v1/posts/{postId}/publish` | Autor | Publicar rascunho |
| `POST` | `/api/v1/posts/{postId}/archive` | Autor | Arquivar publicação |
| `DELETE` | `/api/v1/posts/{postId}` | Autor/moderação autorizada | Remover publicação |
| `GET` | `/api/v1/posts` | Público | Listar publicações com filtros e paginação |

Filtros de listagem sugeridos: `type`, `topic`, `q`, `cursor` e `limit`. A semântica exata de cursores deve ser documentada no OpenAPI.

## Feed e descoberta

| Método | Endpoint | Acesso | Finalidade |
|---|---|---|---|
| `GET` | `/api/v1/feed/recent` | Público | Feed cronológico de publicações públicas |
| `GET` | `/api/v1/feed/following` | Autenticado, P1 | Feed de perfis seguidos |
| `GET` | `/api/v1/search` | Público | Pesquisar publicações |
| `GET` | `/api/v1/topics` | Público | Listar e explorar taxonomia |
| `GET` | `/api/v1/topics/{slug}/posts` | Público | Listar publicações por assunto |

## Comentários e reações

| Método | Endpoint | Acesso | Finalidade |
|---|---|---|---|
| `GET` | `/api/v1/posts/{postId}/comments` | Público se a publicação for pública | Listar comentários com paginação |
| `POST` | `/api/v1/posts/{postId}/comments` | Autenticado | Criar comentário |
| `PATCH` | `/api/v1/comments/{commentId}` | Autor | Editar comentário |
| `DELETE` | `/api/v1/comments/{commentId}` | Autor/moderação autorizada | Remover comentário |
| `PUT` | `/api/v1/posts/{postId}/reaction` | Autenticado, P1 | Criar/garantir reação simples |
| `DELETE` | `/api/v1/posts/{postId}/reaction` | Autenticado, P1 | Remover reação |
| `PUT` | `/api/v1/posts/{postId}/bookmark` | Autenticado, P1 | Salvar publicação |
| `DELETE` | `/api/v1/posts/{postId}/bookmark` | Autenticado, P1 | Remover dos salvos |

## Moderação

| Método | Endpoint | Acesso | Finalidade |
|---|---|---|---|
| `POST` | `/api/v1/reports` | Autenticado | Denunciar publicação, comentário ou perfil |
| `GET` | `/api/v1/admin/reports` | Moderador | Consultar denúncias pendentes |
| `PATCH` | `/api/v1/admin/reports/{reportId}` | Moderador | Registrar decisão de moderação |

## Regras de autorização essenciais

- Um cliente não pode selecionar `author_id` livremente ao criar uma publicação; o backend deriva o autor da identidade autenticada.
- IDs de recurso não constituem autorização. Toda leitura de rascunho, edição ou remoção exige verificação de acesso.
- Dados privados de perfil e bookmarks não devem ser incluídos em endpoints públicos.
- Endpoints administrativos exigem uma permissão de moderador explícita.
- Operações idempotentes, como seguir e reagir, devem ter comportamento documentado em caso de repetição.

## Envelope de erro sugerido

Adote Problem Details (`application/problem+json`) quando apropriado, com `type`, `title`, `status`, `detail` e `instance`. Não retorne stack traces, consultas SQL ou detalhes internos em respostas públicas.
