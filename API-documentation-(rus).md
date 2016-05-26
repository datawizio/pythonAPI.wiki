## Downloading Dump
<p>[DW.download_data](https://github.com/datawizio/pythonAPI/wiki/DW.download_data) Загружает данные пользователя.
## Getting data
[DW.get_client_info](https://github.com/datawizio/pythonAPI/wiki/DW.get_client_info-(rus)) Предоставляет информацию о клиенте. Показывает имя клиента, названия магазинов его сети, дату регистрации первого и последнего чеков клиента в сети.
<p>[DW.get_shops](https://github.com/datawizio/pythonAPI/wiki/DW.-get_shops-(rus)) Возвращает информацию по магазину: название магазина, его адрес, местоположение на карте и координаты.
<p>[DW.get_product](https://github.com/datawizio/pythonAPI/wiki/DW.get_product-(rus)) Возвращает информацию о товаре: название товара, артикул, штрих-код, код категории, единицы измерения. 
<p>[DW.get_products_sale](https://github.com/datawizio/pythonAPI/wiki/DW.get_products_sale-(rus)) Возвращает данные по продажам заданных товаров за указанный период. Показывает оборот товара за указанный период, количество проданного товара, остаток товара на складе, его себестоимость. Результат группируется по дням, неделям, месяцам, годам.
<p>[DW.get_category](https://github.com/datawizio/pythonAPI/wiki/DW.get_category-(rus)) Возвращает категорию или дерево категорий. Показывает название выбранной категории, список товаров, которые в нее входят, а также родительскую и дочернюю категории.
<p>[DW.get_categories_sale](https://github.com/datawizio/pythonAPI/wiki/DW.get_categories_sale-(rus)) Возвращает данные по продажам заданных категорий за указанный период. Показывает оборот товара за указанный период, количество проданного товара, остаток товара на складе, его себестоимость. Результат группируется по дням, неделям, месяцам, года.
<p>[DW.get_receipt](https://github.com/datawizio/pythonAPI/wiki/DW.get_receipt-(rus)) Возвращает информацию по чеку, показывает список товаров в чеке, наименование и стоимость каждого товара, общую сумму покупки и время ее осуществления .
<p>[DW.get_receipts](https://github.com/datawizio/pythonAPI/wiki/DW.get_receipts-(rus)) Возвращает информацию по чекам, показывает список товаров в каждом чеке, наименование и стоимость товара в каждом чеке, стоимость чеков и время их выдачи.
<p>[DW.get_products_stock](https://github.com/datawizio/pythonAPI/wiki/DW.get_products_stock-(rus)) Возвращает данные товаров в остатке.
<p>[DW.get_categories_stock](https://github.com/datawizio/pythonAPI/wiki/DW.get_categories_stock-(rus)) Возвращает данные товаров на остатке по категориям.
<p>[DW.get_lost_sales](https://github.com/datawizio/pythonAPI/wiki/DW.get_lost_sales-(rus)) Возвращает данные по товарным дырам
<p>[DW.get_sales_plan](https://github.com/datawizio/pythonAPI/wiki/DW.get_sales_plan-(rus))
Возвращает информацию по плану продаж 
<p>[DW.get_sales](https://github.com/datawizio/pythonAPI/wiki/DW.get_sales-(rus)) Возвращает информацию по акциям
<p>[DW.get_sale_info](https://github.com/datawizio/pythonAPI/wiki/DW.get_sale_info-(rus)) Возвращает информацию для отдельной акции
<p>[DW.get_sales_dynamics](https://github.com/datawizio/pythonAPI/wiki/DW.get_sales_dynamics-(rus)) 
Вернуть данные динамики товарных акций    
##Manage user    
<p>[Auth.generate_secret](https://github.com/datawizio/pythonAPI/wiki/Auth.generate_secret(rus)) 
Генерирует для указанного пользователя подпись для доступа до API    
<p>[Auth.register_user](https://github.com/datawizio/pythonAPI/wiki/Auth.register_user-(rus)) 
Выполняет регистрацию нового пользователя    
## Utils
<p>[DW.get_pairs](https://github.com/datawizio/pythonAPI/wiki/DW.get_pairs-(rus)) Возвращает пары категорий и товаров, достоверность и поддержку каждой пары.
<p>[DW.search](https://github.com/datawizio/pythonAPI/wiki/DW.search-(rus)) Поиск по названиям категорий или товаров.
<p>[DW.id2name](https://github.com/datawizio/pythonAPI/wiki/DW.id2name-(rus)) Возвращает имена категорий или товаров.
<p>[DW.name2id](https://github.com/datawizio/pythonAPI/wiki/DW.name2id-(rus)) Возвращает идентификатор категорий или товаров.
<p>[DW.get_parent](https://github.com/datawizio/pythonAPI/wiki/DW.get_parent-(rus)) Возвращает родительские категории определенного уровня.
## Loyalty
<p>[DW.get_loyalty_customer](https://github.com/datawizio/pythonAPI/wiki/DW.get_loyalty_customer-(rus)) 
Возвращает данные по клиентам программы лояльности.