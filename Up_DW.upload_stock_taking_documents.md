<h3>Up_DW.upload_stock_taking_documents - завантажує на сервер документи інвентаризації.</h3>

_Завантажує на сервер документи інвентаризації._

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
                            "stock_qty": <stock_qty>,
                            "fact_qty": <fact_qty>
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
                           'product_id',
                           'stock_qty', 'fact_qty']` 
Упорядкований список колонок таблиці в файлі <filename>.csv.

- `splitter: str, default: ";"`   
Розділювач даних в файлі <filename>.csv.

<p><b>Examples:</b></p>

```
dwup = datawiz_upload.Up_DW()
dwup.upload_stock_taking_documents('/home/user/stock_taking_doc.csv')
```
