# Database Keys

## Primary Key

A primary key is a column that uniquely identifies each rowin a table.

Example:

- CustomerId (customers table)
- InvoiceId (invoices table)

## Foreign Key

A foreign is a column that links one table to another.

Examples:

- CustomerId in the invoices table references CustomerId in the customers table.
- TrackId in the invoice-items table references TrackId in the track table.
- AlbumId in the tracks table references AlbumId in the albums table.
