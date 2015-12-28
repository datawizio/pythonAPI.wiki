## Upload tutorials
<p>[Upload data via file](https://github.com/datawizio/pythonAPI/wiki/Upload_File_Tutorial) Туторіал по загрузці кліентських даних с використанням файлів
<p>[Upload data via API](https://github.com/datawizio/pythonAPI/wiki/Upload_object) Туторіал по загрузці клієнтських даних через API
## Getting data
[DW.get_client_info](https://github.com/datawizio/pythonAPI/wiki/DW.get_client_info#get_client_info) Надає інформацію про клієнта. Показує ім'я клієнта, назви магазинів його мережі, дату реєстрації першого та останнього чеків клієнта в мережі.
<p>[DW.get_shops](https://github.com/datawizio/pythonAPI/wiki/DW.-get_shops) Повертає інформацію по магазину: назву магазину, його адресу, розташування на карті та координати.
<p>[DW.get_product](https://github.com/datawizio/pythonAPI/wiki/DW.get_product) Повертає інформацію про товар: назву товару, артикул, штрих-код, код категорії, одиниці вимірювання.
<p>[DW.get_products_sale](https://github.com/datawizio/pythonAPI/wiki/DW.get_products_sale) Повертає дані по продажах заданих товарів за вказаний період. Показує оборот товару за вказаний період, кількість проданого товару, залишок товару на складі, його собівартість. Результат групується по днях, тижнях, місяцях, роках.
<p>[DW.get_category](https://github.com/datawizio/pythonAPI/wiki/DW.get_category) Повертає категорію або дерево категорій. Показує назву обраної категорії, список товарів, які до неї входять, а також батьківську та дочірню категорії.
<p>[DW.get_categories_sale](https://github.com/datawizio/pythonAPI/wiki/DW.get_categories_sale) Повертає дані по продажах заданих категорій за вказаний період. Показує оборот товару за вказаний період, кількість проданого товару, залишок товару на складі, його собівартість. Результат групується по днях, тижнях, місяцях, роках.
<p>[DW.get_receipt](https://github.com/datawizio/pythonAPI/wiki/DW.get_receipt) Повертає інформацію по чеку, показує список товарів у чеку, найменування та вартість кожного товару, загальну суму покупки та час її здійснення.
<p>[DW.get_receipts](https://github.com/datawizio/pythonAPI/wiki/DW.get_receipts) Повертає інформацію по чеках, показує список товарів у кожному чеку, найменування та вартість товару в кожному чеку, вартість чеків та час їх видачі.
<p>[DW.get_products_stock](https://github.com/datawizio/pythonAPI/wiki/DW.get_products_stock) Повертає дані товарів на залишку
<p>[DW.get_categories_stock](https://github.com/datawizio/pythonAPI/wiki/DW.get_categories_stock) Повертає дані товарів на залишку по категоріям  
<p>[DW.get_lost_sales](https://github.com/datawizio/pythonAPI/wiki/DW.get_lost_sales) Повертає дані по товарних дірках   
## Utils
<p>[DW.get_pairs](https://github.com/datawizio/pythonAPI/wiki/DW.get_pairs) Повертає пари категорій та товарів, достовірність і підтримку кожної пари.
<p>[DW.search](https://github.com/datawizio/pythonAPI/wiki/DW.search) Пошук по назвах категорій або товарів.
<p>[DW.id2name](https://github.com/datawizio/pythonAPI/wiki/DW.id2name) Повертає імена категорій або товарів.
<p>[DW.name2id](https://github.com/datawizio/pythonAPI/wiki/DW.name2id) Повертає ідентифікатор категорій або товарів.
<p>[DW.get_parent](https://github.com/datawizio/pythonAPI/wiki/DW.get_parent) Повертає батьківські категорії певного рівня.
## Loyalty
<p>[DW.get_loyalty_customer](https://github.com/datawizio/pythonAPI/wiki/DW.get_loyalty_customer) 
Повертає дані по клієнтах програми лояльності.
## Upload
<p>[Up_DW.upload_cashiers](https://github.com/datawizio/pythonAPI/wiki/Up_DW.upload_cashiers) 
Відправляє на сервер інформацію про касирів.
<p>[Up_DW.upload_categories](https://github.com/datawizio/pythonAPI/wiki/Up_DW.upload_categories) 
Відправляє на сервер інформацію про категорії товарів.
<p>[Up_DW.upload_inventory](https://github.com/datawizio/pythonAPI/wiki/Up_DW.upload_inventory) 
Відправляє на сервер інформацію про товари на залишку.
<p>[Up_DW.upload_loyalty_client_info](https://github.com/datawizio/pythonAPI/wiki/Up_DW.upload_loyalty_client_info) 
Відправляє на сервер інформацію про клієнтів програми лояльності.
<p>[Up_DW.upload_price](https://github.com/datawizio/pythonAPI/wiki/Up_DW.upload_price) 
Відправляє на сервер інформацію про ціни товарів.
<p>[Up_Dw.upload_products](https://github.com/datawizio/pythonAPI/wiki/Up_Dw.upload_products) 
Відправляє на сервер інформацію про товари.
<p>[Up_Dw.upload_receipts](https://github.com/datawizio/pythonAPI/wiki/Up_Dw.upload_receipts) 
Відправляє на сервіс інформацію по чеках.
<p>[Up_DW.upload_shops](https://github.com/datawizio/pythonAPI/wiki/Up_DW.upload_shops) 
Відправляє на сервер інформацію про магазини.
<p>[Up_DW.upload_terminals](https://github.com/datawizio/pythonAPI/wiki/Up_DW.upload_terminals) 
Відправляє на сервер інформацію про термінали.
<p>[Up_Dw.upload_units](https://github.com/datawizio/pythonAPI/wiki/Up_Dw.upload_units) 
Відправляє на сервер інформацію щодо одиниць виміру.
<p>[Up_DW.upload_to_service](https://github.com/datawizio/pythonAPI/wiki/Up_Dw.upload_to_service)
Запускає на сервері процес переносу даних
### Manage server
<p>[Up_DW.cache](https://github.com/datawizio/pythonAPI/wiki/Up_Dw.cache)
Запускає на сервері процес кешування даних
<p>[Up_DW.clear_receipts](https://github.com/datawizio/pythonAPI/wiki/Up_Dw.clear_receipts)
Запускає на сервері процес видалення чеків
<p>[Up_DW.register_user](https://github.com/datawizio/pythonAPI/wiki/Up_Dw.register_user)
Створює нового тестового користувача