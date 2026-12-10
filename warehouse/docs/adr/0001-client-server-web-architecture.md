# ADR-0001: Client–server web architecture

**Status:** Accepted
**Date:** 2026-12-09
**Deciders:** Amith Deepak (developer), reviewed against Prof. North's design guidance

## Context

The warehouse system is used in three places by five roles (slide "Function Analysis"): office staff at desktops, warehouse workers and shipping clerks on the floor with handheld scanners, and drivers in trucks at stores. All of them must see the **same live data** — an order picked on the floor must show as shipped in the office within seconds, and inventory must be correct for automatic supplier ordering. Stores also need to send orders electronically.

We needed one architecture that works on desktops, handhelds, and the public internet, that the class stack supports (OC Speckit Todo example), and that keeps business rules in one place.

## Decision

Build a **three-tier client–server web application**:

| Tier | Choice |
|---|---|
| Client | One **single-page application** (Vue 3 + Vuetify) served as static files; desktop layout for Office, handheld layout for Floor and Truck ([ADR-0006](0006-responsive-spa-for-handhelds.md)) |
| Server | One **REST API** (Node.js + Express) mounted at `/warehouse/`; all business rules, permissions, and status changes live here |
| Data | One **MySQL** database ([ADR-0003](0003-mysql-relational-database.md)) |
| Integrations | SMTP server for emailing supplier orders; store systems call `POST /warehouse/electronic-orders` with an API key |

Rules:
- The browser is never trusted: prices, owners, warehouse ids, and statuses are set by the API.
- Responses are flat JSON; errors are `{ "message": "..." }` with HTTP status codes.
- The API is stateless apart from the `sessions` table, so it can be restarted at any time.

## Consequences

### Positive
- Every role sees the same data immediately; no sync between devices.
- Business rules (min/max, discounts, put-away direction) are written and tested once on the server.
- Handhelds only need a browser, so any Android scanner with Chrome works.
- Matches the course Todo example, so the Cursor rules and test setup can be reused.

### Negative / tradeoffs
- Handhelds need Wi-Fi on the floor; trucks need cellular data at stores (Delivery Edge Cases cover temporary loss).
- A single API server is a single point of failure (accepted for v1, see [NFR](../nfr/quality-attributes.md) Availability).

## Alternatives considered

| Option | Why not |
|---|---|
| Desktop app (Java Swing, like the practice projects) | Cannot run on handheld scanners or in trucks; each PC needs installs |
| Native mobile apps + separate web office app | Two or three codebases for a class project; slower to build |
| Offline-first app with local database and sync | Conflicts on inventory would be hard to resolve; not needed for one building with Wi-Fi |
| Microservices | Too much operational overhead for one team and ~20 features |

## Related artifacts

- Features: all; especially [Feature 1](../../features/feature-1-user-auth-access-control.md) and [Feature 12](../../features/feature-12-customer-order-management.md) (electronic orders)
- Diagrams: [C4 context](../arch_diagrams/c4-context.md), [C4 container](../arch_diagrams/c4-container.md)
