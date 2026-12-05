# Finance Process Control

**Excel-based invoice verification and management reporting**

A personal demonstration project by [Vladimir Gaus](https://vladimirgaus.de/), connecting accounts-payable processes with structured data analysis and internal control concepts.

> **Publication status:** Documentation available. The original workbook, sample dataset and test evidence are pending review. This repository is not a production accounting system.

## Business objective

Support the review of incoming invoices by identifying inconsistencies and potential exceptions before a human reviewer makes a decision.

## Project scope

The author's project description reports 12 fictional suppliers, 15 purchase orders and 16 incoming invoices, along with a management dashboard.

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

This diagram represents the conceptual workflow, not a verified map of the implemented workbook.

## Documentation

| Document | Purpose |
| --- | --- |
| [Business requirements](docs/business-requirements.md) | Functional objectives and acceptance criteria |
| [Architecture](docs/architecture.md) | Logical workflow and system boundaries |
| [Data model](docs/data-model.md) | Conceptual entities and relationships |
| [Validation rules](docs/validation-rules.md) | Review objectives and exceptions |
| [User guide](docs/user-guide.md) | Proposed review workflow |
| [Acceptance test cases](tests/test-cases.md) | Ten proposed verification scenarios |
| [Test results](tests/test-results.md) | Reported results and current verification status |
| [Changelog](CHANGELOG.md) | Publication history |

## Project artifacts

- [Workbook](workbook/README.md) — pending review and publication
- [Sample data](sample-data/README.md) — reserved for fictional examples
- [Screenshots](assets/screenshots/README.md) — pending review and publication

## Quality assurance

The existing portfolio description reports 10 of 10 function tests passed in the original demonstration. This result has not yet been independently verified against original test evidence. The ten proposed repository acceptance cases have not yet been executed.

## Privacy and limitations

Only reviewed fictional or appropriately anonymized data may be published. This educational project does not replace professional accounting software, legal or tax-compliance review, or payment authorization. No license for reuse has been granted in this repository at this stage.

## Author

**Vladimir Gaus** — Business Administration Trainee | Finance & Accounting | Data Analytics

[Website](https://vladimirgaus.de/) · [GitHub profile](https://github.com/vladimirgaus) · [LinkedIn](https://www.linkedin.com/in/vladimir-gaus-7408a6177/)
