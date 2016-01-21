####Up_DW.upload_products - відправляє на сервер дані товарів.

_Відправляє на сервер інформацію про товари._

Приймає список об’єктів товару в форматі

```
        [
            {
                   'product_id': <category_id>,
                   'barcode': <barcode>,
                   'article': <article>,
                   'name': <name>,
                   'category_id': <category_id>,
                   'unit_id': <unit_id>
            }
            ...
        ]   
```
або шлях до файлу *.csv

####Parameters:
- `columns: list`   

```
default: [
                        'product_id',
                        'barcode',
                        'article',
                        'name',
                        'category_id',
                        'unit_id',
                        'length',
                        'width',
                        'height',
                        'review',
                        'photo'
                        ]
```   
Упорядкований список колонок таблиці в файлі *.csv.

- `splitter: str, default: ";"`   
Розділювач даних в файлі *.csv.

- `skip_chunks: int, default: 0`   
Кількість блоків даних, які необхідно пропустити.

####Examples:
```
dwup = datawiz_upload.Up_DW()
dwup.upload_products('/home/user/products.csv', skip_chunks=2)
```