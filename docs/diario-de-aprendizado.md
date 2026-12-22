# Diário de aprendizado

Uma entrada por issue: o que foi feito, os conceitos envolvidos e como eu explicaria isso numa entrevista, com minhas palavras.

## Issue #1 — Repositório e README do problema
- **O que foi feito:** criação do repositório local com Git, README contando o problema e os achados da descoberta, `.gitignore` e a pasta `docs/` com decisões, diário e preparação para entrevista.
- **Conceitos:** Git (repositório, commit, branch `main`), GitHub como vitrine de portfólio, README como documentação de produto, `.gitignore` para não versionar dependências e segredos.
- **Como eu explico:** "Antes de codar, mapeei o processo real com seis perguntas de descoberta. O README registra o problema e as decisões que esse mapeamento gerou — por exemplo, agenda por turno e fila em vez de horários fixos. Comecei pela documentação porque o projeto é também meu portfólio para a primeira oportunidade na área."

## Issue #2 — Estrutura do monorepo (`apps/web` e `apps/api`)
- **O que foi feito:** frontend criado com Vite (template React + TypeScript), backend criado com a CLI do NestJS, `package.json` na raiz com npm workspaces coordenando os dois apps, lint (oxlint) e formatação (Prettier) configurados, builds e teste inicial passando.
- **Conceitos:** monorepo (um repositório, dois projetos), npm workspaces (dependências e scripts compartilhados a partir da raiz), Vite como servidor de desenvolvimento e empacotador do front, estrutura modular do NestJS (módulo, controller, service), lint como revisão automática de qualidade e `package-lock.json` travando as versões exatas instaladas.
- **Como eu explico:** "Organizei o projeto como monorepo simples: `apps/web` e `apps/api` no mesmo repositório, coordenados por npm workspaces. Front e back evoluem juntos, compartilham a mesma linguagem e eu não precisei de ferramenta extra de monorepo — se um dia a complexidade pedir, migro. Cada app tem build e lint próprios, e a raiz roda tudo com um comando só."
