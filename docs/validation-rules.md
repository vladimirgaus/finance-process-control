# Validation rules

The following conceptual rules reflect the project description and define review objectives. Exact Excel formulas, tolerances, rounding and exceptions remain to be verified.

| Rule | Review objective | Expected exception |
| --- | --- | --- |
| VR-01 | Match the invoice reference to a purchase order | Missing or inconsistent order reference |
| VR-02 | Screen for potential duplicate invoice numbers within the relevant supplier context | Potential duplicate |
| VR-03 | Compare recorded amounts with the expected amounts | Amount discrepancy |
| VR-04 | Compare recorded VAT with expected VAT using the applicable configured rate and rounding | VAT discrepancy |
| VR-05 | Assess due dates against an explicit review date | Due soon or overdue |

## Limitations
A review flag indicates a need for assessment, not proof of fraud or an accounting error. Partial deliveries, credit notes, discounts, rounding, different VAT treatments and payment terms may require additional rules. This demonstration is not a tax-compliance or automated payment-approval system.
