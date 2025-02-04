<html>
<body>
<!--StartFragment--><html><head></head><body><p>Here’s the query along with an example output using the provided data.</p>
<h3>Sample Data (Table: <code inline="">products</code>)</h3>

ID | UserID | ProductName
-- | -- | --
1 | 1 | Mobile
2 | 2 | Notebook
3 | 1 | Mobile Case
4 | 3 | Laptop Bag
5 | 1 | Laptop
6 | 2 | Pen
7 | 4 | Laptop Charging


<h3>Explanation:</h3>
<ol>
<li><strong>User 1</strong> bought three products in this order: Mobile (ID 1), Mobile Case (ID 3), Laptop (ID 5), so the result is: <code inline="">Mobile, Mobile Case, Laptop</code>.</li>
<li><strong>User 2</strong> bought two products: Notebook (ID 2) and Pen (ID 6), so the result is: <code inline="">Notebook, Pen</code>.</li>
<li><strong>User 3</strong> bought one product: Laptop Bag (ID 4), so the result is: <code inline="">Laptop Bag</code>.</li>
<li><strong>User 4</strong> bought one product: Laptop Charging (ID 7), so the result is: <code inline="">Laptop Charging</code>.</li>
</ol>
<p>This query groups the products by <code inline="">UserID</code>, orders them by <code inline="">ID</code>, and lists them as comma-separated values for each user.</p></body></html><!--EndFragment-->
</body>
</html>