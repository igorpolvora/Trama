# Plano de Entrega Incremental

A ordem abaixo prioriza fluxos completos e aprendizado. Não representa estimativa de calendário; avance quando os critérios de aceitação da etapa forem cumpridos.

## Fase 0 — Descoberta e preparação

- [ ] Entrevistar usuários potenciais e registrar problemas atuais.
- [ ] Definir escopo exato do MVP e nomes/identidade do produto provisórios.
- [ ] Criar repositório e revisar os documentos iniciais.
- [ ] Selecionar versões compatíveis da stack.
- [ ] Criar ADR para provedor de identidade após um protótipo.

**Saída:** requisitos prioritários claros e projeto inicial executável localmente.

## Fase 1 — Fundação técnica

- [ ] Configurar estrutura monorepo `apps/web` e `apps/api`.
- [ ] Configurar Java/Spring Boot e Next.js/TypeScript.
- [ ] Configurar PostgreSQL local via Docker Compose.
- [ ] Configurar Flyway com primeira migration.
- [ ] Criar pipeline CI com build e testes básicos.
- [ ] Estabelecer convenções de erro, logs e configuração por ambiente.

**Saída:** aplicações iniciam de maneira reproduzível e o CI valida a base.

## Fase 2 — Primeiro fluxo vertical

- [ ] Integrar provedor de identidade gerenciado.
- [ ] Proteger uma rota de teste na API.
- [ ] Criar perfil local associado à identidade externa.
- [ ] Implementar leitura e edição do próprio perfil.
- [ ] Criar página web de perfil.
- [ ] Testar autenticação, autorização e validação.

**Saída:** um usuário entra e consegue visualizar/editar seu perfil sem acessar dados de outros.

## Fase 3 — Publicação

- [ ] Implementar modelo `Post` e migration.
- [ ] Implementar criação de rascunho e publicação.
- [ ] Implementar consulta pública de conteúdo publicado.
- [ ] Implementar edição e remoção respeitando autoria.
- [ ] Construir formulário web e página de publicação.
- [ ] Testar visibilidade de rascunhos e ataques de IDOR/BOLA.

**Saída:** fluxo completo criar → publicar → visualizar, com autorização testada.

## Fase 4 — Taxonomia e descoberta

- [ ] Criar assuntos hierárquicos e vínculo publicação-assunto.
- [ ] Implementar feed cronológico.
- [ ] Implementar busca básica no PostgreSQL.
- [ ] Adicionar paginação por cursor e limites.
- [ ] Construir exploração de assuntos e estados de busca vazia/erro.

**Saída:** usuários encontram publicações por feed, busca e assunto.

## Fase 5 — Interações

- [ ] Implementar seguir/deixar de seguir.
- [ ] Implementar comentários e gestão de autoria.
- [ ] Adicionar reações e bookmarks se priorizados após teste de usuário.
- [ ] Testar duplicação e idempotência das operações.

**Saída:** publicações geram discussões e conexões relevantes.

## Fase 6 — Segurança operacional e beta

- [ ] Implementar denúncias e painel administrativo mínimo.
- [ ] Configurar rate limits e limites de payload.
- [ ] Configurar domínio, HTTPS, secrets e CORS.
- [ ] Configurar logs, monitoramento e alertas básicos.
- [ ] Configurar backups e testar restauração.
- [ ] Revisar privacidade, regras da comunidade e procedimentos de exclusão.
- [ ] Fazer teste exploratório com um grupo pequeno.

**Saída:** beta privado operacional, monitorável e com processo de moderação.

## Fase 7 — Ajustes com base em evidências

- [ ] Analisar ativação, retenção e interações úteis.
- [ ] Identificar gargalos de UX e de consultas usando métricas reais.
- [ ] Priorizar apenas funcionalidades apoiadas por necessidades observadas.
- [ ] Reavaliar decisões arquiteturais se houver evidência concreta.

**Saída:** decisão fundamentada sobre expandir, ajustar ou reduzir escopo.
