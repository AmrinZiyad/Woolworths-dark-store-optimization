# Woolworths Dark Store Shelf Planner
A retail basket-analysis and warehouse optimization project using 8,900+  Woolworths transaction line items to identify which grocery categories are bought together  and translate those signals into an interactive Dark Store Floor Planner that minimizes picker travel time.


## Why This Project Exists
A dark store is a fulfilment-only micro-warehouse with no walk-in customers. Pickers (or robots) travel through the store to assemble each online order, and every extra aisle visit adds labour cost and slows the delivery promise. If two products are often bought by the same customers, shelving them close together shortens the pick path. This is the same logic supermarkets have long used for retail layouts, applied here to a warehouse.

**The question this project answers:** based on the order data, which product categories should share a shelf or aisle?

## Dataset
- ~8,900 order lines, ~2,000 orders, 100 customers
- 10 categories (Milk, Bread, Eggs, Pasta, Pasta Sauce, Nachos, Salsa, Diapers, Wet Wipes, Chocolates) and 25 products
- Fields: `order_id`, `cust_id`, `customer_name`, `product_name`, `product_category`, `quantity`, `unit_price`
- Spend = quantity × unit_price
- The data is synthetic, generated to resemble real basket behaviour, not real customer transactions.
