<h3>Up_DW.upload_inventory - відправляє на сервер дані товарів на залишку.</h3>
_Відправляє на сервер інформацію про товари на залишку._

Приймає список об’єктів товару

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
або шлях до файлу *.csv.

<p><b>Parameters:</b></p>
<li><code>columns: list</code>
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
<p>Упорядкований список колонок таблиці в файлі *.csv/</p></li>

<li><code>splitter: str, default: ";"</code><p>Розділювач даних в файлі *.csv.</p></li>

<li><code>skip_chunks: int, default: 0</code><p>Кількість блоків даних, які необхідно пропустити.</p></li>

<p><b>Examples:</b></p>
```
dwup = datawiz_upload.Up_DW()
dwup.upload_inventory('/home/user/inventory.csv', skip_chunks=2)
```