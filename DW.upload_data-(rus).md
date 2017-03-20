<h3>DW.upload_data - запускает процесс загрузки на сервис данных пользователя</h3>

<p><b>Parameters</b></p>
<li><code>path: str</code>
<p>Путь, где размещаются файлы с данными пользователя</p></li>

Названия файлов с данными:  
<li><code>shops.csv</code> - магазины </li>  

<li><code>cashiers.csv</code> - кассиры </li>  

<li><code>units.csv</code> - единицы измерения</li>

<li><code>categories.csv</code> - категории товаров</li> 

<li><code>clients.csv</code> - клиенты программы лояльности </li>

<li><code>terminals.csv</code> - кассовые терминалы </li>  

<li><code>products.csv</code> - товары </li>  

<li><code>receipts.csv</code> - чеки </li>  

<li><code>prices.csv</code> - цены на товары </li>  

<li><code>inventory.csv</code> - остатки товаров</li>

<p><b>Returns</b> </p> 
Загружает данные на сервис


<p><b>Examples</b></p>

```
dw = datawiz.DW()
dw.upload_data(path='/home/user/data/')