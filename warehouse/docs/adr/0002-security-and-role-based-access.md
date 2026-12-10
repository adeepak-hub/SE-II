# ADR-0002: Security and role-based access control

**Status:** Accepted
**Date:** 2026-12-09
**Deciders:** Amith Deepak

## Context

Unlike the Todo example, data is not owned by one user. It is owned by the **company** and used by **roles** in a **warehouse**. A driver must not change prices; a worker must not edit employees; a clerk in one warehouse must not change another warehouse's orders. Stores also post orders to the API without a user account. The slides say: "Different roles should have different access permissions" and "Use menus to enable access control."

## Decision

Use **layered security enforced in the API**, with the UI only hiding what a role cannot use.

| Layer | Rule |
|---|---|
| Authentication | Email + password (bcrypt, cost 12). Sign in returns a signed JWT that is also stored in the `sessions` table; every request checks the row exists and is unexpired (revocable). 12-hour expiry. Lockout after 5 failures in 15 minutes. |
| Roles | Five fixed roles: `MANAGER`, `INVENTORY_CLERK`, `WAREHOUSE_WORKER`, `SHIPPING_CLERK`, `DRIVER`. Each route declares allowed roles with `requireRole(...)`. Disallowed role → **`403`**. |
| Warehouse scope | Operational rows carry `warehouseId`; queries add `warehouseId = req.user.warehouseId` (managers may choose). A record in another warehouse → **`404`** (do not reveal it exists). |
| Assignment scope | Tasks held by a worker (put-away, picking) and loads/stops held by a driver can only be confirmed by that user or a manager (`403`). |
| Store API keys | Electronic orders use `X-Api-Key`; only a bcrypt hash is stored; the key maps to exactly one customer; rate limit 60 requests/minute/key. |
| Server-set values | Prices, costs, discounts, owners, statuses, and timestamps are computed by the server; client values are ignored. |
| Transport | HTTPS in production; CORS allows only the SPA origin. |
| Secrets | `.env` only (DB password, JWT secret, SMTP); never committed. |

Status codes: `401` not signed in / expired, `403` signed in but role not allowed, `404` missing or out of scope, `409` business-rule conflict.

## Consequences

### Positive
- One middleware chain protects every route the same way; easy to test (`SC-001` in Feature 1).
- Revocable sessions let a manager lock out a departed employee immediately (Feature 7).
- Warehouse scoping is ready for a second warehouse without code changes.

### Negative / tradeoffs
- A DB lookup per request for the session (acceptable at classroom scale).
- Five fixed roles are coarse; a custom permission editor is out of scope.

## Alternatives considered

| Option | Why not |
|---|---|
| Stateless JWT only | Cannot revoke on sign out or deactivation |
| Per-user ownership like Todo (404 for everything) | Data is shared by roles, so `403` is the honest answer for role checks |
| Permission table per user | More flexible but more UI and testing than v1 needs |
| OAuth / SSO | No identity provider at the business |

## Related artifacts

- Features: [1](../../features/feature-1-user-auth-access-control.md), [7](../../features/feature-7-warehouse-worker-management.md), [12](../../features/feature-12-customer-order-management.md)
- NFR: Security row in [quality-attributes.md](../nfr/quality-attributes.md)
