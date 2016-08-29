<h3>DW.upload_data - запускає процес завантаження на сервіс даних користувача</h3>

<p><b>Parameters</b></p>  
<li><code>path: str</code><p>Шлях, де розміщуються файли з даними користувача</p></li>

Назви файлів з даними:   
<li><code>shops.csv</code><p> - магазини   </p></li>
<li><code>cashiers.csv</code><p> - касири   </p></li>
<li><code>units.csv</code><p> - одиниці виміру   </p></li>
<li><code>categories.csv</code><p> - категорії товарів   </p></li>
<li><code>clients.csv</code><p> - клієнти програми лояльності   </p></li>
<li><code>terminals.csv</code><p> - касові термінали   </p></li>
<li><code>products.csv</code><p> - товари   </p></li>
<li><code>receipts.csv</code><p> - чеки   </p></li>
<li><code>prices.csv</code><p> - ціни на товари   </p></li>
<li><code>inventory.csv</code><p> - залишки товарів   </p></li>

<p><b>Returns</b></p>
Завантажує дані  на сервіс


<p><b>Examples</b></p>
```
dw = datawiz.DW()
dw.upload_data(path='/home/user/data/')