Grouping is used to group rows with similar values.It uses the 'GROUP BY' clauses.

## Example

'''sql
SELECT Country, COUNT(\*)
FROM customers
GROUP BY Country;
'''
