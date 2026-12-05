# Proposed acceptance test cases

These cases describe expected behavior for a future verification run. They are not a transcript of the original project tests.

| ID | Scenario | Expected result |
| --- | --- | --- |
| TC-01 | Invoice references an existing matching order | Match identified |
| TC-02 | Invoice references an unknown order | Exception identified |
| TC-03 | Repeated invoice number for the same supplier | Potential duplicate flagged |
| TC-04 | Same invoice number used by different suppliers | No duplicate solely because of the number, subject to verified rule |
| TC-05 | Recorded invoice amount matches the expected amount | No amount discrepancy |
| TC-06 | Recorded invoice amount differs from expected amount | Amount discrepancy flagged |
| TC-07 | VAT matches configured rate and rounding | No VAT discrepancy |
| TC-08 | VAT differs from expected VAT | VAT discrepancy flagged |
| TC-09 | Unpaid invoice is past due on the review date | Overdue identified |
| TC-10 | Reporting inputs change in a controlled test | Summary reconciles with the reviewed input records |

## Execution method
Document workbook version, input values, review date, actual results and evidence for each case. Confirm rounding, tolerance and due-date assumptions before execution. Mark results as pass, fail or blocked only after performing the relevant checks.
