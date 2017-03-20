#### Up_DW.upload_receive_doc - загружает на сервер документы на получение товаров.

_Загружает на сервер документы на получение товаров._

Принимает список объектов в формате.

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
Или путь к файлу *.csv.

#### Parameters:
- `columns: list,
                default: ['document_id', 'shop_id',
                          'supplier_id', 'product_id',
                          'qty', 'document_date',
                          'document_number',
                          'responsible', 'order_id', 'price', 'price_total']` 
Упорядоченный список колонок таблицы в файле <filename>.csv

- `splitter: str, default: ";"`   
Разделитель данных в файле <filename>.csv.

#### Examples:

```
dwup = datawiz_upload.Up_DW()
dwup.upload_receive_doc ('/home/user/receive_doc.csv', )
```
