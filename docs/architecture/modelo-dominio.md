# Modelo de Domínio Inicial

## 1. Princípios de modelagem

- Um perfil local é associado a uma identidade gerenciada externa; a aplicação não armazena senhas próprias.
- Publicações compartilham um núcleo comum (`type`, `title`, `body`, `status`), com campos específicos adicionados somente quando houver necessidade real.
- A taxonomia usa uma árvore de assuntos, permitindo representar área, subárea e tópico sem manter estruturas duplicadas.
- Arquivos não são armazenados diretamente como binários no PostgreSQL.
- Datas são armazenadas em UTC e convertidas para a zona local na apresentação.
- O identificador interno deve ser estável; `handle` é uma referência pública mutável, se a política permitir mudança.

## 2. Diagrama ER inicial

```mermaid
erDiagram
    PROFILE ||--o{ POST : authors
    PROFILE ||--o{ COMMENT : writes
    POST ||--o{ COMMENT : has
    PROFILE ||--o{ FOLLOW : follower
    PROFILE ||--o{ FOLLOW : followed
    PROFILE ||--o{ REACTION : creates
    POST ||--o{ REACTION : receives
    PROFILE ||--o{ BOOKMARK : saves
    POST ||--o{ BOOKMARK : bookmarked
    POST ||--o{ POST_TOPIC : classified_by
    TOPIC ||--o{ POST_TOPIC : classifies
    TOPIC o|--o{ TOPIC : parent_of
    PROFILE ||--o{ REPORT : submits

    PROFILE {
        uuid id PK
        string auth_subject UK
        string handle UK
        string display_name
        string bio
        string avatar_key
        datetime created_at
        datetime updated_at
    }
    POST {
        uuid id PK
        uuid author_id FK
        string type
        string title
        text body
        string status
        datetime created_at
        datetime updated_at
        datetime published_at
    }
    TOPIC {
        uuid id PK
        uuid parent_id FK
        string slug UK
        string name
        string description
    }
    POST_TOPIC {
        uuid post_id PK,FK
        uuid topic_id PK,FK
    }
    FOLLOW {
        uuid follower_id PK,FK
        uuid followed_id PK,FK
        datetime created_at
    }
    COMMENT {
        uuid id PK
        uuid post_id FK
        uuid author_id FK
        text body
        string status
        datetime created_at
        datetime updated_at
    }
    REACTION {
        uuid profile_id PK,FK
        uuid post_id PK,FK
        datetime created_at
    }
    BOOKMARK {
        uuid profile_id PK,FK
        uuid post_id PK,FK
        datetime created_at
    }
    REPORT {
        uuid id PK
        uuid reporter_id FK
        string target_type
        uuid target_id
        string reason
        string status
        datetime created_at
    }
```

## 3. Entidades e constraints

### `profiles`

Campos sugeridos: `id`, `auth_subject`, `handle`, `display_name`, `bio`, `avatar_key`, `created_at`, `updated_at`.

- `auth_subject` é único e corresponde ao identificador estável do provedor.
- `handle` deve ser normalizado e único, com regras de caracteres documentadas.
- E-mail não é um campo público do perfil.
- `avatar_key` é uma chave de objeto, não uma URL assinada permanente.

### `posts`

Campos sugeridos: `id`, `author_id`, `type`, `title`, `body`, `status`, `created_at`, `updated_at`, `published_at`, `removed_at` opcional.

Tipos iniciais: `ARTICLE`, `PROJECT`, `RESEARCH`, `QUESTION`, `NOTE`, `RESOURCE`.

Estados iniciais: `DRAFT`, `PUBLISHED`, `ARCHIVED`, `REMOVED`.

- Apenas o autor pode editar, publicar, arquivar ou remover sua publicação.
- `PUBLISHED` é publicamente legível.
- `DRAFT` só pode ser lido pelo autor e por operações administrativas autorizadas.
- `published_at` é definido na primeira publicação ou atualizado conforme a regra explicitamente escolhida.
- Não use `updated_at` como única ordenação de feed; edições não devem fazer uma publicação antiga parecer nova sem decisão explícita.

### `topics` e `post_topics`

- `topics.parent_id` permite hierarquia.
- `slug` deve ser único conforme a política de normalização.
- Uma publicação pode ser associada a múltiplos assuntos.
- A interface pode apresentar níveis como área, subárea e assunto sem exigir tabelas separadas para cada nível.

### `follows`

- Chave composta sugerida: `(follower_id, followed_id)`.
- Constraint: `follower_id <> followed_id`.
- Uma relação duplicada deve ser rejeitada ou tratada como operação idempotente.

### `comments`

- Cada comentário pertence a uma publicação e tem um autor.
- MVP: sem respostas aninhadas; pode-se adicionar `parent_id` depois se a necessidade for validada.
- Comentários ocultos/removidos não devem aparecer em listagens públicas.

### `reactions` e `bookmarks`

- Chave composta por perfil e publicação para impedir duplicação.
- Bookmarks são privados por padrão.
- Reações devem ser idempotentes quando possível.

### `reports`

O diagrama usa `target_type` + `target_id` para representar uma denúncia contra diferentes tipos de alvo. Essa abordagem polimórfica não cria uma foreign key direta para todas as tabelas; o serviço precisa validar que o alvo existe e é reportável. Se a integridade referencial no banco for preferida, substitua esses campos por referências nullable e uma constraint que permita exatamente um alvo.

## 4. Índices iniciais a considerar

- `profiles(handle)` único;
- `posts(status, published_at DESC, id DESC)`;
- `posts(author_id, created_at DESC)`;
- `post_topics(topic_id, post_id)`;
- `follows(followed_id, follower_id)` e a chave única de relacionamento;
- `comments(post_id, created_at, id)`;
- `reports(status, created_at)`.

Índices finais devem ser confirmados pelas queries reais e pelo `EXPLAIN ANALYZE`, evitando indexar indiscriminadamente todas as colunas.

## 5. Decisões ainda pendentes

- Permitir ou não renomear `handle`;
- Limites de tamanho de título e corpo;
- Suporte a Markdown ou editor rico;
- Política de exclusão de conta e conteúdo associado;
- Se publicações podem ser privadas ou não listadas no futuro;
- Como tratar versionamento de conteúdo e histórico de edição.
