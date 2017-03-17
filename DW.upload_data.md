<h3>DW.upload_data - запускає процес завантаження на сервіс даних користувача</h3>

<p><b>Parameters</b></p>  
<li><code>path: str</code><p>Шлях, де розміщуються файли з даними користувача</p></li>

Назви файлів з даними:   
<ul>
<li><code>shops.csv</code> - магазини</li>
<li><code>cashiers.csv</code> - касири</li>
<li><code>units.csv</code> - одиниці виміру</li>
<li><code>categories.csv</code> - категорії товарів</li>
<li><code>clients.csv</code> - клієнти програми лояльності</li>
<li><code>terminals.csv</code> - касові термінали</li>
<li><code>products.csv</code> - товари</li>
<li><code>receipts.csv</code> - чеки</li>
<li><code>prices.csv</code> - ціни на товари</li>
<li><code>inventory.csv</code> - залишки товарів</li>
</ul>

<p><b>Returns</b></p>
Завантажує дані  на сервіс


<p><b>Examples</b></p>

```
dw = datawiz.DW()
dw.upload_data(path='/home/user/data/')