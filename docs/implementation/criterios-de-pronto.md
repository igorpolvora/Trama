# Definition of Done — Critérios de Pronto

Uma funcionalidade não está pronta apenas porque “funciona no meu navegador”. Use os critérios aplicáveis ao risco e ao tipo de mudança.

## Funcionalidade

- [ ] Critérios de aceitação atendidos.
- [ ] Estados de carregamento, erro e ausência de dados tratados no frontend.
- [ ] Validação de entrada implementada na API.
- [ ] Autorização verificada no servidor para recursos protegidos.
- [ ] Respostas e erros coerentes com o contrato da API.

## Persistência

- [ ] Migration Flyway adicionada se o esquema mudou.
- [ ] Constraints e índices necessários avaliados.
- [ ] Transações definidas para operações que precisam de atomicidade.
- [ ] Não há consultas N+1 evidentes nos caminhos principais.

## Testes

- [ ] Testes unitários para regras de negócio relevantes.
- [ ] Testes de integração para persistência e fluxo crítico quando necessário.
- [ ] Casos negativos e autorização testados.
- [ ] Testes existentes continuam passando.

## Segurança e privacidade

- [ ] Nenhum segredo ou dado real sensível adicionado ao repositório.
- [ ] Conteúdo fornecido por usuários é tratado como não confiável.
- [ ] Logs e mensagens de erro não expõem detalhes sensíveis.
- [ ] Rate limits, limites de tamanho e paginação foram considerados.

## Documentação e revisão

- [ ] Documentação/contratos atualizados quando aplicável.
- [ ] ADR atualizado se a mudança altera uma decisão arquitetural.
- [ ] Dependências novas têm justificativa documentada.
- [ ] O autor consegue explicar a solução e seus trade-offs.
- [ ] Comandos de build/teste executados foram registrados com resultados verdadeiros.
