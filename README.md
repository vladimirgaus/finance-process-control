# Finance Process Control

**Excel-based invoice verification and management reporting**

A personal demonstration project by [Vladimir Gaus](https://vladimirgaus.de/), connecting accounts-payable processes with structured data analysis and internal control concepts.

> **Publication status:** Version 1.0 workbook inspected; verified technical documentation available. The sanitized version 1.0 workbook is publicly available. Its downloaded bytes have been verified against the approved SHA-256 checksum. This repository is not a production accounting system.

## Business objective

Support the review of incoming invoices by identifying inconsistencies and potential exceptions before a human reviewer makes a decision.

## Project scope

The inspected version 1.0 workbook contains 12 suppliers, 15 purchase orders, 16 invoices, 6 exception records, 6 worksheets, 4 structured tables, 197 formula cells and 2 charts. The workbook describes the business data as fictional.

| Capability | Business purpose |
| --- | --- |
| Purchase order matching | Compare invoices with related purchasing records |
| Duplicate detection | Identify potential repeated invoices |
| Amount validation | Identify discrepancies in recorded amounts |
| VAT validation | Identify discrepancies against expected calculations |
| Payment deadline monitoring | Support timely review of open invoices |
| Management reporting | Summarize the review results |

## Conceptual workflow

```mermaid
flowchart TD
  A[Suppliers and purchase orders] --> C[Invoice review]
  B[Incoming invoices] --> C
  C --> D[Matching and validation rules]
  D --> E[Exception review]
  D --> F[Management reporting]
```

This diagram summarizes the verified logical workflow. See [Architecture](docs/architecture.md) for the actual worksheets.

## Documentation

| Document | Purpose |
| --- | --- |
| [Business requirements](docs/business-requirements.md) | Functional objectives and acceptance criteria |
| [Architecture](docs/architecture.md) | Logical workflow and system boundaries |
| [Data model](docs/data-model.md) | Implemented tables and relationships |
| [Validation rules](docs/validation-rules.md) | Implemented formula rules and exceptions |
| [User guide](docs/user-guide.md) | Proposed review workflow |
| [Acceptance test cases](tests/test-cases.md) | Ten proposed verification scenarios |
| [Test results](tests/test-results.md) | Original tests and independent reconstruction |
| [Changelog](CHANGELOG.md) | Publication history |

## Project artifacts

- [Download workbook (XLSX)](https://github.com/vladimirgaus/finance-process-control/raw/v1.0.0/workbook/Finance_Process_Control_v1.0_Public.xlsx) — version v1.0.0, published and checksum-verified (47,492 bytes)
- [Workbook metadata and checksum](workbook/README.md) — verification details
- [Sample data](sample-data/README.md) — reserved for fictional examples
- [Screenshots](assets/screenshots/README.md) — pending review and publication

## Quality assurance

The original workbook contains 10/10 passing formula-driven tests in its saved snapshot dated 2026-10-10. An independent Python reconstruction reproduced all ten expected results and all 64 cached invoice validation statuses. The additional dynamic change test T11 was reproduced in memory: changing the net amount of R0005 from EUR 780 to EUR 790 reduces the passing count to 9/10; the original inputs yield 10/10. This is not a fresh Microsoft Excel calculation or a full regression suite. The proposed additional acceptance cases have not all been executed. See [test results](tests/test-results.md).

## Privacy and limitations

Only reviewed fictional or appropriately anonymized data may be published. This educational project does not replace professional accounting software, legal or tax-compliance review, or payment authorization. No license for reuse has been granted in this repository at this stage.

## Citation

For references to this educational project, see [CITATION.cff](CITATION.cff). Please identify the version used.

Gaus, V. (2026). *Finance Process Control* (Version 1.0.0) [Computer software]. [GitHub](https://github.com/vladimirgaus/finance-process-control/tree/v1.0.0).

## Author

**Vladimir Gaus** — Business Administration Trainee | Finance & Accounting | Data Analytics

[Website](https://vladimirgaus.de/) · [GitHub profile](https://github.com/vladimirgaus) · [LinkedIn](https://www.linkedin.com/in/vladimir-gaus-7408a6177/)
