# Guia de Desenvolvimento Assistido por IA

## Objetivo

Usar IA para acelerar análise, implementação, testes e documentação sem perder a compreensão ou o controle do sistema.

## Antes de pedir código

Inclua no pedido:

1. objetivo de negócio;
2. requisitos e critérios de aceitação;
3. módulo(s) afetados;
4. restrições arquiteturais relevantes;
5. comportamento esperado em erros e permissões;
6. testes que precisam existir.

Peça primeiro um plano quando a tarefa afetar múltiplos módulos, persistência ou segurança. Revise o plano antes de pedir a implementação completa.

## Modelo de prompt por tarefa

```text
Leia AGENTS.md e os documentos relevantes em docs/ antes de propor mudanças.

Objetivo:
[descrever o problema a resolver]

Critérios de aceitação:
- [critério verificável]
- [critério verificável]

Restrições:
- Manter o monólito modular.
- Não adicionar dependências sem justificar.
- Não alterar contratos ou migrations sem explicação.
- A autorização deve ser aplicada no backend.

Antes de implementar:
1. Resuma a abordagem.
2. Liste os arquivos que pretende alterar.
3. Identifique riscos e testes necessários.

Depois de implementar:
1. Adicione/atualize os testes.
2. Execute os testes disponíveis e reporte resultados reais.
3. Atualize documentação afetada.
4. Liste limitações e decisões pendentes.
```

## Tarefas que exigem revisão especialmente cuidadosa

- Autenticação, sessão, tokens e autorização;
- migrations e mudanças destrutivas no banco;
- consultas que usam dados privados;
- renderização de Markdown/HTML e arquivos enviados;
- operações administrativas e moderação;
- mudanças no contrato público da API;
- atualização de dependências e configuração de deploy.

## Como revisar código gerado

- Leia o código em vez de aceitar apenas a descrição.
- Confirme que as classes realmente são chamadas pelo fluxo da aplicação.
- Verifique constraints no banco e autorização, não só validações de interface.
- Execute testes, build e análise estática disponíveis.
- Peça explicação dos trade-offs se não conseguir justificar a solução.
- Não aceite mocks como substitutos de testes de integração quando a interação com o banco é central.
- Verifique se a IA inventou métodos, versões ou comportamentos de bibliotecas.

## Regra de aprendizagem

Para cada componente importante, registre em poucas linhas: problema, solução escolhida, alternativas consideradas, falhas possíveis e como testar. Se não conseguir explicar uma parte crítica, estude-a antes de expandir o uso dela.
