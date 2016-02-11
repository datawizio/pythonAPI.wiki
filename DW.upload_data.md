##DW.upload_data - запускає процес завантаження на сервіс даних користувача

####<b>Parameters</b>   
`path: str`   
Шлях, де розміщуються файли з даними користувача   

Назви файлів з даними:   
`shops.csv` - магазини   
`cashiers.csv` - касири   
`units.csv` - одиниці виміру   
`categories.csv` - категорії товарів   
`clients.csv` - клієнти програми лояльності   
`terminals.csv` - касові термінали   
`products.csv` - товари   
`receipts.csv` - чеки   
`prices.csv` - ціни на товари   
`inventory.csv` - залишки товарів

####<b>Returns</b>   
Завантажує дані  на сервіс


####Examples
```
dw = datawiz.DW()
dw.upload_data(path='/home/user/data/')