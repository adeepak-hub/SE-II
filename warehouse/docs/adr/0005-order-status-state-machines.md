# ADR-0005: Order statuses as explicit state machines

**Status:** Accepted
**Date:** 2026-12-09
**Deciders:** Amith Deepak

## Context

Supplier orders and customer orders pass through many hands (clerk, receiver, put-away worker, picker, shipping clerk, driver). Each step is allowed only in certain statuses ("Only draft orders can be changed", "Order is being picked and cannot be cancelled"). Several feature lists include "Update Order Status". If status changes are scattered across controllers, illegal jumps (e.g. `DRAFT` → `SHIPPED`) will slip in.

## Decision

Define one **transition table per order type** in `app/workflows/` and change status only through `transition(order, toStatus, user, dbTransaction)`, which rejects illegal moves with `409` and writes an `order_status_history` row (order type, id, from, to, user, time).

### Supplier order

```text
DRAFT ──submit──▶ SUBMITTED ──start receiving──▶ RECEIVING ──confirm──▶ RECEIVED
  │                  │                                                  │
  └──cancel──▶ CANCELLED ◀──cancel──┘                          accept put-away
                                                                         ▼
                                       PUT_AWAY ◀──last task── PUTTING_AWAY
```

### Customer order

```text
DRAFT ─submit─▶ SUBMITTED ─start pick─▶ PICKING ─last task─▶ PICKED ─confirm ship─▶ SHIPPED ─scan BOL─▶ LOADED ─complete stop─▶ DELIVERED
```

| From | To | Trigger | Feature |
|---|---|---|---|
| `DRAFT` | `SUBMITTED` | Submit (office or electronic order) | 12 |
| `DRAFT` | *(deleted)* | Delete draft | 12 |
| `SUBMITTED` | `CANCELLED` | Cancel with reason | 12 |
| `SUBMITTED` | `PICKING` | Picker starts | 13 |
| `PICKING` | `SUBMITTED` | Manager releases | 13 |
| `PICKING` | `PICKED` | Last pick task confirmed | 13 |
| `PICKED` | `SHIPPED` | Shipping clerk confirms, BOL created | 14 |
| `SHIPPED` | `LOADED` | BOL scanned onto truck | 15 |
| `LOADED` | `SHIPPED` | Removed from load / stop skipped | 15, 16 |
| `LOADED` | `DELIVERED` | Driver completes stop | 16 |

### Route load: `OPEN → LOADING → LOADED → DEPARTED → COMPLETED`
### Inventory count: `OPEN → IN_PROGRESS → SUBMITTED → POSTED` (or `CANCELLED` before posting)

## Consequences

### Positive
- Every allowed and blocked move can be unit-tested from the table.
- Status history supports manager questions ("when was this picked, by whom?").
- Features 9–16 share one pattern, so Cursor can implement them consistently.

### Negative / tradeoffs
- Adding a status means updating the table, the history enum, and tests.

## Alternatives considered

| Option | Why not |
|---|---|
| Free-text status updated anywhere | Illegal transitions and no history |
| State-machine library (XState) | More than we need on the server |

## Related artifacts

- Features: [9](../../features/feature-9-supplier-order-management.md) – [16](../../features/feature-16-delivery.md), [18](../../features/feature-18-inventory-counting.md)
