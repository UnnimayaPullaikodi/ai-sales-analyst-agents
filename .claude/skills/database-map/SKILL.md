---
name: database-map
description: What each table in chinook.db holds and how the tables connect. Use before writing SQL.
---

- Customer: who buys. Customer.SupportRepId connects to Employee.EmployeeId.
- Invoice: one row per purchase. Connects to Customer by CustomerId.
- InvoiceLine: the items in each purchase. Connects to Invoice by InvoiceId and to Track by TrackId.
- Track: songs and videos. Connects to Album by AlbumId and to Genre by GenreId.
- Album connects to Artist by ArtistId.
