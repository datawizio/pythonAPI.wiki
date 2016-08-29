<h3>Up_DW.upload_relocate_doc - завантажує на сервер документи на переміщення товарів.</h3>

_Завантажує на сервер документи на переміщення товарів._

Приймає список об`єктів в форматі

```
        [
            {
               'relocate_id': <relocate_id>,
               'relocate_date': <relocate_date>,
               'sender_shop_id': <sender_shop_id>,
               'receiver_shop_id': <receiver_shop_id>,
               'qty': <gty>,
               'product_id'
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
                          'responsible','order_id', 'price', 'price_total']`
<p>Упорядкований список колонок таблиці в файлі <filename>.csv</p></li>
<li><code>splitter: str, default: ";"</code>
<p>Розділювач даних в файлі <filename>.csv.</p></li>

<p><b>Examples:</b></p>
```
dwup = datawiz_upload.Up_DW()
dwup.upload_relocate_doc ('/home/user/relocate_doc.csv', )
```
