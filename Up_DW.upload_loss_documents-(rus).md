#### Up_DW.upload_loss_documents - загружает на сервер документы списаний.

_Загружает на сервер документы списаний._

Принимает список объектов в формате:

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
Или путь к файлу *.csv.

#### Parameters:

* `columns: list,
                default: ['document_id', 'loss_type_id',
                           'date', 'shop_id',
                           'stuff_id', 'note',
                           'product_id', 'qty',
                           'price', 'total_price']` 
Упорядоченный список колонок таблицы в файле <filename>.csv
- `splitter: str, default: ";"`   
Разделитель данных в файле <filename>.csv.

#### Examples:

```
dwup = datawiz_upload.Up_DW()
dwup.upload_loss_documents('/home/user/loss_doc.csv')
```
