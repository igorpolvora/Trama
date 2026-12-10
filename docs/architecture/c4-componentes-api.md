# Componentes Internos da API

Este diagrama descreve a organização lógica dentro do monólito Spring Boot. As camadas não precisam virar módulos Maven/Gradle separados no MVP.

```mermaid
flowchart TB
    http["Controllers REST<br/>DTOs e validação de entrada"]
    app["Casos de uso / Application Services<br/>Transações e coordenação"]
    domain["Domínio<br/>Regras e invariantes"]
    ports["Interfaces de persistência<br/>e integrações"]
    jpa["Adaptadores JPA<br/>Spring Data / Hibernate"]
    oidc["Adaptador de identidade<br/>Spring Security Resource Server"]
    storage["Adaptador de arquivos<br/>(quando habilitado)"]
    db[("PostgreSQL")]
    idp["Provedor OIDC"]
    object["Object Storage"]

    http --> app
    app --> domain
    app --> ports
    ports --> jpa
    jpa --> db
    http --> oidc
    oidc --> idp
    app --> storage
    storage --> object
```

## Regras de dependência

- Controllers coordenam a fronteira HTTP; não devem conter regras de negócio complexas.
- Casos de uso expressam operações como criar publicação, publicar rascunho, comentar e seguir usuário.
- O domínio contém invariantes, como não permitir seguir a si mesmo e respeitar transições de estado.
- Repositórios abstraem persistência; consultas complexas devem ser explícitas e testadas.
- Integrações externas ficam atrás de adaptadores para limitar o acoplamento.
- DTOs de API não devem ser entidades JPA expostas diretamente.
- Evite abstrações genéricas sem uso real. A estrutura deve servir à clareza, não criar camadas vazias.

## Organização por pacote sugerida

```text
com.example.knowledgenetwork/
├── profile/
├── content/
├── taxonomy/
├── social/
├── feed/
└── moderation/
```

Dentro de cada módulo, use `api`, `application`, `domain` e `infrastructure` conforme a complexidade exigir.
