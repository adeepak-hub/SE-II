# ADR-0007: Server-side PDF generation for business documents

**Status:** Accepted
**Date:** 2026-12-09
**Deciders:** Amith Deepak

## Context

Three features produce paper documents that must match the business forms: the **Supplier Order Form** (Feature 9, also emailed), the **Bill of Lading** (Feature 14, signed by the store), and the **Order Book** (Feature 17). Browser printing gives different results on each device and cannot be emailed from the server.

## Decision

Generate PDFs **in the API** with `pdfkit`, one template module per document in `app/documents/`:

- Endpoints return `application/pdf` (`/form.pdf`, `/bol.pdf`, `/order-book.pdf`).
- Templates read the company header from Feature 2 at print time.
- BOLs include a Code 128 barcode of the BOL number for truck loading (Feature 15).
- The same PDF buffer is attached to supplier-order emails (Nodemailer + SMTP).
- Large order books (> 200 pages) are generated in the background (Feature 17 edge case).

## Consequences

### Positive
- Identical output everywhere; documents can be emailed and archived.
- Easy to test: generate a PDF and assert the extracted text contains required fields.

### Negative / tradeoffs
- Layout code is manual (coordinates), slower to change than HTML.

## Alternatives considered

| Option | Why not |
|---|---|
| Browser `window.print()` | Inconsistent output; cannot email |
| Headless Chrome (Puppeteer) | Heavy dependency on the server |
| Third-party PDF service | Cost and sending store data outside |

## Related artifacts

- Features: [9](../../features/feature-9-supplier-order-management.md), [14](../../features/feature-14-shipping.md), [17](../../features/feature-17-order-book-reports.md)
