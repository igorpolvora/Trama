# C4 — Diagrama de Contexto

## Escopo

O sistema é a Rede Social de Conhecimento. O diagrama mostra as pessoas e sistemas externos que interagem com o produto, sem detalhar tecnologia interna.

```mermaid
flowchart LR
    estudante["Estudante / autodidata"]
    educador["Professor / pesquisador"]
    moderador["Moderador"]
    produto[["Rede Social de Conhecimento"]]
    idp["Provedor de identidade OIDC"]
    storage["Armazenamento de objetos<br/>(quando uploads forem habilitados)"]
    email["Serviço de e-mail<br/>(opcional, se necessário)"]

    estudante -->|"Publica, descobre e comenta conhecimento"| produto
    educador -->|"Publica artigos, recursos e discussões"| produto
    moderador -->|"Analisa denúncias e modera conteúdo"| produto
    produto <-->|"Login e identidade"| idp
    produto <-->|"Arquivos e metadados de objetos"| storage
    produto -.->|"E-mails transacionais, se habilitados"| email
```

## Notas

- O provedor de identidade é externo e ainda não foi escolhido.
- O serviço de e-mail é opcional no MVP, dependendo das necessidades de verificação de conta e recuperação.
- O object storage só será necessário quando a aplicação permitir uploads; links externos podem cobrir o primeiro corte.
- O diagrama representa relações lógicas, não uma decisão sobre fornecedor.
