# ADR-0006: One responsive SPA with Office, Floor, and Truck layouts

**Status:** Accepted
**Date:** 2026-12-09
**Deciders:** Amith Deepak

## Context

The menus slides group functions by **where** they happen: Office (desktop, many fields, tables), Warehouse Floor (handheld scanner, gloves, one task at a time), and Truck (phone or handheld at a store). Floor users scan barcodes all day; typing must be minimal.

## Decision

Build **one Vue 3 + Vuetify SPA** with three layouts chosen by the menu (not by screen size alone):

| Layout | Used by | Design rules |
|---|---|---|
| **Office** | Manager, Inventory Clerk | App bar + navigation drawer (Company, Warehouse, Items, Suppliers, Stores); data tables, dialogs, 1280 px desktop target |
| **Floor** | Warehouse Worker, Shipping Clerk | Full-screen single-task pages for a 360–400 px handheld; big text ("GO TO C-N-15-2"); one auto-focused scan field; buttons ≥ 48 px |
| **Truck** | Driver | Same handheld rules; stop cards; works with intermittent signal (retry unsent saves) |

- **Barcode scanners act as keyboards** ("keyboard wedge"): they type the code and press Enter, so scan fields are normal text inputs that submit on Enter. No device SDK is needed.
- After sign in the user lands on their **default menu** (Feature 1); the Home page shows only menus the role may open.
- Shared components: `ScanField`, `QtyField`, `StatusChip`, `ConfirmDialog`.

## Consequences

### Positive
- One codebase, one deployment, shared services and tests.
- Any Android handheld with Chrome can be used.
- Screen Requirements in each feature map directly to a layout.

### Negative / tradeoffs
- No offline mode; floor Wi-Fi is required.
- Camera scanning on phones is out of scope (hardware scanner or typing).

## Alternatives considered

| Option | Why not |
|---|---|
| Separate mobile app | Second codebase and app-store deployment |
| Responsive by width only | An office user on a small laptop would get scanner screens |
| Vendor scanner SDK | Locks us to one device brand |

## Related artifacts

- UI: [docs/ui](../ui/README.md) (screen hierarchy and every screen)
- Features: all **Screen Requirements** sections
