SELECT YEAR(date_column) AS year, COUNT(*) AS order_count
FROM Book
GROUP BY YEAR(date_column)
ORDER BY year;
