<html>
<body>
<!--StartFragment--><html><head></head><body><p>To retrieve the <strong>User ID</strong> along with the list of <strong>Products</strong> purchased by each user, you can use the <code inline="">GROUP_CONCAT</code> function in MySQL to aggregate the product names for each user.</p>
<p>Here’s the SQL query for <strong>MySQL</strong>:</p>
<pre><code class="language-sql">SELECT userid, GROUP_CONCAT(productname ORDER BY productname ASC) AS products
FROM your_table_name
GROUP BY userid;
</code></pre>
<h3>Explanation:</h3>
<ol>
<li><strong><code inline="">GROUP_CONCAT(productname ORDER BY productname ASC)</code></strong>: This aggregates the product names for each <code inline="">userid</code> into a comma-separated list. You can also order the products alphabetically (or by any other criteria).</li>
<li><strong><code inline="">GROUP BY userid</code></strong>: Groups the rows by <code inline="">userid</code> so that each user gets one row with all their purchased products.</li>
<li>Replace <code inline="">your_table_name</code> with the actual name of your table.</li>
</ol>
<h3>Output Example:</h3>

userid | products
-- | --
1 | Mobile,Mobile Case,Earbuds
2 | NoteBook
3 | Laptop,Laptop Bag,Laptop Charging
4 | T.V


<p>For <strong>SQL Server</strong>, the query would be similar, but you’d use <code inline="">STRING_AGG</code>:</p>
<pre><code class="language-sql">SELECT userid, STRING_AGG(productname, ', ') AS products
FROM your_table_name
GROUP BY userid;
</code></pre>
<p>Let me know if you need further help!</p></body></html><!--EndFragment-->
</body>
</html>