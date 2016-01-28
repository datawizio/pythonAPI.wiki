## Getting data
[DW.get_client_info](https://github.com/datawizio/pythonAPI/wiki/DW.get_client_info#get_client_info-(rus)) Предоставляет информацию о клиенте. Показывает имя клиента, названия магазинов его сети, дату регистрации первого и последнего чеков клиента в сети.
<p>[DW.get_shops](https://github.com/datawizio/pythonAPI/wiki/DW.-get_shops) Возвращает информацию по магазину: название магазина, его адрес, местоположение на карте и координаты.
<p>[DW.get_product](https://github.com/datawizio/pythonAPI/wiki/DW.get_product) Возвращает информацию о товаре: название товара, артикул, штрих-код, код категории, единицы измерения. 
<p>[DW.get_products_sale](https://github.com/datawizio/pythonAPI/wiki/DW.get_products_sale) Возвращает данные по продажам заданных товаров за указанный период. Показывает оборот товара за указанный период, количество проданного товара, остаток товара на складе, его себестоимость. Результат группируется по дням, неделям, месяцам, годам .
<p>[DW.get_category](https://github.com/datawizio/pythonAPI/wiki/DW.get_category) Возвращает категорию или дерево категорий. Показывает название выбранной категории, список товаров, которые в нее входят, а также родительскую и дочернюю категории.
<p>[DW.get_categories_sale](https://github.com/datawizio/pythonAPI/wiki/DW.get_categories_sale) Возвращает данные по продажам заданных категорий за указанный период. Показывает оборот товара за указанный период, количество проданного товара, остаток товара на складе, его себестоимость. Результат группируется по дням, неделям, месяцам, годам .
<p>[DW.get_receipt](https://github.com/datawizio/pythonAPI/wiki/DW.get_receipt) Повертає інформацію по чеку, показує список товарів у чеку, найменування та вартість кожного товару, загальну суму покупки та час її здійснення.
<p>[DW.get_receipts](https://github.com/datawizio/pythonAPI/wiki/DW.get_receipts) Повертає інформацію по чеках, показує список товарів у кожному чеку, найменування та вартість товару в кожному чеку, вартість чеків та час їх видачі.
<p>[DW.get_products_stock](https://github.com/datawizio/pythonAPI/wiki/DW.get_products_stock) Повертає дані товарів на залишку
<p>[DW.get_categories_stock](https://github.com/datawizio/pythonAPI/wiki/DW.get_categories_stock) Повертає дані товарів на залишку по категоріям  
<p>[DW.get_lost_sales](https://github.com/datawizio/pythonAPI/wiki/DW.get_lost_sales) Повертає дані по товарних дірках   
<p>[DW.get_sales_plan](https://github.com/datawizio/pythonAPI/wiki/DW.get_sales_plan)
Повертає інформацію по плану продаж   
<p>[DW.get_sales](https://github.com/datawizio/pythonAPI/wiki/DW.get_sales) Повертає інформацію по акціям
<p>[DW.get_sale_info](https://github.com/datawizio/pythonAPI/wiki/DW.get_sale_info) Повертає інформацію для окремої акції
<p>[DW.get_sales_dynamics](https://github.com/datawizio/pythonAPI/wiki/DW.get_sales_dynamics) Повернути дані динаміки товарних акцій
## Utils
<p>[DW.get_pairs](https://github.com/datawizio/pythonAPI/wiki/DW.get_pairs) Повертає пари категорій та товарів, достовірність і підтримку кожної пари.
<p>[DW.search](https://github.com/datawizio/pythonAPI/wiki/DW.search) Пошук по назвах категорій або товарів.
<p>[DW.id2name](https://github.com/datawizio/pythonAPI/wiki/DW.id2name) Повертає імена категорій або товарів.
<p>[DW.name2id](https://github.com/datawizio/pythonAPI/wiki/DW.name2id) Повертає ідентифікатор категорій або товарів.
<p>[DW.get_parent](https://github.com/datawizio/pythonAPI/wiki/DW.get_parent) Повертає батьківські категорії певного рівня.
## Loyalty
<p>[DW.get_loyalty_customer](https://github.com/datawizio/pythonAPI/wiki/DW.get_loyalty_customer) 
Повертає дані по клієнтах програми лояльності.