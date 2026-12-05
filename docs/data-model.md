# Implemented data model

Inspected workbook: version 1.0, saved 2026-10-10. The workbook documentation describes all business records as fictional.

| Table | Sheet | Range | Records | Main identifiers |
| --- | --- | --- | ---: | --- |
| tblLieferanten | Lieferanten | A1:F13 | 12 | Lieferanten-ID |
| tblBestellungen | Bestellungen | A1:J16 | 15 | Bestell-ID, Lieferanten-ID |
| tblRechnungen | Rechnungen | A1:R17 | 16 | Interne Rechnungs-ID, Lieferanten-ID, Rechnungsnummer, Bestell-ID |
| tblPruefprotokoll | Prüfprotokoll | A1:M7 | 6 | Protokoll-ID, Rechnungs-ID |

Supplier records include business name, industry, location, payment term in days and status. Orders include order date, net amount, VAT rate, gross amount and delivery status. Invoices include invoice and receipt dates, net amount, VAT rate and amount, gross amount, due date, processing status, payment date and validation outputs. The exception log records finding, action, owner label, status, follow-up and closure dates.

The exercise assumes one invoice fully settles one order. Partial invoices and credit notes are outside the model. Duplicate screening uses supplier ID plus invoice number. Named ranges LieferantenIDs and RechnungsIDs support dropdown validation.
