# Segurança, Privacidade e Moderação

## 1. Modelo de confiança

- O navegador é uma fronteira não confiável.
- Todos os campos enviados pelo cliente podem ser manipulados.
- O backend é responsável por autenticação, autorização, validação e regras de negócio.
- Provedores de identidade e armazenamento são dependências externas e precisam de configuração segura.
- Publicações, comentários, links e nomes de arquivos podem conter conteúdo malicioso.

## 2. Autenticação

- Utilizar provedor de identidade gerenciado, compatível com OIDC.
- Não implementar armazenamento de senhas ou emissão própria de tokens no MVP.
- Configurar Spring Security para validar os tokens/sessões de acordo com a integração escolhida.
- Validar emissor, audiência, expiração e assinatura dos tokens conforme o mecanismo usado.
- Definir o fluxo de sessão e refresh token antes de implementar login; evitar tokens de longa duração em `localStorage`.
- Proteger rotas administrativas por uma autoridade explícita.

## 3. Autorização

- Aplicar a menor permissão necessária.
- Derivar a identidade do usuário autenticado, não de um `userId` informado pelo cliente.
- Verificar propriedade em operações de editar, publicar, arquivar e remover.
- Restringir leitura de rascunhos ao autor e a administradores autorizados.
- Garantir que favoritos e campos privados de perfil não apareçam em recursos públicos.
- Testar IDOR/BOLA: trocar um ID na URL não deve revelar nem permitir alterar dados de outro usuário.

## 4. Validação e conteúdo de usuários

- Validar tamanho, formato e limites de todos os campos no backend.
- Renderizar Markdown ou HTML com sanitização adequada; não confiar em HTML arbitrário.
- Aplicar política de links permitidos/alertas quando necessário.
- Limitar tamanho de título, corpo, comentário e payload.
- Se uploads forem habilitados, validar tamanho, extensão e tipo real do arquivo; tratar nomes como dados não confiáveis; usar object storage e servir conteúdo de forma segura.
- Evitar SSRF ao buscar URLs fornecidas pelo usuário. No MVP, não buscar automaticamente o conteúdo de URLs externas no backend.

## 5. Abuso e disponibilidade

- Aplicar rate limiting nos endpoints de login, publicação, comentário, busca e denúncia conforme capacidade da plataforma.
- Impor paginação e limites máximos por requisição.
- Evitar operações sem limites e consultas amplas que possam gerar custo excessivo.
- Adicionar mecanismos de denúncia, revisão e ocultação de conteúdo.
- Criar regras da comunidade e canal de contato antes do lançamento público.

## 6. Dados e segredos

- Usar HTTPS nos ambientes publicados.
- Guardar secrets em variáveis de ambiente ou secret manager.
- Versionar apenas `.env.example` com valores fictícios; ignorar `.env` real.
- Não registrar tokens, cookies, senhas, credenciais ou conteúdo privado desnecessário em logs.
- Definir política de retenção, exportação e exclusão de dados antes de produção.
- Configurar backup e testar restauração do banco.

## 7. Checklist antes do lançamento público

- [ ] Nenhum secret no repositório ou nas imagens de deploy.
- [ ] Verificação de autorização implementada e coberta por testes.
- [ ] CORS e origens permitidas configurados intencionalmente.
- [ ] Cookies e sessão configurados com atributos adequados, quando aplicável.
- [ ] Rate limiting aplicado a endpoints sensíveis.
- [ ] Erros públicos não expõem stack traces.
- [ ] Entradas e conteúdo renderizado foram avaliados contra XSS e injeção.
- [ ] Denúncias e moderação têm fluxo operacional.
- [ ] Política de privacidade e termos/regras foram revisados.
- [ ] Procedimento de backup e restauração foi testado.
