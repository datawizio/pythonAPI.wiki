<h3>Up_DW.upload_incoming_documents - завантажує на сервер документи оприходування (внаслідок інвентаризації).</h3>

_Завантажує на сервер документи оприходування (внаслідок інвентаризації)._

Приймає список об`єктів в форматі
```
        [
            {
                "document_id": <document_id>,
                "document_date": <document_date>,
                "shop_id": <shop_id>,
                "stuff_id": <stuff_id>,
                "products": {
                            "product_id":<product_id>,
                            "qty": <qty>,
                            "price": <price>,
                            "total_price": <total_price>
                         }
            }
            ...
        ]
```
Aбо шлях до файлу *.csv.

<p><b>Parameters:</b></p>

* `columns: list,
                default: ['document_id', 'date',
                           'shop_id', 'stuff_id',
                           'product_id', 'qty',
                           'price', 'total_price']` 
Упорядкований список колонок таблиці в файлі <filename>.csv.

- `splitter: str, default: ";"`   
Розділювач даних в файлі <filename>.csv.

<p><b>Examples:</b></p>

```
dwup = datawiz_upload.Up_DW()
dwup.upload_incoming_documents('/home/user/incoming_doc.csv')
```
