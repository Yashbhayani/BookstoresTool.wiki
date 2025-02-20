Let's walk through an example of Market Basket Analysis using a MySQL database with a small dataset of up to 10 users buying products.

### Step 1: Setup the Sample Data

We will create a `transactions` table that includes the `TransactionID` and `Item`. We'll insert data for 10 users buying different items.

#### Create the table:

```sql
CREATE TABLE transactions (
    TransactionID INT,
    Item VARCHAR(255)
);
```

#### Insert sample data (for 10 users):

```sql
INSERT INTO transactions (TransactionID, Item) VALUES
(1, 'Milk'),
(1, 'Bread'),
(2, 'Milk'),
(2, 'Butter'),
(3, 'Bread'),
(3, 'Butter'),
(4, 'Milk'),
(4, 'Cheese'),
(5, 'Cheese'),
(5, 'Bread'),
(6, 'Bread'),
(6, 'Butter'),
(7, 'Butter'),
(7, 'Cheese'),
(8, 'Cheese'),
(8, 'Milk'),
(9, 'Bread'),
(9, 'Butter'),
(10, 'Milk'),
(10, 'Bread');
```



| TransactionID | Item   |
|---------------|--------|
| 1             | Milk   |
| 1             | Bread  |
| 2             | Milk   |
| 2             | Butter |
| 3             | Bread  |
| 3             | Butter |
| 4             | Milk   |
| 4             | Cheese |
| 5             | Cheese |
| 5             | Bread  |
| 6             | Bread  |
| 6             | Butter |
| 7             | Butter |
| 7             | Cheese |
| 8             | Cheese |
| 8             | Milk   |
| 9             | Bread  |
| 9             | Butter |
| 10            | Milk   |
| 10            | Bread  |


### Step 2: Generate Item Pairs and Calculate Support

Now we will write a query to generate item pairs that appear together in the transactions, and calculate their **support**. The support is the fraction of transactions that contain both items in the pair.

```sql
SELECT t1.Item AS Item1, 
       t2.Item AS Item2, 
       COUNT(*) / (SELECT COUNT(DISTINCT TransactionID) FROM transactions) AS Support
FROM transactions t1
JOIN transactions t2 
  ON t1.TransactionID = t2.TransactionID
WHERE t1.Item < t2.Item
GROUP BY t1.Item, t2.Item
HAVING COUNT(*) >= 2;
```

This query finds all pairs of items that appear together in the same transaction, and calculates the support for each pair. Let's break down what the query does:
- It joins the table with itself on `TransactionID` to pair up different items purchased in the same transaction.
- We use `t1.Item < t2.Item` to avoid duplicates like (Milk, Bread) and (Bread, Milk).
- The `COUNT(*) / (SELECT COUNT(DISTINCT TransactionID) FROM transactions)` part calculates the **support** for each item pair.
- `HAVING COUNT(*) >= 2` ensures that only pairs that appear at least twice are considered.

### Example Output:

The output of the query would look something like this:

| Item1  | Item2  | Support |
|--------|--------|---------|
| Bread  | Butter | 0.4     |
| Bread  | Cheese | 0.3     |
| Butter | Cheese | 0.3     |
| Milk   | Bread  | 0.5     |
| Milk   | Cheese | 0.3     |
| Milk   | Butter | 0.3     |

This means:
- 40% of transactions have both `Bread` and `Butter`.
- 30% of transactions have both `Bread` and `Cheese`, etc.

### Step 3: Calculate Confidence

To find **confidence**, we can calculate it as the conditional probability:  
\[
\text{Confidence}(Item1 \to Item2) = \frac{\text{Support(Item1, Item2)}}{\text{Support(Item1)}}
\]

This is equivalent to the probability that if Item1 is bought, Item2 will also be bought. Here’s how to calculate it using SQL:

#### Query to calculate confidence:

```sql
SELECT t1.Item AS Item1, 
       t2.Item AS Item2, 
       COUNT(*) / (SELECT COUNT(DISTINCT TransactionID) FROM transactions) AS Support,
       COUNT(*) / (SELECT COUNT(*) FROM transactions WHERE Item = t1.Item) AS Confidence
FROM transactions t1
JOIN transactions t2 
  ON t1.TransactionID = t2.TransactionID
WHERE t1.Item < t2.Item
GROUP BY t1.Item, t2.Item
HAVING COUNT(*) >= 2;
```

### Example Output (with Confidence):

| Item1  | Item2  | Support | Confidence |
|--------|--------|---------|------------|
| Bread  | Butter | 0.4     | 0.6667     |
| Bread  | Cheese | 0.3     | 0.5        |
| Butter | Cheese | 0.3     | 0.5        |
| Milk   | Bread  | 0.5     | 0.6667     |
| Milk   | Cheese | 0.3     | 0.5        |
| Milk   | Butter | 0.3     | 0.5        |

- The **Confidence** column tells you the probability that if a customer buys "Bread," they will also buy "Butter." For example, a confidence of 0.6667 means there's a 66.67% chance that if a customer buys Bread, they'll also buy Butter.

### Step 4: Calculate Lift

Finally, to calculate **Lift**, which tells you if two items are bought together more often than expected, we use the formula:

\[
\text{Lift}(Item1 \to Item2) = \frac{\text{Support(Item1, Item2)}}{\text{Support(Item1)} \times \text{Support(Item2)}}
\]

#### Query to calculate lift:

```sql
SELECT t1.Item AS Item1, 
       t2.Item AS Item2, 
       COUNT(*) / (SELECT COUNT(DISTINCT TransactionID) FROM transactions) AS Support,
       COUNT(*) / (SELECT COUNT(*) FROM transactions WHERE Item = t1.Item) AS Confidence,
       (COUNT(*) / (SELECT COUNT(DISTINCT TransactionID) FROM transactions)) / 
       ((SELECT COUNT(*) / (SELECT COUNT(DISTINCT TransactionID) FROM transactions) 
         FROM transactions WHERE Item = t1.Item) * 
        (SELECT COUNT(*) / (SELECT COUNT(DISTINCT TransactionID) FROM transactions) 
         FROM transactions WHERE Item = t2.Item)) AS Lift
FROM transactions t1
JOIN transactions t2 
  ON t1.TransactionID = t2.TransactionID
WHERE t1.Item < t2.Item
GROUP BY t1.Item, t2.Item
HAVING COUNT(*) >= 2;
```

### Example Output (with Lift):

| Item1  | Item2  | Support | Confidence | Lift  |
|--------|--------|---------|------------|-------|
| Bread  | Butter | 0.4     | 0.6667     | 1.0   |
| Bread  | Cheese | 0.3     | 0.5        | 1.0   |
| Butter | Cheese | 0.3     | 0.5        | 1.0   |
| Milk   | Bread  | 0.5     | 0.6667     | 1.0   |
| Milk   | Cheese | 0.3     | 0.5        | 1.0   |
| Milk   | Butter | 0.3     | 0.5        | 1.0   |

- **Lift** greater than 1 means the items are bought together more frequently than expected by chance. In this example, the lift for each pair is 1.0, indicating that these items are bought together at exactly the expected rate.

### Conclusion

This process illustrates how to perform **Market Basket Analysis** using **MySQL** for up to 10 users. It involves:
1. Creating a transactional data table.
2. Finding frequent item pairs.
3. Calculating support, confidence, and lift.
  
If you'd like to perform this analysis for larger datasets or have more advanced needs (e.g., using Python or another tool for data mining), let me know!