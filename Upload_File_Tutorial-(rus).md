<h3>Upload Data via file Tutorial</h3>
---



### Шаг 1 - установка библиотеки datawiz   
```
git clone https://github.com/datawizio/pythonAPI.git
cd pythonAPI
pip install -r requirments.txt
```
### Шаг 2 - создание нового пользователя    
```
python
from datawiz_upload import Up_DW
dw = Up_DW()
user = dw.register_user('<name>', '<email>', '<password>')
print user['API_KEY'], ':' , user['API_SECRET']
```
Сохраняем пару email:ключ для дальнейшего доступа к API 
### Шаг 3 - загрузка данных 
```
#Инициализируем экземпляр класса 
dw = Up_DW(API_KEY=user['API_KEY'], API_SECRET = user['API_SECRET'])

#Загружаем данные единиц измерения 
dw.upload_units('upload_file_tutorial/data/units.csv')

#Загружаем данные магазинов
dw.upload_shops('upload_file_tutorial/data/shops.csv')

#Загружаем данные категорий
dw.upload_categories('upload_file_tutorial/data/categories.csv')

#Загружаем данные терминалов 
dw.upload_terminals('upload_file_tutorial/data/terminals.csv')

#Загружаем данные кассиров
dw.upload_cashiers('upload_file_tutorial/data/cashiers.csv')

#Загружаем данные товаров
dw.upload_products('upload_file_tutorial/data/products.csv')

#Загружаем данные клиентов программы лояльности 
dw.upload_loyalty_client_info('upload_file_tutorial/data/loyalty.csv')

#Загружаем данные чеков 
dw.upload_receipts('upload_file_tutorial/data/receipts.csv')

#Загружаем данные цен на товары 
dw.upload_price('upload_file_tutorial/data/price.csv')

#Загружаем данные остатков товаров 
dw.upload_inventory('upload_file_tutorial/data/inventory.csv')

#Запускаем процесс индексации данных. После его завершения 
#получаем письмо на указанный электронный адрес.
dw.upload_to_service('<email>')
```
После завершения кэширования получаем письмо на указанный электронный адрес. Процесс кэширования может длиться от нескольких минут до нескольких часов 