# Implemented validation rules

Source: formulas inspected in the version 1.0 workbook, especially Rechnungen columns J, K and N:Q.

| Rule | Implemented behavior |
| --- | --- |
| Gross amount (J) | Net amount plus recorded VAT, rounded to two decimals |
| Due date (K) | Invoice date plus supplier payment term, using XLOOKUP |
| Duplicate check (N) | COUNTIFS on supplier ID and invoice number; more than one match returns DUBLETTE |
| Order check (O) | Ordered checks for missing input, missing order, wrong supplier, inactive supplier, not delivered, net amount difference greater than EUR 0.01, multiple invoices referencing the order |
| Due-date status (P) | Payment date takes priority; otherwise missing due date, overdue, due today or open, based on TODAY |
| Overall status (Q) | First non-OK duplicate or order result; then missing required inputs, VAT mismatch (two-decimal rounding), inconsistent payment status/date; otherwise OK |

The order sheet checks whether the supplier is active. The exception log retrieves invoice number and overall status and calculates follow-up status using TODAY.

## Boundaries
The overall status reports the first applicable exception, not every possible exception. The VAT calculation checks arithmetic using the entered rate, not whether the rate is legally correct. The simplified due-date calculation does not account for all contractual or legal rules. A payment date drives due status even if processing status is inconsistent; the overall check separately flags that inconsistency. The model is not a payment authorization system.
