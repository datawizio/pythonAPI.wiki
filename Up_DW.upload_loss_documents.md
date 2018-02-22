<h3>Up_DW.upload_loss_documents - завантажує на сервер документи списань.</h3>

_Завантажує на сервер документи списань._

Приймає список об`єктів в форматі:
```
        [
            {
                "document_id": <document_id>,
                "loss_type_id": <loss_type_id>,
                "document_date": <document_date>,
                "shop_id": <shop_id>,
                "stuff_id": <stuff_id>,
                "note": <note>,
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
                default: ['document_id', 'loss_type_id',
                           'date', 'shop_id',
                           'stuff_id', 'note',
                           'product_id', 'qty',
                           'price', 'total_price']` 
Упорядкований список колонок таблиці в файлі <filename>.csv.

- `splitter: str, default: ";"`   
Розділювач даних в файлі <filename>.csv.

<p><b>Examples:</b></p>

```
dwup = datawiz_upload.Up_DW()
dwup.upload_loss_documents('/home/user/loss_doc.csv')
```
