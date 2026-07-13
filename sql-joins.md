# SQL Joins

SQL joins combine data from two or more tables.

## INNER JOIN

Returns only matching rows from both tables.

'''sql
SELECT customers.FirstName,invoices,CustomerId LIMIT 10;
'''

## LEFT JOIN

Returns all rows from the left table and matching rows from the right table.

'''sql
SELECT customers.FirstName,invoices.InvoiceId
FROM customers
LEFT JOIN invoices
ON customers.CustomerId
LIMIT 10;
'''
