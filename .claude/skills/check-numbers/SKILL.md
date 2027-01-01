---
name: check-numbers
description: How to check numbers from chinook.db a second way. Use when checking a query or its result.
---

- Calculate the total a different way from the first query.
- Total sales can be checked two ways: the sum of Invoice.Total, and the sum of InvoiceLine.UnitPrice * InvoiceLine.Quantity. They should match.
- Check that the parts add up to the total.
- Look for joins that count the same invoice more than once.
