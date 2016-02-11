##DW.upload_data - запускает процесс загрузки на сервер данных пользователя

####<b>Parameters</b>   
`path: str`   
Путь, где размещаются файлы с данными пользователя

Названия файлов с данными:  
`shops.csv` - магазины   

`cashiers.csv` - кассиры   

`units.csv` - единицы измерения

`categories.csv` - категории товаров 

`clients.csv` - клиенты программы лояльности 

`terminals.csv` - кассовые терминалы   

`products.csv` - товары   

`receipts.csv` - чеки   

`prices.csv` - цены на товары   

`inventory.csv` - остатки товаров

####<b>Returns</b>   
Загружает данные на сервис


####Examples
```
dw = datawiz.DW()
dw.upload_data(path='/home/user/data/')