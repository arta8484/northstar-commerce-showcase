# Northstar Commerce

A multilingual, single-merchant commerce platform showcasing full-stack product engineering, customer account flows, inventory-aware checkout, and merchant operations.

> **Portfolio showcase only.** This public repository contains presentation material, not the proprietary application source. The application code is maintained separately and is not distributed here.

## Product overview

Northstar Commerce provides a customer storefront and merchant administration experience for managing a product catalog, collections, variants, customer accounts, carts, orders, discounts, and inventory.

The application is built with a **FastAPI** backend and a **Next.js / React / TypeScript** frontend, backed by **PostgreSQL**.

## Product capabilities

### Customer storefront
- Product catalog, collections, search, pagination, and product variants
- Cart operations with stock checks and variant selection
- Customer registration, sign-in, profile, and address book
- Checkout and order confirmation flows
- 24 interface locales, including Persian, Arabic, and Urdu RTL layouts

### Commerce backend
- Server-side price calculation and inventory reservation
- Order snapshots and idempotent checkout handling
- Discount codes with usage limits
- Stripe-hosted Checkout integration (requires separately configured provider credentials and webhooks)
- Customer-owned order history and private order details

### Merchant operations
- Product, collection, variant, discount, and order management
- Inventory adjustments with a movement ledger
- Dashboard metrics for inventory, orders, and revenue

## Technology

| Area | Technologies |
|---|---|
| Frontend | Next.js, React, TypeScript |
| Backend | Python, FastAPI, SQLAlchemy |
| Database | PostgreSQL, Alembic |
| Infrastructure | Docker Compose, Nginx |
| Quality | GitHub Actions, backend tests, frontend unit tests, TypeScript checks, dependency auditing |

## Project documentation

- [Engineering case study](CASE-STUDY.md)
- [Resume-ready summary](RESUME-SUMMARY.md)
- [High-level architecture](ARCHITECTURE.md)
- [Showcase content terms](LICENSE)

## High-level architecture

```mermaid
flowchart LR
  Browser[Customer / Merchant Browser] --> Web[Next.js Storefront and Admin UI]
  Web --> API[FastAPI REST API]
  API --> DB[(PostgreSQL)]
  API --> Stripe[Stripe Hosted Checkout and Webhooks]
```

This diagram is intentionally high-level and omits private deployment configuration and implementation details.

## Screenshots and walkthrough

Authentic screenshots and a short product walkthrough will be published after a clean demo session has been run and captured. No mockups are presented as evidence of implemented functionality.

| View | Status |
|---|---|
| Storefront / catalog | Screenshot pending |
| Product detail and variants | Screenshot pending |
| Cart and checkout | Screenshot pending |
| Customer account | Screenshot pending |
| Merchant dashboard | Screenshot pending |
| Responsive mobile view | Screenshot pending |
| RTL locale example | Screenshot pending |

## Demo access

**A public hosted demo is not available yet.**

The demonstration stack is designed for isolated local use with synthetic data. It is not connected to production data and does not capture live payments.

A public demo URL will be added only after separate hosting, isolation, browser verification, and release checks are complete.

## Engineering and verification status

The application repository includes backend and frontend CI workflows, PostgreSQL migration checks, Docker Compose smoke validation, and automated tests.

The latest recorded CI attempt did not execute job steps because GitHub did not allocate hosted runners. This is **not** a passing verification result. Browser and RTL release verification must also be completed before the project is presented as fully validated.

The project is not represented as production-certified. Email verification and account recovery, individual staff identities and role-based permissions, operational monitoring, and additional production hardening remain outstanding.

## Intellectual property

The application source code is proprietary and is not included in this showcase. This repository does not publish application source, credentials, private deployment configuration, or deployment secrets.

Product descriptions and high-level architecture are provided solely to support portfolio evaluation. Any permission to inspect or license the underlying software must be agreed in writing with the copyright holder.

## Contact

For a technical walkthrough or commercial discussion, contact the project owner through the GitHub profile associated with this showcase.
