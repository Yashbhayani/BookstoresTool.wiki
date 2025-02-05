Sure! Let's walk through a full example with multiple users and a database structure to store the product purchases. We’ll also include the SQL queries to help you understand how to build this recommendation system based on users' purchase history.

### Step 1: Database Structure

We need at least one table to store the product purchases. Here's a simple table structure:

#### **Table: `purchases`**

| Column Name   | Data Type | Description                            |
|---------------|-----------|----------------------------------------|
| `id`          | INT       | Primary key, auto-incremented          |
| `userid`      | INT       | The user ID who made the purchase      |
| `productname` | VARCHAR   | The product name purchased by the user |

Let me explain the process with an example.

### Example Table (Products):

| id  | userid | productname    |
|-----|--------|----------------|
| 1   | 1      | Mobile         |
| 2   | 1      | Mobile Case    |
| 3   | 2      | Laptop         |
| 4   | 2      | Laptop Bag     |
| 5   | 3      | Mobile         |
| 6   | 3      | Earbuds        |
| 7   | 4      | T.V            |
| 8   | 4      | Remote         |
| 9   | 5      | Mobile         |
| 10  | 5      | Mobile Case    |
| 11  | 5      | Earbuds        |
| 12  | 6      | Laptop         |
| 13  | 6      | Laptop Charging|

### Step-by-Step Process:

1. **First, filter the "Mobile" buyers** (users who bought "Mobile"):
   - **User 1** bought "Mobile" and then "Mobile Case".
   - **User 3** bought "Mobile" and then "Earbuds".
   - **User 5** bought "Mobile", then "Mobile Case", and then "Earbuds".

2. **Analyze the next product bought after "Mobile"**:
   - For **User 1**, after "Mobile", the next product is "Mobile Case".
   - For **User 3**, after "Mobile", the next product is "Earbuds".
   - For **User 5**, after "Mobile", the next products are "Mobile Case" and "Earbuds".

3. **Counting the frequencies**:
   - "Mobile Case" is the next product for **User 1** and **User 5** (2 times).
   - "Earbuds" is the next product for **User 3** and **User 5** (2 times).

### SQL Query:

```sql
SELECT next_product.productname, COUNT(*) AS frequency
FROM (
    SELECT p1.productname AS current_product, p2.productname AS next_product
    FROM products p1
    JOIN products p2 ON p1.userid = p2.userid AND p2.id = p1.id + 1
    WHERE p1.productname = 'Mobile'
) AS next_product
GROUP BY next_product.productname;
```

```sql
SELECT 
    YEAR(p1.purchase_date) AS year, 
    MONTH(p1.purchase_date) AS month, 
    next_product.productname, 
    COUNT(*) AS frequency,
    ROUND((COUNT(*) / total_mobile_buyers.total_buyers) * 100, 2) AS percentage
FROM (
    SELECT p1.userid, p1.productname AS current_product, p2.productname AS next_product, p1.purchase_date
    FROM products p1
    JOIN products p2 
        ON p1.userid = p2.userid 
        AND p2.id = p1.id + 1
    WHERE p1.productname = 'Mobile'
) AS next_product
JOIN (
    SELECT COUNT(DISTINCT userid) AS total_buyers
    FROM products
    WHERE productname = 'Mobile'
) AS total_mobile_buyers
JOIN products p1 ON p1.userid = next_product.userid
GROUP BY year, month, next_product.productname
ORDER BY year, month, frequency DESC;
```

### Explanation of the SQL:

- **Join Condition (`JOIN products p2 ON p1.userid = p2.userid AND p2.id = p1.id + 1`)**:
  - We're joining the table `products` with itself, where `p1` represents the first product (in this case, "Mobile") and `p2` represents the subsequent product.
  - The condition `p2.id = p1.id + 1` ensures that we're looking at the next product for the same user.
  
- **Filter (`WHERE p1.productname = 'Mobile'`)**:
  - We're only considering products where the user first purchased "Mobile".

- **Counting the Frequencies**:
  - After filtering the next product, we count how often each subsequent product appears using `GROUP BY next_product.productname`.

### Output:

| productname  | frequency |
|--------------|-----------|
| Mobile Case  | 2         |
| Earbuds      | 2         |

This query gives you the frequency of the next products bought by users who initially purchased "Mobile".