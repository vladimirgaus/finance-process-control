# Workbook architecture

Source: original Finance Process Control version 1.0 demonstration workbook, saved 2026-10-10, inspected 2026-12-05.

| Sheet | Purpose | Data rows | Formula cells |
| --- | --- | ---: | ---: |
| Dashboard | KPIs and two charts | — | 17 |
| Rechnungen | Invoice validation | 16 | 96 |
| Bestellungen | Purchase orders | 15 | 45 |
| Lieferanten | Supplier master data | 12 | 0 |
| Prüfprotokoll | Manual exception tracking | 6 | 18 |
| Dokumentation | Project notes and tests | 10 regular + 1 change test | 21 |
| Total | | | 197 |

```mermaid
flowchart LR
  A[Lieferanten] --> B[Bestellungen]
  A --> C[Rechnungen]
  B --> C
  C --> D[Prüfprotokoll]
  C --> E[Dashboard]
  D --> E
  C --> F[Dokumentation: tests]
```

Four structured tables and named ranges support lookup and data validation. The workbook uses XLOOKUP, IF, COUNTIF, COUNTIFS, SUMIFS, ROUND and TODAY, among other functions. The exception log is manually editable and is not an immutable audit trail. No ERP integration or automatic payment execution is implemented.
