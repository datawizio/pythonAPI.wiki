<h3>Up_DW.upload_inventory - отправляет на сервер данные товаров на остатке.</h3>
_Отправляет на сервер информацию про товары на остатке._

Принимает список объектов товара

```
        [
            {
               'shop_id': <shop_id>,
               'product_id': <product_id>,
               'date': <date>,
               'qty': <qty>,
               'original_price': <original_price>,
               'stock_total_price': <price>
            }
        ]
```
или путь к файлу *.csv.

<p><b>Parameters:</p></b>
<li><code>columns: list</code></li>  
 
```
default:
[              
       'invoice_id', 
       'invoice_inner_id',
       'shop_id',
       'order_id',
       'provider_id', 
       'date', 
       'employee_id',
       'product_id',
       'qty',
       'original_price',
       'stock_total_price'
]
```   
Упорядоченный список колонок таблицы в файле *.csv/

<li><code>splitter: str, default: ";"</code>
<p>Разделитель данных в файле *.csv.</p></li>

<li><code>skip_chunks: int, default: 0</code>
<p>Количество блоков данных, которые необходимо пропустить.</p></li>

<p><b>Examples:</p></b>

```
dwup = datawiz_upload.Up_DW()
dwup.upload_inventory('/home/user/inventory.csv', skip_chunks=2)
```