To get the product buying patterns or the next product bought after a particular product in MySQL, you need to write a query that looks for sequences of purchases by the same user. Specifically, you want to count the frequency of what users purchase after buying a particular product.

### Problem Breakdown:
1. **Identify consecutive purchases by the same user.** For example, what product does a user purchase after a mobile, mobile case, etc.?
2. **Count the frequency of each "next purchase" product after a given product.**

### MySQL Query:
The following query can achieve this goal by using a self-join. It joins the table with itself on `userid` and filters out products that were bought in the same session (same user), then counts the frequency of what was bought after a specific product.

```sql
SELECT 
    p1.productname AS product_bought,
    p2.productname AS next_product_bought,
    COUNT(*) AS frequency
FROM 
    Products p1
JOIN 
    Products p2 
    ON p1.userid = p2.userid 
    AND p2.id > p1.id
GROUP BY 
    p1.productname, p2.productname
ORDER BY 
    frequency DESC;
```

### Explanation:
1. **Self Join**: `JOIN Products p2 ON p1.userid = p2.userid` joins the table with itself, matching products bought by the same user.
2. **AND p2.id > p1.id**: Ensures that the second product (p2) was purchased after the first product (p1) for the same user.
3. **GROUP BY p1.productname, p2.productname**: Groups the results by the product the user bought first and the next product they bought.
4. **COUNT(*) AS frequency**: Counts the frequency of each combination (product bought → next product).
5. **ORDER BY frequency DESC**: Orders the results to show the most frequent next products.

### Example Output:

| product_bought | next_product_bought | frequency |
|----------------|---------------------|-----------|
| Mobile         | Mobile Case         | 2         |
| Mobile         | Earbuds             | 1         |
| Mobile Case    | Earbuds             | 2         |
| Laptop         | Laptop Bag          | 1         |
| Laptop         | Laptop Charging     | 1         |
| T.V            | Remote              | 1         |
| Mobile Case    | Mobile              | 1         |

### Further Considerations:
- If there are gaps in the data (for example, if the user didn’t purchase immediately after), you may need additional logic to handle those cases.
- This query assumes the products have unique `id` values that can be used to determine the order of purchases.

This query should give you a good starting point for analyzing product purchase sequences in MySQL.