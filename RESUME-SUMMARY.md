# Resume Summary — Northstar Commerce

**Northstar Commerce | Full-Stack E-commerce Platform**  
Portfolio project · FastAPI · Next.js · React · TypeScript · PostgreSQL

- Built a multilingual, single-merchant commerce platform with a customer storefront and merchant administration workflows.
- Implemented catalog search, collections, product variants, cart operations, discounts, checkout, order history, and inventory management.
- Designed server-side checkout pricing, inventory reservation, order-item snapshots, idempotency handling, and an auditable inventory movement ledger.
- Implemented customer authentication with Argon2id password hashing, opaque server-side sessions, HttpOnly cookies, and CSRF protection.
- Added 24 interface locales, including Persian, Arabic, and Urdu with right-to-left layouts.
- Integrated optional Stripe-hosted Checkout and signed webhook handling; live payment activation requires separate provider configuration and end-to-end verification.
- Built an isolated synthetic-data demo mode with payment capture disabled.

## Technology

Python, FastAPI, SQLAlchemy, Alembic, PostgreSQL, Next.js, React, TypeScript, Docker Compose, Nginx, GitHub Actions, Vitest.

## Accurate project status

This is a portfolio MVP, not a production-certified commerce service. A public hosted demo is not yet available. Recent GitHub Actions attempts could not allocate hosted runners and ended before executing test steps; therefore, the current branch's automated checks are not claimed as passing. Email verification/recovery, individual staff identities and role-based permissions, operational monitoring, and additional production hardening remain outstanding.
