---
name: revenue-rules
description: How to calculate sales and revenue in chinook.db. Use for any question about sales, revenue or money.
---

- Revenue means the sum of Invoice.Total.
- Never add up Invoice.Total after joining InvoiceLine. It counts invoices more than once.
- For sales by genre, artist or track, use InvoiceLine.UnitPrice * InvoiceLine.Quantity.
- Use Invoice.BillingCountry for sales by country.
- Round money to 2 decimal places.
