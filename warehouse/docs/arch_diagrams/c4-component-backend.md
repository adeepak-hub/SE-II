# C4 Level 3 — Components of the Warehouse API

![API components](c4-component-backend.png)

Editable source: [c4-component-backend.drawio](c4-component-backend.drawio)

```mermaid
C4Component
title Component Diagram — Warehouse API
Container(spa, "Web SPA", "Vue 3")
System_Ext(storesys, "Store Ordering System")
Container_Boundary(api, "Warehouse API") {
  Component(routes, "Routers & Controllers", "Express", "One router per feature")
  Component(auth, "Auth Middleware", "Express", "Session, roles, warehouse scope, API key")
  Component(maint, "Maintenance Services", "JS", "Company, warehouses, items, suppliers, stores, employees, routes")
  Component(orders, "Order Workflow Services", "JS", "Supplier/store orders, min/max, discounts, state machines")
  Component(tasks, "Floor & Truck Task Services", "JS", "Receive, put-away, pick, ship, load, deliver, count")
  Component(ledger, "Inventory Ledger Service", "JS", "Only writer of inventory")
  Component(docs, "Document & Report Service", "pdfkit, Nodemailer", "PO form, BOL, order book")
  Component(models, "Data Models", "Sequelize", "Models and transactions")
}
ContainerDb(db, "Warehouse Database", "MySQL 8")
System_Ext(smtp, "Email Server")
Rel(spa, routes, "JSON/HTTPS")
Rel(storesys, routes, "JSON/HTTPS")
Rel(routes, auth, "Every request")
Rel(routes, maint, "Calls")
Rel(routes, orders, "Calls")
Rel(routes, tasks, "Calls")
Rel(routes, docs, "Calls")
Rel(tasks, ledger, "Inventory changes")
Rel(tasks, orders, "Status transitions")
Rel(ledger, models, "Uses")
Rel(models, db, "SQL")
Rel(docs, smtp, "SMTP")
```

| Component | Features |
|---|---|
| Auth Middleware | 1, 7, 12 (API key) |
| Maintenance Services | 2–8 |
| Order Workflow Services | 9, 12 ([ADR-0005](../adr/0005-order-status-state-machines.md)) |
| Floor & Truck Task Services | 10, 11, 13–16, 18 |
| Inventory Ledger Service | 11, 13, 14, 16, 18 ([ADR-0004](../adr/0004-inventory-transaction-ledger.md)) |
| Document & Report Service | 9, 14, 17 ([ADR-0007](../adr/0007-server-side-pdf-documents.md)) |
