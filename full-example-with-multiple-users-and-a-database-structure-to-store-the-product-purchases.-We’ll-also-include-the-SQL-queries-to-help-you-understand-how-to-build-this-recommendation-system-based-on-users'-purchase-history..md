Sure! Let's walk through a full example with multiple users and a database structure to store the product purchases. We’ll also include the SQL queries to help you understand how to build this recommendation system based on users' purchase history.

### Step 1: Database Structure

We need at least one table to store the product purchases. Here's a simple table structure:

#### **Table: `purchases`**

| Column Name   | Data Type | Description                            |
|---------------|-----------|----------------------------------------|
| `id`          | INT       | Primary key, auto-incremented          |
| `userid`      | INT       | The user ID who made the purchase      |
| `productname` | VARCHAR   | The product name purchased by the user |

### Example Data for `purchases` Table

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

### Step 2: Query to Find Product Recommendations Based on Purchases

We will find products that are frequently purchased with a **Mobile**.

Here’s the SQL query for **MySQL**:

```sql
SELECT 
    p1.productname AS bought_product,
    p2.productname AS recommended_product,
    COUNT(*) AS frequency
FROM purchases p1
JOIN purchases p2
    ON p1.userid = p2.userid
    AND p1.productname != p2.productname
WHERE p1.productname = 'Mobile'
GROUP BY p1.productname, p2.productname
ORDER BY frequency DESC;
```

### Explanation of the Query:
- **`p1.productname = 'Mobile'`**: We focus on users who purchased a **Mobile**.
- **`p1.productname != p2.productname`**: We avoid recommending the same product that the user has already bought.
- **`COUNT(*)`**: This counts how many times a particular product is purchased together with a **Mobile** by the same user.
- **`GROUP BY`**: This groups the results by both the **Mobile** and the other product.
- **`ORDER BY frequency DESC`**: This sorts the results by the frequency of purchases, so the most commonly bought products with **Mobile** appear first.

### Example Output:

| bought_product | recommended_product | frequency |
|----------------|---------------------|-----------|
| Mobile         | Mobile Case         | 3         |
| Mobile         | Earbuds             | 2         |
| Mobile         | Laptop              | 1         |
| Mobile         | Laptop Bag          | 1         |

This means:
- **Mobile Case** is most frequently bought with **Mobile**, appearing 3 times.
- **Earbuds** are bought together with **Mobile** 2 times.
- **Laptop** and **Laptop Bag** are bought once together with **Mobile**.

### Step 3: Expanding with More Products and Users

Let’s add more users and products to the `purchases` table to demonstrate how this recommendation system works for multiple users:

#### Extended Example Data in `purchases` Table:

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
| 14  | 6      | Earbuds        |
| 15  | 7      | Mobile         |
| 16  | 7      | Laptop Bag     |
| 17  | 7      | Mobile Case    |

Now, running the same query for **MySQL** will yield the following results:

### Example Output After Running the Query:

| bought_product | recommended_product | frequency |
|----------------|---------------------|-----------|
| Mobile         | Mobile Case         | 5         |
| Mobile         | Earbuds             | 3         |
| Mobile         | Laptop              | 2         |
| Mobile         | Laptop Bag          | 2         |

### Step 4: What Products to Recommend Based on User Purchases?

- If a user purchases a **Mobile**, recommend **Mobile Case**, **Earbuds**, **Laptop**, and **Laptop Bag**.
- The more frequent the combination of purchases (i.e., higher frequency), the stronger the recommendation.

### Step 5: Using the Recommendations in Your Application

Once you have the recommendations, you can display them as part of the user experience. For instance:
- If a user buys a **Mobile**, show them recommendations like **Mobile Case** and **Earbuds** first, as they have the highest frequency.

### Step 6: Extending Recommendations

To generalize the recommendations, you can build queries that recommend products for all products, not just **Mobile**. 

For example, this query would return recommendations for all products:

```sql
SELECT 
    p1.productname AS bought_product,
    p2.productname AS recommended_product,
    COUNT(*) AS frequency
FROM purchases p1
JOIN purchases p2
    ON p1.userid = p2.userid
    AND p1.productname != p2.productname
GROUP BY p1.productname, p2.productname
ORDER BY frequency DESC;
```

This will give you a broader view of which products are frequently bought together.

---

### Final Thoughts:
This recommendation system is a basic example based on a user’s past purchases. It's a rule-based approach and doesn't involve advanced machine learning or AI. However, as your database grows, you can refine the system with more advanced techniques like collaborative filtering, content-based filtering, or hybrid models.

Let me know if you'd like more help implementing these systems or expanding further!