# Conceptual data model

The project overview describes 12 fictional suppliers, 15 purchase orders and 16 invoices. Counts are reported project scope and have not yet been independently verified against the workbook.

| Entity | Illustrative fields | Relationship |
| --- | --- | --- |
| Supplier | Supplier ID, name | One supplier may have multiple orders and invoices. |
| Purchase order | Order ID, supplier ID, expected amount | An invoice can reference an order. |
| Invoice | Invoice number, supplier ID, order reference, invoice date, due date, net amount, VAT, gross amount | Supplier and order references support validation. |
| Review result | Invoice reference, rule ID, review status | One invoice can have multiple review results. |

Field names, cardinalities, formats and key choices are proposed for documentation. They are not verified workbook column names. A supplier-specific invoice-number key is a suggested duplicate-screening approach; actual implementation may differ.

## Data handling
Use fictional identifiers and synthetic examples. Do not publish actual supplier details, bank information, customer records or internal business data.
