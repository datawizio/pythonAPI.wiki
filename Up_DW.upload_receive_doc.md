<h3>Up_DW.upload_receive_doc - завантажує на сервер документи на отримання товарів.</h3>

_Завантажує на сервер документи на отримання товарів._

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
               'order_id': <order_id>,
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
                          'document_number',
                          'responsible', 'order_id', 'price', 'price_total']` 
<p>Упорядкований список колонок таблиці в файлі <filename>.csv</p></li>

<li><code>splitter: str, default: ";"</code>
<p>Розділювач даних в файлі <filename>.csv.</p></li>

<p><b>Examples:</b></p>
```
dwup = datawiz_upload.Up_DW()
dwup.upload_receive_doc ('/home/user/receive_doc.csv', )
```
