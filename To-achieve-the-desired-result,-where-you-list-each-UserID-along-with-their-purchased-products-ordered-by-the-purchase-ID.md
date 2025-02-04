Here’s the query along with an example output using the provided data.

### Sample Data (Table: `products`)

| ID | UserID | ProductName      |
|----|--------|------------------|
| 1  | 1      | Mobile           |
| 2  | 2      | Notebook         |
| 3  | 1      | Mobile Case      |
| 4  | 3      | Laptop Bag       |
| 5  | 1      | Laptop           |
| 6  | 2      | Pen              |
| 7  | 4      | Laptop Charging  |

### SQL Query:

```sql
SELECT 
    UserID, 
    GROUP_CONCAT(ProductName ORDER BY ID ASC) AS ProductBuy
FROM 
    products
GROUP BY 
    UserID
ORDER BY 
    UserID;
```

### Result:

| UserID | ProductBuy                             |
|--------|----------------------------------------|
| 1      | Mobile,Mobile Case,Laptop              |
| 2      | Notebook,Pen                           |
| 3      | Laptop Bag                             |
| 4      | Laptop Charging                        |

### Explanation:
1. **User 1** bought three products in this order: Mobile (ID 1), Mobile Case (ID 3), Laptop (ID 5), so the result is: `Mobile, Mobile Case, Laptop`.
2. **User 2** bought two products: Notebook (ID 2) and Pen (ID 6), so the result is: `Notebook, Pen`.
3. **User 3** bought one product: Laptop Bag (ID 4), so the result is: `Laptop Bag`.
4. **User 4** bought one product: Laptop Charging (ID 7), so the result is: `Laptop Charging`.

This query groups the products by `UserID`, orders them by `ID`, and lists them as comma-separated values for each user.