# 🏬 Woolworths Dark Store Shelf Planner
A retail basket-analysis and warehouse optimization project using 8,900+  Woolworths transaction line items to identify which grocery categories are bought together  and translate those signals into an interactive Dark Store Floor Planner that minimizes picker travel time.

## 🔗 Live Interactive Deliverables
- 🗺️ [Launch Dark Store Floor Planner](YOUR_PAGES_URL/Woolies_dark_stores_shelf_planner_-_app.html): drag-and-drop aisle layout planner with live Togetherness Score and product search
- 📊 [Launch Category Correlation Matrix](YOUR_PAGES_URL/Woolies_dark_stores_shelf_planner_-_correlation_matrix.html): interactive 10×10 Pearson correlation heatmap
- 📗 [Excel Analysis & Dataset](Woolies_dark_stores_shelf_planner_-_Data.xlsx): included in this repository (order log, customer-category spend pivot table, and correlation calculations)


## 📌 Why This Project Exists
A dark store is a fulfilment-only micro-warehouse with no walk-in customers. Pickers (or robots) travel through the store to assemble each online order, and every extra aisle visit adds labour cost and slows the delivery promise. If two products are often bought by the same customers, shelving them close together shortens the pick path. This is the same logic supermarkets have long used for retail layouts, applied here to a warehouse.

**The question this project answers:** based on the order data, which product categories should share a shelf or aisle?

## 📊 Dataset
- ~8,900 order lines, ~2,000 orders, 100 customers
- 10 categories (Milk, Bread, Eggs, Pasta, Pasta Sauce, Nachos, Salsa, Diapers, Wet Wipes, Chocolates) and 25 products
- Fields: `order_id`, `cust_id`, `customer_name`, `product_name`, `product_category`, `quantity`, `unit_price`
- Spend = quantity × unit_price
- The data is synthetic, generated to resemble real basket behaviour, not real customer transactions.

## 🔬 Methodology
1. **Data Preparation**: Cleaned order-line records and calculated line-item spend (quantity × unit_price).
2. **Customer × Category Matrix**: Built an Excel Pivot Table summing each customer's total spend per category (100 × 10 matrix).
3. **Calculated Pearson correlations**: for every category pair, testing whether customers who spend more on category A also tend to spend more on category B.
4. **Heatmap Visualisation**: Built an interactive correlation matrix to highlight positive co-purchase clusters.
5. **Hierarchical Clustering**: Grouped categories into aisles using average-linkage hierarchical clustering, merging clusters while average pairwise correlation stayed at or above 0.40.
6. **Built an interactive floor planner**: with drag-and-drop aisles, a live togetherness score and product search.

**Note:** this measures correlation in customer-level spend across categories, not literal same-basket co-occurrence. It is a reasonable proxy for shared purchase behaviour and a simple starting point.


## 🏆 Key Findings
| Category pair | Correlation | Interpretation |
|---|---|---|
| Pasta and Pasta Sauce | 0.96 | Very strong. Near-universal pairing and the clearest adjacency candidate |
| Milk and Eggs | 0.79 | Strong. Breakfast and baking basket |
| Wet Wipes and Chocolates | 0.78 | Strong. Likely a "parent shop" basket pattern |
| Milk and Bread | 0.76 | Strong. Staple grocery run |
| Diapers and Wet Wipes | 0.70 | Strong. Baby-care bundle |
| Eggs and Bread | 0.61 | Moderate to strong |
| Diapers and Chocolates | 0.58 | Moderate. Same parent-shop pattern |
| Nachos and Salsa | 0.48 | Moderate. Snack-night pairing |


## 🗂️ Seeded Aisle Layout (From Clustering)
1. Milk, Bread, Eggs (everyday essentials)
2. Pasta, Pasta Sauce
3. Nachos, Salsa
4. Diapers, Wet Wipes, Chocolates (family shop)

Pasta and Pasta Sauce stay in their own aisle because their correlation with Milk, Bread and Eggs is close to zero. They are bought together, but not with the essentials.


## 📐 Togetherness Score
```
Score = ((average correlation of all category pairs sharing an aisle + 1) / 2) x 100
```

The score recalculates after every drag and drop. The seeded layout scores about 85 / 100, giving users a benchmark to compare their own arrangements against.

## ⚠️ Limitations
- Correlation is measured on customer-level spend, not basket-level co-occurrence.
- With 100 customers and 10 categories, results are indicative, not conclusive.
- No picking or walking-time data was available, so time savings are not measured.
- Correlation does not prove causation.
- The data is synthetic, so real-world patterns may differ.

## 🛠️ Tools & Techniques
Excel (pivot tables, CORREL / Analysis ToolPak) · Pearson correlation · hierarchical clustering 


