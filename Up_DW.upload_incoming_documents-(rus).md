#### Up_DW.upload_incoming_documents - загружает на сервер документы оприходований (в результате инвентаризации).

_Загружает на сервер документы оприходований (в результате инвентаризации)._

Принимает список объектов в формате:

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
Или путь к файлу *.csv.

#### Parameters:

* `columns: list,
                default: ['document_id', 'date',
                           'shop_id', 'stuff_id',
                           'product_id', 'qty',
                           'price', 'total_price']` 
Упорядоченный список колонок таблицы в файле <filename>.csv
- `splitter: str, default: ";"`   
Разделитель данных в файле <filename>.csv.

#### Examples:

```
dwup = datawiz_upload.Up_DW()
dwup.upload_incoming_documents('/home/user/incoming_doc.csv')
```
