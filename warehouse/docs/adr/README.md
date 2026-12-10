# Architecture Decision Records (ADRs)

Durable **why** decisions for the Warehouse System that affect more than one feature. Feature specs say *what*; ADRs say *why this approach*.

## Index

| ADR | Title | Status | Main features |
|---|---|---|---|
| [0001](0001-client-server-web-architecture.md) | Client–server web architecture | Accepted | All |
| [0002](0002-security-and-role-based-access.md) | Security and role-based access control | Accepted | 1, 7, 12 |
| [0003](0003-mysql-relational-database.md) | MySQL relational database with Sequelize | Accepted | All data models |
| [0004](0004-inventory-transaction-ledger.md) | Inventory balance plus transaction ledger | Accepted | 11, 13, 14, 16, 18 |
| [0005](0005-order-status-state-machines.md) | Order statuses as explicit state machines | Accepted | 9–16, 18 |
| [0006](0006-responsive-spa-for-handhelds.md) | One SPA with Office, Floor, and Truck layouts | Accepted | All screens |
| [0007](0007-server-side-pdf-documents.md) | Server-side PDF generation for documents | Accepted | 9, 14, 17 |

## Template

```markdown
# ADR-NNNN: Short title

**Status:** Proposed | Accepted | Deprecated | Superseded by ADR-XXXX
**Date:** YYYY-MM-DD
**Deciders:** …

## Context
## Decision
## Consequences
### Positive
### Negative / tradeoffs
## Alternatives considered
## Related artifacts
```

Number ADRs sequentially and never reuse a number. Link each ADR from the **Related** line of the features it affects.
