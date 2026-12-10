# Instruções para agentes de IA e colaboradores

Leia este arquivo e os documentos relevantes de `docs/` antes de modificar o projeto.

## Regras gerais

1. Preserve a arquitetura de monólito modular. Não proponha microsserviços, filas, Redis, Kubernetes ou mecanismos de busca externos sem requisito concreto e uma decisão documentada.
2. Mantenha o backend Java/Spring Boot como autoridade para regras de negócio, validação, autorização e persistência.
3. Mantenha a interface web em Next.js/React/TypeScript. Não mova regras essenciais de negócio para componentes frontend.
4. Prefira dependências estáveis e conhecidas. Antes de adicionar uma biblioteca, explique por que as ferramentas existentes não são suficientes.
5. Não altere APIs, tabelas ou contratos silenciosamente. Se uma mudança afetar decisões existentes, atualize a documentação e proponha um ADR.
6. Toda alteração de esquema deve ter uma migration Flyway versionada. Não dependa de geração automática do esquema em ambientes compartilhados ou de produção.
7. Não inclua senhas, tokens, chaves ou dados pessoais reais no repositório. Use variáveis de ambiente e arquivos de exemplo sem segredos.
8. Toda operação que modifica dados deve validar a identidade, a autorização e a propriedade do recurso no backend.
9. Trate texto, links e arquivos fornecidos por usuários como entrada não confiável.
10. Escreva testes para regras de negócio, autorização e alterações relevantes. Não remova testes para fazer a implementação passar.
11. Não afirme que comandos ou testes foram executados se não foram executados.
12. Prefira pequenas mudanças com escopo claro. Evite refatorações amplas não solicitadas.

## Processo para cada tarefa

1. Leia os requisitos e os módulos afetados.
2. Resuma a abordagem e os arquivos que pretende alterar.
3. Implemente a menor solução completa que satisfaça os critérios de aceitação.
4. Adicione ou ajuste testes.
5. Execute os testes e verificações disponíveis; relate resultados reais.
6. Atualize a documentação se comportamento, arquitetura ou contrato tiver mudado.
7. Liste limitações, decisões pendentes e comandos que o desenvolvedor deve executar manualmente.

## Critérios mínimos de revisão

- A solução respeita as fronteiras dos módulos?
- A API valida entrada e retorna erros consistentes?
- A autorização é verificada no servidor?
- Há risco de exposição de dados privados ou segredos?
- O banco possui constraints e índices necessários?
- A mudança tem testes proporcionais ao risco?
- O contrato e a documentação continuam verdadeiros?
- A complexidade adicionada é necessária agora?
