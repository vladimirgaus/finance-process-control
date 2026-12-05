# Conceptual architecture

The project is an Excel-based learning and demonstration prototype for invoice verification.

```mermaid
flowchart LR
  A[Supplier data] --> D[Invoice review]
  B[Purchase order data] --> D
  C[Invoice data] --> D
  D --> E[Validation flags]
  E --> F[Manual review]
  E --> G[Management reporting]
```

## Logical layers
1. Input: supplier master data, purchase orders and invoices.
2. Validation: matching, duplicate screening, amount and VAT checks, due-date monitoring.
3. Review: exception visibility and human assessment.
4. Reporting: aggregated indicators and visualizations.

This diagram is a logical description of the reported project scope, not a verified map of workbook tabs, formulas or automation. The original workbook must be inspected to document the implemented architecture.
