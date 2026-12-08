# Finance Control — Showcase de portfólio

Dashboard financeiro responsivo construído com Flask, React e Vite. Este repositório contém somente documentação e capturas para portfólio; código de backend, credenciais, integrações e configurações de deploy ficam fora dele.

## Destaques

- Fluxo autenticado com proteção CSRF.
- Operações financeiras, saldos, pesquisa e exportação CSV.
- Layout responsivo para desktop e telas pequenas.
- Dados DEMO isolados para avaliação offline.

## Capturas

![Dashboard desktop](docs/screenshots/dashboard-desktop.png)

![Dashboard mobile](docs/screenshots/dashboard-mobile.png)

## Resumo técnico

A implementação usa Flask na API, React/Vite na interface, repositório em memória no modo DEMO e uma fronteira de adaptador opcional para armazenamento externo. Os testes automatizados cobrem autenticação, validação, idempotência, verificação de webhook e comportamento do Apps Script.

## Nota de escopo

Este showcase não declara dados de clientes, deploys, disponibilidade ou métricas de uso. Todos os valores das capturas são fictícios.
