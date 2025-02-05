Sure! Let's walk through a full example with multiple users and a database structure to store the product purchases. We’ll also include the SQL queries to help you understand how to build this recommendation system based on users' purchase history.

### Step 1: Database Structure

We need at least one table to store the product purchases. Here's a simple table structure:

#### **Table: `purchases`**

| Column Name   | Data Type | Description                            |
|---------------|-----------|----------------------------------------|
| `id`          | INT       | Primary key, auto-incremented          |
| `userid`      | INT       | The user ID who made the purchase      |
| `productname` | VARCHAR   | The product name purchased by the user |

<html>
<body>
<!--StartFragment--><html><head></head><body><p>Let me explain the process with an example.</p>
<h3>Example Table (Products):</h3>

id | userid | productname
-- | -- | --
1 | 1 | Mobile
2 | 1 | Mobile Case
3 | 2 | Laptop
4 | 2 | Laptop Bag
5 | 3 | Mobile
6 | 3 | Earbuds
7 | 4 | T.V
8 | 4 | Remote
9 | 5 | Mobile
10 | 5 | Mobile Case
11 | 5 | Earbuds
12 | 6 | Laptop
13 | 6 | Laptop Charging


<p>This query gives you the frequency of the next products bought by users who initially purchased "Mobile".</p></body></html><!--EndFragment-->
</body>
</html>