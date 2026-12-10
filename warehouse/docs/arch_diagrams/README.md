# Architecture diagrams (C4)

C4 model views of the Warehouse System. Each view has three forms:

* **PNG**: the image shown on each page
* **`.drawio`**: editable source; open it in [diagrams.net / draw.io](https://app.diagrams.net) (File → Open)
* **Mermaid**: text source in each page (renders in GitHub and in Cursor's Mermaid preview)

| File | C4 level | Shows | draw.io |
|---|---|---|---|
| [c4-context.md](c4-context.md) | 1 — System context | People and outside systems around the Warehouse System | [c4-context.drawio](c4-context.drawio) |
| [c4-container.md](c4-container.md) | 2 — Containers | Web SPA, Warehouse API, MySQL database | [c4-container.drawio](c4-container.drawio) |
| [c4-component-backend.md](c4-component-backend.md) | 3 — Components | Layers and services inside the API | [c4-component-backend.drawio](c4-component-backend.drawio) |
| [c4-deployment.md](c4-deployment.md) | Deployment | Office PC, handhelds, warehouse server | [c4-deployment.drawio](c4-deployment.drawio) |

**Color key:** dark blue = person · blue = our system / container · light blue = component · grey = external system or person.

**Related:** [ADR-0001 Client–server web architecture](../adr/0001-client-server-web-architecture.md) · [ADR-0006 Responsive SPA](../adr/0006-responsive-spa-for-handhelds.md)
