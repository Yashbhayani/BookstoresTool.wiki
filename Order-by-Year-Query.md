To count the number of orders by year from your data, you can use an SQL query that extracts the year from the date and then groups the results by that year. Assuming the date column in your `Book` table is in a standard date format, the query might look like this:

```sql
SELECT YEAR(date_column) AS year, COUNT(*) AS order_count
FROM Book
GROUP BY YEAR(date_column)
ORDER BY year;
```

Here’s a breakdown of what this query does:
- `YEAR(date_column)` extracts the year from the `date_column`.
- `COUNT(*)` counts the number of orders (or rows) for each year.
- `GROUP BY YEAR(date_column)` groups the rows by year.
- `ORDER BY year` sorts the results in ascending order by year.

If your date format isn’t standard or you need more help adjusting the query to your specific case, just let me know!