# Rede Social de Conhecimento — Documentação do Projeto

Este repositório reúne a documentação inicial de produto, arquitetura e implementação da rede social de conhecimento.

## Resumo técnico

- **Produto:** plataforma para publicar, descobrir e discutir conhecimento e conectar pessoas por interesses intelectuais.
- **Web:** Next.js, React e TypeScript.
- **Backend:** Java e Spring Boot, organizado como monólito modular.
- **API:** REST versionada, inicialmente em `/api/v1`.
- **Persistência:** PostgreSQL, Spring Data JPA/Hibernate e Flyway.
- **Testes:** JUnit, Mockito e Testcontainers.
- **Execução local:** Docker Compose.
- **Autenticação:** provedor de identidade gerenciado compatível com OIDC; provedor específico ainda não escolhido.
- **Deploy:** web e API com deploys independentes; banco gerenciado quando publicado.

## Como ler os documentos

1. `ideia.md` — visão de produto e hipóteses iniciais.
2. `docs/product/requisitos.md` — requisitos funcionais, não funcionais e limites do MVP.
3. `docs/product/metricas-validacao.md` — como verificar se o produto resolve um problema real.
4. `docs/architecture/visao-geral.md` — princípios e decisões gerais de arquitetura.
5. `docs/architecture/c4-contexto.md` e `c4-containers.md` — diagramas C4 de contexto e containers.
6. `docs/architecture/c4-componentes-api.md` — componentes internos do backend.
7. `docs/architecture/modelo-dominio.md` — entidades, relações e regras fundamentais.
8. `docs/architecture/api-rest-inicial.md` — proposta inicial de endpoints.
9. `docs/architecture/seguranca.md` — requisitos de segurança e privacidade.
10. `docs/architecture/decisions/` — Architecture Decision Records (ADRs).
11. `docs/implementation/plano-de-entrega.md` — ordem sugerida de desenvolvimento.
12. `AGENTS.md` e `docs/ai/guia-de-uso-da-ia.md` — instruções para colaborar com ferramentas de IA.

## Status da documentação

Este é um **baseline inicial**, não uma especificação imutável. Os documentos distinguem decisões recomendadas de pontos ainda não resolvidos. Atualize-os quando decisões forem tomadas ou quando entrevistas e testes mudarem as hipóteses do produto.

## Princípios de implementação

- Começar com um monólito modular, não microsserviços.
- Priorizar fluxos completos e pequenos em vez de implementar muitas funcionalidades isoladas.
- Manter regras de negócio no backend e não confiar no frontend para autorização.
- Versionar todas as migrações do banco.
- Não adicionar infraestrutura ou dependências sem uma necessidade concreta.
- Testar caminhos críticos, permissões e casos de erro.
- Não considerar código gerado por IA correto sem revisão e testes.
