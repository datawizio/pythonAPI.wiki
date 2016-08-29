<h3>DW.upload_data - запускає процес завантаження на сервіс даних користувача</h3>

<p><b>Parameters</b></p>  
<li><code>path: str</code><p>Шлях, де розміщуються файли з даними користувача</p></li>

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