#### Up_DW.upload_relocate_doc - загружает на сервер документы на перемещение товаров.

_Загружает на сервер документы на перемещение товаров._

Принимает список объектов в формате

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
Или путь к файлу *.csv.

#### Parameters:
- `columns: list,
                default: ['document_id', 'shop_id',
                          'supplier_id', 'product_id',
                          'qty', 'document_date',
                          'document_number',
                          'responsible','order_id', 'price', 'price_total']`
Упорядоченный список колонок таблицы в файле <filename>.csv
- `splitter: str, default: ";"`   
Разделитель данных в файле <filename>.csv.

#### Examples:

```
dwup = datawiz_upload.Up_DW()
dwup.upload_relocate_doc ('/home/user/relocate_doc.csv', )
```
