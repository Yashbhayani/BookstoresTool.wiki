To build an Amazon-like product recommendation system where users are shown similar products based on their search history, past purchases, and cart items, you'll need a combination of frontend logic, backend infrastructure, and database design. Below is a simplified approach to how you can structure your database, as well as the necessary code in C#, Java, Python, and Node.js.

### 1. **Database Design**

For the recommendation system, you need to design a database that stores user activities, product details, and recommendation logic. Below is an example of how the tables might look:

#### **Tables:**

1. **Users Table:**
   - `user_id` (Primary Key)
   - `name`
   - `email`
   - `password_hash`
   - `registration_date`
   
2. **Products Table:**
   - `product_id` (Primary Key)
   - `product_name`
   - `category`
   - `price`
   - `description`
   - `stock_count`
   
3. **Search History Table:**
   - `search_id` (Primary Key)
   - `user_id` (Foreign Key)
   - `search_term`
   - `timestamp`
   
4. **Cart Table:**
   - `cart_id` (Primary Key)
   - `user_id` (Foreign Key)
   - `product_id` (Foreign Key)
   - `quantity`
   
5. **Purchases Table:**
   - `purchase_id` (Primary Key)
   - `user_id` (Foreign Key)
   - `product_id` (Foreign Key)
   - `purchase_date`

6. **Recommendations Table** (for storing personalized recommendations, can be auto-generated):
   - `recommendation_id` (Primary Key)
   - `user_id` (Foreign Key)
   - `product_id` (Foreign Key)
   - `reason` (Why the recommendation is being made)

---

### 2. **Recommendation Logic**

The recommendation system can use various techniques such as:

1. **Search-based Recommendations**: When a user searches for products, show similar products.
2. **Purchase-based Recommendations**: When a user buys a product, show related products (e.g., accessories for a mobile).
3. **Cart-based Recommendations**: When a user adds an item to the cart, suggest products that complement it.
4. **Collaborative Filtering**: Recommending products based on other users' behavior who have purchased similar items.

---

### 3. **Code Implementation**

#### **A. C# Example** (ASP.NET Core - for backend logic)

```csharp
public class ProductRecommendationService
{
    private readonly ApplicationDbContext _context;

    public ProductRecommendationService(ApplicationDbContext context)
    {
        _context = context;
    }

    public List<Product> GetRecommendations(int userId)
    {
        // Fetch recently searched products for the user
        var recentSearches = _context.SearchHistory
            .Where(s => s.UserId == userId)
            .OrderByDescending(s => s.Timestamp)
            .Take(5)
            .ToList();

        var recommendedProducts = new List<Product>();

        foreach (var search in recentSearches)
        {
            var similarProducts = _context.Products
                .Where(p => p.Name.Contains(search.SearchTerm))
                .ToList();
            recommendedProducts.AddRange(similarProducts);
        }

        return recommendedProducts;
    }
}
```

#### **B. Java Example** (Spring Boot)

```java
@Service
public class ProductRecommendationService {
    @Autowired
    private ProductRepository productRepository;

    @Autowired
    private SearchHistoryRepository searchHistoryRepository;

    public List<Product> getRecommendations(Long userId) {
        // Fetch recent searches for the user
        List<SearchHistory> recentSearches = searchHistoryRepository.findByUserIdOrderByTimestampDesc(userId);
        
        List<Product> recommendedProducts = new ArrayList<>();
        
        for (SearchHistory search : recentSearches) {
            List<Product> similarProducts = productRepository.findByNameContaining(search.getSearchTerm());
            recommendedProducts.addAll(similarProducts);
        }

        return recommendedProducts;
    }
}
```

#### **C. Python Example** (Flask with SQLAlchemy)

```python
from flask import Flask
from flask_sqlalchemy import SQLAlchemy

app = Flask(__name__)
app.config['SQLALCHEMY_DATABASE_URI'] = 'sqlite:///shop.db'
db = SQLAlchemy(app)

class Product(db.Model):
    id = db.Column(db.Integer, primary_key=True)
    name = db.Column(db.String(100))
    category = db.Column(db.String(100))

class SearchHistory(db.Model):
    id = db.Column(db.Integer, primary_key=True)
    user_id = db.Column(db.Integer)
    search_term = db.Column(db.String(100))

@app.route('/recommendations/<int:user_id>')
def get_recommendations(user_id):
    recent_searches = SearchHistory.query.filter_by(user_id=user_id).order_by(SearchHistory.id.desc()).limit(5).all()
    
    recommended_products = []
    for search in recent_searches:
        similar_products = Product.query.filter(Product.name.contains(search.search_term)).all()
        recommended_products.extend(similar_products)
    
    return {'products': [product.name for product in recommended_products]}

if __name__ == '__main__':
    app.run(debug=True)
```

#### **D. Node.js Example** (with Express and Sequelize)

```javascript
const express = require('express');
const { Op } = require('sequelize');
const { Product, SearchHistory } = require('./models');

const app = express();

app.get('/recommendations/:userId', async (req, res) => {
    const userId = req.params.userId;
    const recentSearches = await SearchHistory.findAll({
        where: { userId },
        order: [['timestamp', 'DESC']],
        limit: 5
    });

    const recommendedProducts = [];
    
    for (let search of recentSearches) {
        const similarProducts = await Product.findAll({
            where: {
                name: {
                    [Op.like]: `%${search.searchTerm}%`
                }
            }
        });
        recommendedProducts.push(...similarProducts);
    }

    res.json({ products: recommendedProducts.map(p => p.name) });
});

app.listen(3000, () => console.log('Server running on port 3000'));
```

---

### 4. **Additional Considerations**

- **Cache Recommendations:** Depending on the complexity of your system, you might want to cache frequently recommended products to improve performance.
- **User Interaction:** Keep track of which recommendations the user interacts with. This feedback loop can improve recommendations over time.
- **Machine Learning:** For more sophisticated recommendations, you can integrate machine learning models, such as collaborative filtering (e.g., using libraries like TensorFlow, scikit-learn, etc.).

---

This is a basic outline of how to set up a product recommendation system using different technologies. You can further enhance it by adding more advanced recommendation algorithms or integrating it with a user-friendly frontend.