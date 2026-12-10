# ADR-0003: MySQL relational database with Sequelize

**Status:** Accepted
**Date:** 2026-12-09
**Deciders:** Amith Deepak

## Context

The warehouse data is highly relational: items belong to departments and suppliers, locations belong to warehouses, orders have lines, lines have pick and put-away tasks, and inventory links items to locations. Many rules must never be broken (unique SKU and UPC, one item per location, no negative stock). The class environment provides MySQL through XAMPP.

## Decision

Use **MySQL 8** with **Sequelize 6** in the Node API.

- Normalized tables with foreign keys for every relationship listed in the feature **Initial Data Model** sections.
- **Database constraints back the business rules**: unique indexes (`sku`, `itemUpc`, `caseUpc`, location `code` per warehouse, `poNumber`, `orderNumber`, `bolNumber`), `CHECK (quantity >= 0)` on `inventory`, and `ON DELETE RESTRICT` for anything with history.
- Money as `DECIMAL(10,2)`; quantities as `INTEGER`; statuses as `ENUM`.
- Multi-row changes (put-away confirm, pick confirm, count post, order submit) run in **one database transaction**.
- Separate databases for development (`warehouse-db`) and tests (`warehouse-db-test`).
- Seed script loads company, departments, a warehouse with aisles B and C, sample items from the Inventory spreadsheet, the Arizona supplier, and one user per role.

## Consequences

### Positive
- Constraints catch bugs even if a service forgets a check.
- Transactions keep inventory and orders consistent under concurrent handheld use.
- Reporting (order book, recalculated min/max from shipments) is simple SQL.

### Negative / tradeoffs
- Schema changes need migrations once real data exists (use Sequelize migrations from Feature 1 on).
- Row locking on hot inventory rows may slow very busy picking (acceptable at our scale).

## Alternatives considered

| Option | Why not |
|---|---|
| MongoDB | Weak multi-document transactions for inventory + order updates; relations are central |
| SQLite | Poor concurrency for many handhelds writing at once |
| PostgreSQL | Equally good, but MySQL is the class standard (XAMPP) |
| Raw SQL without ORM | More boilerplate; Sequelize matches the Todo example |

## Related artifacts

- Features: all **Initial Data Model** sections; [Feature 11](../../features/feature-11-put-away.md) inventory tables
- [ADR-0004 Inventory ledger](0004-inventory-transaction-ledger.md)
