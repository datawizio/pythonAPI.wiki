####Up_DW.upload_receive_doc - функція завантажує на сервер документи на отримання товарів.

_Функція завантажує на сервер документи на отримання товарів._

Приймає список об`єктів в форматі.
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
Aбо шлях до файлу *.csv.

####Parameters:
- `columns: list,
                default: ['document_id', 'shop_id',
                          'supplier_id', 'product_id',
                          'qty', 'document_date',
                          'document_number',
                          'responsible', 'order_id', 'price', 'price_total']` 
Упорядкований список колонок таблиці в файлі <filename>.csv

- `splitter: str, default: ";"`   
Розділювач даних в файлі <filename>.csv.

####Examples:
```
dwup = datawiz_upload.Up_DW()
dwup.upload_receive_doc ('/home/user/receive_doc.csv', )
```
