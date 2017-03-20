<h3>Up_DW.upload_receipts - отправляет на сервер данные по чекам.</h3>

_Отправляет на сервер информацию по чекам._

<p>Принимает список объектов чека в формате</p>

```
       [{
                   'order_id': <order_id>,
                   'date': <date>,
                   'terminal_id': <terminal_id>,
                   'cartitems': [
                            {
                            "order_no": <order_no>,
                            "product_id": <product_id>,
                            "base_price": <base_price>,
                            "price": <price>,
                            "qty": <qty>,
                            "total_price": <total_price>
                            }
                            ...
                   ]
                   'loyalty_id': <loyalty_id>,
                   'cashier_id': <cashier_id>,
                   'shop_id': <shop_id>
        }
        ...
            ]
```
<p>или путь к файлу *.csv.</p>

<p><b>Parameters:</b></p>

<li><code>columns: list,</code></li>   

``` 
default: [
                        'shop_id',
                        'terminal_id',
                        'cashier_id',
                        'loyalty_id',
                        'order_id',
                        'date',
                        'product_id',
                        'base_price',
                        'qty',
                        'total_price']
```
Упорядоченный список колонок таблицы в файле *.csv.

<li><code>splitter: str, default: ";"</code>  
<p>Разделитель данных в файле *.csv.</p></li>

<li><code>skip_chunks: int, default: 0</code>    
<p>Количество блоков данных, которые необходимо пропустить.</p></li>