## Downloading Dump
[DW.download_data](https://github.com/datawizio/pythonAPI/wiki/DW.download_data-(eng)) Downloads the data about a client.

## Getting data
[DW.get_client_info](https://github.com/datawizio/pythonAPI/wiki/DW.get_client_info-(eng)) Returns information about a client. Shows the client's name, name of his chain store, date of the first and the last receipt of a client in the chain.

[DW.get_shops](https://github.com/datawizio/pythonAPI/wiki/DW.-get_shops-(eng)) Returns information about a shop: name of the shop, address, location on the map and geographic position.

[DW.get_product](https://github.com/datawizio/pythonAPI/wiki/DW.get_product-(eng)) Returns information about a product: name of the product, stock-keeping unit, bar-code, code of the category, units of measurement.

[DW.get_products_sale](https://github.com/datawizio/pythonAPI/wiki/DW.get_products_sale-(eng)) Returns data about sales of chosen products during a given period. Shows the turnover of products during the given period, quantity of sold products, stock, self-cost. The results are grouped by days, weeks, months, and years.

[DW.get_category](https://github.com/datawizio/pythonAPI/wiki/DW.get_category-(eng)) Returns a category or a category tree. Shows the name of a chosen category, list of products belonging to it, parent and child category.

[DW.get_categories_sale](https://github.com/datawizio/pythonAPI/wiki/DW.get_categories_sale-(eng)) Returns data about sales of chosen categories during a given period. Shows the turnover of products during a given period, quantity of sold products, stock, its production cost. The results are grouped by days, weeks, months, and years.

[DW.get_receipt](https://github.com/datawizio/pythonAPI/wiki/DW.get_receipt-(eng)) Returns information about the receipt, shows the list of products in the receipt, name and cost of every product, total cost of purchasing and time of its making.

[DW.get_receipts](https://github.com/datawizio/pythonAPI/wiki/DW.get_receipts-(eng)) Returns information about receipts, shows list of products in every receipt, name and cost of a product in every receipt, cost of receipts and their issuing time. 

[DW.get_products_stock](https://github.com/datawizio/pythonAPI/wiki/DW.get_products_stock-(eng)) Returns data about stock.

[DW.get_categories_stock](https://github.com/datawizio/pythonAPI/wiki/DW.get_categories_stock-(eng)) Returns data about stock grouped by categories.

[DW.get_lost_sales](https://github.com/datawizio/pythonAPI/wiki/DW.get_lost_sales-(eng)) Returns data about lost sales.

[DW.get_sales_plan](https://github.com/datawizio/pythonAPI/wiki/DW.get_sales_plan-(eng)) Returns data about sales plans.

[DW.get_sales](https://github.com/datawizio/pythonAPI/wiki/DW.get_sales-(eng)) Returns information about sales.

[DW.get_sale_info](https://github.com/datawizio/pythonAPI/wiki/DW.get_sale_info-(eng)) Returns information about particular sales.

[DW.get_sales_dynamics](https://github.com/datawizio/pythonAPI/wiki/DW.get_sales_dynamics-(eng)) Returns data about dynamics of product sales.

[DW.get_loyalty_sales](https://github.com/datawizio/pythonAPI/wiki/DW.get_loyalty_sales-(eng)) Returns data about sales considering loyalty program clients.  
  
## Manage user    
[Auth.generate_secret](https://github.com/datawizio/pythonAPI/wiki/Auth.generate_secret-(eng)) 
Generates signature used to get access the API    

[Auth.register_user](https://github.com/datawizio/pythonAPI/wiki/Auth.register_user-(eng)) 
Register a new client   
 
## Utils
[DW.get_pairs](https://github.com/datawizio/pythonAPI/wiki/DW.get_pairs-(eng)) Returns pairs for categories and products, credibility and support for every pair.

[DW.search](https://github.com/datawizio/pythonAPI/wiki/DW.search-(eng)) Searching by names of categories or products.

[DW.id2name](https://github.com/datawizio/pythonAPI/wiki/DW.id2name-(eng)) Returns names of categories or products.

[DW.name2id](https://github.com/datawizio/pythonAPI/wiki/DW.name2id-(eng)) Returns identifier of categories or products.

[DW.get_parent](https://github.com/datawizio/pythonAPI/wiki/DW.get_parent-(eng)) Returns parent categories of a certain level.

## Loyalty
[DW.get_loyalty_customer](https://github.com/datawizio/pythonAPI/wiki/DW.get_loyalty_customer-(eng)) 
Returns data about loyalty program clients.