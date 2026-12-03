# High-Level Architecture

```mermaid
flowchart LR
  Customer[Customer Browser] --> Web[Next.js Storefront]
  Merchant[Merchant Browser] --> Admin[Merchant UI]
  Web --> API[FastAPI Commerce API]
  Admin --> API
  API --> DB[(PostgreSQL)]
  API --> Stripe[Stripe Hosted Checkout]
  Stripe -->|Signed webhook| API
```

## Responsibility boundaries

| Component | Responsibility |
|---|---|
| Next.js storefront | Customer-facing pages, locale selection, cart and checkout interaction |
| Merchant UI | Catalog, collection, discount, order, inventory and dashboard workflows |
| FastAPI API | Authentication, authorization checks, pricing, checkout, inventory, order state and webhook handling |
| PostgreSQL | Durable commerce records, sessions, inventory, order snapshots and migration-managed schema |
| Nginx edge proxy | Reverse proxy and baseline endpoint-specific rate limits |
| Stripe | Optional hosted payment page and signed payment event delivery |

## Important design properties

- The API is the authority for product prices, discount application, inventory reservation and order state.
- Order items store snapshots so later catalog edits do not rewrite historical order details.
- Checkout uses idempotency keys and transactional database operations to reduce duplicate orders and inventory inconsistencies.
- Customer sessions are opaque server-side records delivered through HttpOnly cookies.
- The demo uses a separate database and credentials, synthetic data, and disabled payment capture.

This diagram is intentionally high-level. It excludes private deployment configuration, secrets, internal network details, and implementation source.
