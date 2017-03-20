#### Up_DW.upload_purchase_doc - загружает на сервер документы на заказ товаров.

_Загружает на сервер документы на заказ товаров._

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
               'order_date": <order_date>,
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
                          'responsible','order_date', 'price', 'price_total', 'document_number']`   
Упорядоченный список колонок таблицы в файле <filename>.csv.

- `splitter: str, default: ";"`   
 Разделитель данных в файле <filename>.csv

#### Examples:

```
dwup = datawiz_upload.Up_DW()
dwup.upload_purchase_doc('/home/user/purchase_doc.csv')
```
