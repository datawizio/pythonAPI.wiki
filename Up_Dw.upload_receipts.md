<h3>Up_DW.upload_receipts - відправляє на сервер дані по чеках.</h3>

_Відправляє на сервер інформацію по чеках._

<p>Приймає список об’єктів чека в форматі</p>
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
<p>або шлях до файлу *.csv.</p>

<p><b>Parameters:</b></p>

<li><code>columns: list,</code>   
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
<p>Упорядкований список колонок таблиці в файлі *.csv.</p></li>

<li><code>splitter: str, default: ";"</code>
<p>Розділювач даних в файлі *.csv.</p></li>

<li><code>skip_chunks: int, default: 0</code>
<p>Кількість блоків даних, які необхідно пропустити.</p></li>