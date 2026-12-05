# Business requirements

## Purpose
Demonstrate how Excel can support structured accounts-payable review using fictional suppliers, purchase orders and invoices. The tool supports a reviewer; it does not authorize payments or replace an accounting system.

## Functional requirements

| ID | Requirement | Acceptance criterion |
| --- | --- | --- |
| FR-01 | Capture invoice information | Invoice records can be identified and reviewed against relevant master data. |
| FR-02 | Match purchase orders | A matching order can be identified; missing or inconsistent references are flagged for review. |
| FR-03 | Detect duplicate invoices | Potential duplicates are flagged rather than silently removed. |
| FR-04 | Check invoice amounts | Differences between expected and recorded amounts can be identified. |
| FR-05 | Check VAT | Differences from the configured expected VAT calculation can be identified. |
| FR-06 | Monitor payment deadlines | Upcoming and overdue due dates can be distinguished. |
| FR-07 | Provide management reporting | Review results can be summarized using relevant indicators. |

## Non-functional requirements
- Use fictional or appropriately anonymized data only.
- Make assumptions and calculation rules explicit.
- Retain traceability between input data and review results.
- Avoid representing review flags as automatic legal or payment approvals.

These are documented requirements for the portfolio demonstration. Exact implementation and acceptance results will be verified against the workbook before release.
