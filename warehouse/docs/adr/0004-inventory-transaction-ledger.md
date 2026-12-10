# ADR-0004: Inventory as a balance plus an append-only transaction ledger

**Status:** Accepted
**Date:** 2026-12-09
**Deciders:** Amith Deepak

## Context

Inventory changes in five features: put-away (11), picking (13), shipping returns (14), delivery returns (16), and counting (18). The manager wants to know *why* a quantity changed (slides: out-of-stock and delivery-difference reports). If each feature updates `quantity` its own way, numbers drift and nobody can explain them.

## Decision

1. Keep a current **balance** table `inventory (itemId, locationId, quantity)` for fast reads.
2. Record every change in an **append-only** `inventory_transactions` table (`type` = `PUTAWAY`, `PICK`, `ADJUST`, `COUNT`, `MOVE`; signed `quantityChange`; reference to the order/count; user; reason).
3. All changes go through **one service function** `inventoryService.apply(change, dbTransaction)` that locks the balance row, checks it stays ≥ 0, updates it, and inserts the ledger row in the same DB transaction. Controllers never update `inventory` directly.
4. Ledger rows are never updated or deleted; mistakes are fixed with a new `ADJUST` row.

**Invariant (tested):** for every (item, location), `inventory.quantity = Σ inventory_transactions.quantityChange`.

## Consequences

### Positive
- Every quantity can be explained; reports read the ledger.
- One place to test concurrency and the no-negative rule.
- Counting (Feature 18) can adjust a snapshot by later transactions.

### Negative / tradeoffs
- The ledger grows forever (archive after 2 years — out of scope).
- Every inventory write is two inserts/updates.

## Alternatives considered

| Option | Why not |
|---|---|
| Balance only | No audit trail; cannot explain differences |
| Ledger only (sum on read) | Slow lookups on handhelds as history grows |
| Database triggers | Harder to test and to see in code reviews |

## Related artifacts

- Features: [11](../../features/feature-11-put-away.md), [13](../../features/feature-13-picking.md), [14](../../features/feature-14-shipping.md), [16](../../features/feature-16-delivery.md), [18](../../features/feature-18-inventory-counting.md)
- NFR: Data integrity row
