# Test results and verification

Workbook version 1.0; saved snapshot 2026-10-10. Review performed 2026-12-05.

The Documentation sheet (Dokumentation A16:F25) contains ten formula-driven tests. All ten saved actual values match their expected values and all saved results are BESTANDEN. An independent Python reconstruction of the relevant invoice rules using the original input data and the saved review date reproduced all ten expected values and all 64 cached invoice validation statuses (16 invoices x four status fields).

| ID | Invoice | Field | Expected and independently reproduced result |
| --- | --- | --- | --- |
| T01 | R0001 | Duplicate | DUBLETTE |
| T02 | R0016 | Duplicate | DUBLETTE |
| T03 | R0011 | Order match | BETRAGSABWEICHUNG |
| T04 | R0012 | Overall | PRÜFEN: UMSATZSTEUER |
| T05 | R0013 | Order match | NICHT GELIEFERT |
| T06 | R0014 | Order match | LIEFERANT NICHT AKTIV |
| T07 | R0015 | Order match | NICHT GELIEFERT |
| T08 | R0002 | Overall | OK |
| T09 | R0002 | Due status | BEZAHLT |
| T10 | R0005 | Overall | OK |

## Dynamic change test T11

The workbook documents a temporary change to R0005 net amount from EUR 780 to EUR 790, causing the test count to fall to 9/10, then restoration to 10/10. Independent in-memory simulation reproduced the order amount discrepancy and 9/10 result; unchanged original inputs reproduced 10/10.

## Dashboard checks

Saved snapshot: 16 invoices, 9 without exception, 7 with exception, 2 paid, 6 overdue, 8 open/not yet due, 6 open review records and EUR 5,117.00 in approved unpaid gross amounts. The invoice statuses and approved unpaid sum were independently reproduced. TODAY-dependent values are snapshot-specific.

## Limitations

This is a static workbook inspection and independent reconstruction of relevant formulas, not a fresh Microsoft Excel calculation or full regression suite. The additional proposed acceptance cases in [test-cases.md](test-cases.md) have not all been executed. The original workbook remains unpublished. The sanitized version 1.0 publication copy is available in the [workbook directory](../workbook/README.md); the downloaded file matches the approved SHA-256 checksum. It retains ten passing saved test results. T11 was not rerun in the publication copy.
