<h3>Up_DW.upload_purchase_doc - завантажує на сервер документи на замовлення товарів.</h3>

_Завантажує на сервер документи на замовлення товарів._

Приймає список об`єктів в форматі.

```
        [
            {
               'document_id': <document_id>,
               'shop_id': <shop_id>,
               'supplier_id': <supplier_id>,
               'product_id': <product_id>,
               'qty': <qty>,
               'document_date': <document_date>,
               'document_number': <document_number>,
               'responsible': <responsible>,
               'order_date": <order_date>,
               'price': <price>,
               'price_total': <price_total>
            }
            ...
        ]
```
Aбо шлях до файлу *.csv.

<p><b>Parameters:</b></p>
<li><code>columns: list,</code>
                default: ['document_id', 'shop_id',
                          'supplier_id', 'product_id',
                          'qty', 'document_date',
                          'responsible','order_date', 'price', 'price_total', 'document_number']`   
<p>Упорядкований список колонок таблиці в файлі <filename>.csv.</p></li>

<li><code>splitter: str, default: ";"</code>
 <p>Розділювач даних в <filename>.csv</p></li>

<p><b>Examples:</b></p>
```
dwup = datawiz_upload.Up_DW()
dwup.upload_purchase_doc('/home/user/purchase_doc.csv')
```
