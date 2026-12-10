# ADR-0004 — Autenticação Gerenciada e OIDC

- **Status:** Direção aceita; fornecedor e fluxo de sessão pendentes
- **Data:** 2026-12-10

## Contexto

O produto precisa de cadastro, login, recuperação de conta e identidade para autorizar operações. Construir um sistema próprio de credenciais ampliaria o risco de segurança e desviaria o esforço do produto.

## Decisão

Utilizar um provedor de identidade gerenciado compatível com OIDC. A API Java validará a identidade e aplicará a autorização de negócio por meio do Spring Security, conforme o mecanismo de tokens/sessão selecionado.

## Ainda não decidido

- Provedor específico;
- integração de login com Next.js;
- tratamento seguro de sessão e refresh tokens;
- como a web transmite credenciais à API;
- logout global e revogação de sessão;
- configuração de ambientes de desenvolvimento, teste e produção.

## Requisitos para escolher o provedor

- suporte a OIDC/OAuth 2.0 e fluxo apropriado para web;
- integração documentada com Spring Security;
- ambiente de desenvolvimento simples;
- proteção de segredos e configuração de callbacks;
- termos, custos e limites compatíveis com um MVP;
- meios para exportar dados de perfil ou reduzir lock-in quando possível.

## Próximo passo

Construir um protótipo pequeno de login e uma rota protegida antes de selecionar o mecanismo definitivo. Não implementar senha própria nem armazenar tokens de longa duração em `localStorage` como atalho.
