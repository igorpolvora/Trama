# C4 — Diagrama de Containers

## Containers lógicos

```mermaid
flowchart TB
    user["Usuário<br/>Navegador mobile/desktop"]
    web["Aplicação Web<br/>Next.js + React + TypeScript<br/>Interface responsiva"]
    api["API Backend<br/>Java + Spring Boot<br/>REST /api/v1"]
    db[("PostgreSQL<br/>Dados relacionais")]
    idp["Provedor OIDC<br/>Autenticação"]
    object["Object Storage<br/>Arquivos, quando habilitados"]

    user <-->|"HTTPS"| web
    web <-->|"HTTPS / JSON REST"| api
    user <-->|"Fluxo de autenticação"| idp
    api -->|"Validar JWT / identidade"| idp
    api <-->|"SQL via JPA/Hibernate"| db
    api <-->|"API de objetos"| object
```

## Responsabilidades

### Aplicação Web

- Renderizar páginas públicas de perfis e publicações;
- oferecer fluxos de autenticação, publicação, busca e interação;
- validar os dados para melhorar a experiência, sem substituir a validação da API;
- lidar com estados de carregamento, erro, vazio e paginação;
- não armazenar segredos de backend no código executado no navegador.

### API Backend

- expor endpoints REST versionados;
- autenticar requisições conforme o mecanismo definido;
- aplicar autorização, validação e regras de domínio;
- coordenar transações;
- persistir dados e emitir erros consistentes;
- registrar logs sem expor tokens ou dados sensíveis.

### PostgreSQL

- manter a fonte principal dos dados de negócio;
- impor integridade referencial, unicidade e constraints;
- suportar consultas e busca inicial;
- ser evoluído por migrations Flyway.

### Provedor OIDC

- cuidar de credenciais e autenticação, evitando a criação de um sistema de senhas próprio;
- emitir tokens ou estabelecer a sessão conforme a integração escolhida.

### Object Storage

- armazenar arquivos binários;
- manter controle de acesso e limites de tamanho;
- usar URLs temporárias ou mecanismo equivalente quando arquivos não forem públicos.

## Decisão pendente importante

O fluxo exato de sessão entre Next.js, navegador, provedor OIDC e API ainda precisa ser decidido antes de implementar login. Não armazene tokens de longa duração de forma insegura no navegador. Registre a escolha em um ADR atualizado depois de fazer um pequeno protótipo de autenticação.
