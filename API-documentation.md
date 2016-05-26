## Downloading Dump
<p>[DW.download_data](https://github.com/datawizio/pythonAPI/wiki/DW.download_data) Завантажує дані користувача.
## Getting data
[DW.get_client_info](https://github.com/datawizio/pythonAPI/wiki/DW.get_client_info#get_client_info) Надає інформацію про клієнта. Показує ім'я клієнта, назви магазинів його мережі, дату реєстрації першого та останнього чеків клієнта в мережі.
<p>[DW.get_shops](https://github.com/datawizio/pythonAPI/wiki/DW.-get_shops) Повертає інформацію по магазину: назву магазину, його адресу, розташування на карті та координати.
<p>[DW.get_product](https://github.com/datawizio/pythonAPI/wiki/DW.get_product) Повертає інформацію про товар: назву товару, артикул, штрих-код, код категорії, одиниці вимірювання.
<p>[DW.get_products_sale](https://github.com/datawizio/pythonAPI/wiki/DW.get_products_sale) Повертає дані по продажах заданих товарів за вказаний період. Показує оборот товару за вказаний період, кількість проданого товару, залишок товару на складі, його собівартість. Результат групується по днях, тижнях, місяцях, роках.
<p>[DW.get_category](https://github.com/datawizio/pythonAPI/wiki/DW.get_category) Повертає категорію або дерево категорій. Показує назву обраної категорії, список товарів, які до неї входять, а також батьківську та дочірню категорії.
<p>[DW.get_categories_sale](https://github.com/datawizio/pythonAPI/wiki/DW.get_categories_sale) Повертає дані по продажах заданих категорій за вказаний період. Показує оборот товару за вказаний період, кількість проданого товару, залишок товару на складі, його собівартість. Результат групується по днях, тижнях, місяцях, роках.
<p>[DW.get_receipt](https://github.com/datawizio/pythonAPI/wiki/DW.get_receipt) Повертає інформацію по чеку, показує список товарів у чеку, найменування та вартість кожного товару, загальну суму покупки та час її здійснення.
<p>[DW.get_receipts](https://github.com/datawizio/pythonAPI/wiki/DW.get_receipts) Повертає інформацію по чеках, показує список товарів у кожному чеку, найменування та вартість товару в кожному чеку, вартість чеків та час їх видачі.
<p>[DW.get_products_stock](https://github.com/datawizio/pythonAPI/wiki/DW.get_products_stock) Повертає дані товарів на залишку.
<p>[DW.get_categories_stock](https://github.com/datawizio/pythonAPI/wiki/DW.get_categories_stock) Повертає дані товарів на залишку по категоріях.
<p>[DW.get_lost_sales](https://github.com/datawizio/pythonAPI/wiki/DW.get_lost_sales) Повертає дані по товарних дірках.   
<p>[DW.get_sales_plan](https://github.com/datawizio/pythonAPI/wiki/DW.get_sales_plan)
Повертає інформацію по плану продаж.   
<p>[DW.get_sales](https://github.com/datawizio/pythonAPI/wiki/DW.get_sales) Повертає інформацію по акціях.
<p>[DW.get_sale_info](https://github.com/datawizio/pythonAPI/wiki/DW.get_sale_info) Повертає інформацію для окремої акції.
<p>[DW.get_sales_dynamics](https://github.com/datawizio/pythonAPI/wiki/DW.get_sales_dynamics) Повернути дані динаміки товарних акцій.
<p>[DW.get_loyalty_sales](https://github.com/datawizio/pythonAPI/wiki/DW.get_loyalty_sales) Повернути дані продажів по клієнтах програми лояльності.    
##Manage user    
<p>[Auth.generate_secret](https://github.com/datawizio/pythonAPI/wiki/Auth.generate_secret) 
Генерує для вказаного користувача підпис для доступу до API   
<p>[Auth.register_user](https://github.com/datawizio/pythonAPI/wiki/Auth.register_user) 
Виконує реєстрацію нового користувача   
## Utils
<p>[DW.get_pairs](https://github.com/datawizio/pythonAPI/wiki/DW.get_pairs) Повертає пари категорій та товарів, достовірність і підтримку кожної пари.
<p>[DW.search](https://github.com/datawizio/pythonAPI/wiki/DW.search) Пошук по назвах категорій або товарів.
<p>[DW.id2name](https://github.com/datawizio/pythonAPI/wiki/DW.id2name) Повертає імена категорій або товарів.
<p>[DW.name2id](https://github.com/datawizio/pythonAPI/wiki/DW.name2id) Повертає ідентифікатор категорій або товарів.
<p>[DW.get_parent](https://github.com/datawizio/pythonAPI/wiki/DW.get_parent) Повертає батьківські категорії певного рівня.
## Loyalty
<p>[DW.get_loyalty_customer](https://github.com/datawizio/pythonAPI/wiki/DW.get_loyalty_customer) 
Повертає дані по клієнтах програми лояльності.