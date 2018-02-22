#### Up_DW.upload_relocate_doc - загружает на сервер документы инвентаризации.

_Загружает на сервер документы инвентаризации._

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
                            "stock_qty": <stock_qty>,
                            "fact_qty": <fact_qty>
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
                           'product_id',
                           'stock_qty', 'fact_qty']` 
Упорядоченный список колонок таблицы в файле <filename>.csv
- `splitter: str, default: ";"`   
Разделитель данных в файле <filename>.csv.

#### Examples:

```
dwup = datawiz_upload.Up_DW()
dwup.upload_stock_taking_documents('/home/user/stock_taking_doc.csv')
```
