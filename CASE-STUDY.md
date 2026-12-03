# Northstar Commerce — Engineering Case Study

## Overview

Northstar Commerce is a multilingual, single-merchant commerce platform built as a full-stack portfolio project. It combines a customer storefront, commerce API, inventory-aware checkout, and merchant operations in one cohesive application.

The public showcase documents the product and engineering approach. The application implementation remains in a separate private repository and is not distributed here.

## Product scope

- Product catalog, collections, search, pagination, and product variants
- Cart management with stock checks and variant selection
- Customer registration, sign-in, profile, addresses, and order history
- Checkout, order confirmation, discount codes, and order lookup
- Merchant tools for products, collections, discounts, orders, and inventory
- Dashboard metrics for inventory, orders, and revenue
- 24 interface locales, including Persian, Arabic, and Urdu RTL layouts

## Architecture

- **Web:** Next.js, React, and TypeScript
- **API:** Python and FastAPI
- **Persistence:** PostgreSQL, SQLAlchemy, and Alembic migrations
- **Edge / local orchestration:** Nginx and Docker Compose
- **Payments:** Optional Stripe-hosted Checkout integration, requiring separately configured provider credentials and verified webhooks

The browser communicates with the Next.js application. The web application calls the FastAPI API, which owns business rules and persists commerce state in PostgreSQL. Payment state is intended to be confirmed through signed provider webhooks rather than trusting browser redirects.

See [Architecture](ARCHITECTURE.md) for the high-level system view.

## Engineering decisions

### Server-owned commerce rules

Prices and discounts are calculated by the backend. Checkout reserves inventory in the database, stores order-item snapshots, and uses an idempotency key to reduce duplicate order creation. Inventory changes are recorded so manual adjustments and order-related movements can be inspected.

### Customer session handling

The application uses opaque server-side customer sessions rather than putting customer identity and authorization claims in a browser-readable token. Passwords are hashed, session cookies are HttpOnly, and state-changing customer actions use CSRF protection.

### Localization

The interface includes 24 locales. The selected language is persisted in a cookie and applied during the initial server response as well as client-side navigation. Persian, Arabic, and Urdu use right-to-left layout. Merchant-entered product and collection content can have language-specific fields, with documented fallbacks when a translation is missing.

### Demo isolation

The interactive demo is opt-in and uses synthetic catalog and customer data. It is designed to run with a separate database, volume, deployment, and credentials. Payment capture is disabled in demo mode. A public hosted demo is not currently available.

## Verification status

Backend and frontend GitHub Actions workflows are defined for automated checks. The latest recorded workflow attempts could not allocate GitHub-hosted runners and ended before any job step executed. This is not a passing build or test result.

A Docker-free verification script is available in the private development workflow for SQLite-backed backend tests, frontend unit tests, TypeScript checking, a Next.js production build, and dependency audits. PostgreSQL migration checks, Compose/container validation, and browser/mobile/RTL walkthroughs remain separate release checks.

## Known limitations and next steps

This is a portfolio MVP, not a production-certified commerce service. Before handling real customers or live payments, the project still requires verified email delivery and account recovery, individual staff identities and role-based permissions, operational monitoring and alerting, backup/restore rehearsal, complete privacy/retention processes, and end-to-end payment-provider verification.

## Evaluation

This showcase is intended to demonstrate product thinking, full-stack architecture, API and data modeling, inventory-aware workflows, localization, and security-conscious engineering decisions. The public repository contains presentation material only; it does not contain the proprietary application source.
