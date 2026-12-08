# Finance Control — Portfolio Showcase

Finance Control is a responsive financial dashboard concept built with Flask, React and Vite. This repository contains portfolio documentation and screenshots only; it intentionally excludes backend code, credentials, service integrations and deployment configuration.

## Highlights

- Authenticated dashboard flow with CSRF protection.
- Financial operations, balances, search and CSV export.
- Responsive layout for desktop and small screens.
- Isolated DEMO data designed for offline review.

## Screenshots

![Dashboard desktop](docs/screenshots/dashboard-desktop.png)

![Dashboard mobile](docs/screenshots/dashboard-mobile.png)

## Technical summary

The implementation uses Flask for the API, React/Vite for the interface, an in-memory repository for DEMO and an optional adapter boundary for external spreadsheet storage. Automated tests cover authentication, validation, idempotency, webhook verification and Apps Script behavior.

## Scope note

This showcase makes no claim about customer data, hosted deployments, uptime or usage metrics. Every value shown in the screenshots is fictional.

Leia também: [versão em português](README.pt-BR.md).
