# Warehouse System — OC Speckit Specs (Design Final)

Spec-Driven Development package for **David's Wholesale**, a wholesaler that buys from suppliers, stores stock in its warehouse, and delivers to stores on truck routes. Written in OC Speckit format following the course POS and Todo examples.

## What is here

| Path | Contents |
|---|---|
| [features/](features/README.md) | **18 feature specs** — entity maintenance (company, warehouses & locations, items, suppliers, customers, workers, routes) and warehouse operations (supplier orders, receiving, put-away, customer orders, picking, shipping, loading, delivery, order book, inventory counting) |
| [docs/adr/](docs/adr/README.md) | Architecture Decision Records 0001–0007 |
| [docs/nfr/](docs/nfr/quality-attributes.md) | Non-functional requirements (quality attributes) |
| [docs/ui/](docs/ui/README.md) | Screen hierarchy, screen flow, and an image of every screen, linked from each feature |
| [docs/arch_diagrams/](docs/arch_diagrams/README.md) | C4 diagram set — context, container, component, deployment (PNG, draw.io, Mermaid) |

## Every feature file contains

Header · User Stories · Functional Requirements · Assumptions · Edge Cases · Success Criteria · Key Entities · Initial Data Model · Gherkin Acceptance Criteria (good **and** bad scenarios) · Data Ownership & Isolation · API Requirements · Screen Requirements · Definition of Done · Out of Scope

## Changes from the draft (PR #2 review)

| Review comment | Change |
|---|---|
| "There should be about 20 entity maintenance features and warehouse operational features" | Grew from 3 to **18 features** using the course *Warehouse Feature Specs and User Stories* list; the draft's inventory, location, and receiving specs were folded into Features 3, 4, 9, 10, and 11 |
| "The features you do generally follow the spec format" | All features now use the full OC Speckit format (POS/Todo examples): Feature ID, branch pattern, US-N.x stories, FR-00N, SC-00N, data model tables |
| "There should be AC that cover both good and bad scenarios for testing" | Every user story has Gherkin scenarios for the happy path **and** validation, permission, and conflict failures with exact messages and status codes |

## Stack (from the ADRs)

Vue 3 + Vuetify SPA (Office desktop layout, Floor/Truck handheld layout) → Node.js/Express REST API at `/warehouse/` → MySQL 8 via Sequelize. Roles: Manager, Inventory Clerk, Warehouse Worker, Shipping Clerk, Driver.
