# ADR-0005 — Monorepo com Deploys Separados

- **Status:** Aceito como direção inicial
- **Data:** 2026-12-10

## Contexto

Uma pessoa vai desenvolver e manter o frontend, a API e a documentação. O sistema precisa permitir deploy independente das partes sem exigir vários repositórios desde o início.

## Decisão

Manter web, API, infraestrutura local e documentação em um único repositório. O frontend e a API terão processos de build e deploy separados.

## Estrutura proposta

```text
repo/
├── apps/
│   ├── web/
│   └── api/
├── docs/
├── infra/
├── AGENTS.md
└── README.md
```

## Consequências positivas

- Uma única fonte de verdade para documentação e código;
- mudanças coordenadas de frontend/API podem ser revisadas juntas;
- menor custo de gestão para uma pessoa;
- deploys continuam independentes.

## Consequências negativas

- Pipeline e dependências precisam reconhecer subprojetos distintos;
- permissões e releases não são independentes no nível do repositório;
- o monorepo pode exigir automação de build seletivo quando crescer.
