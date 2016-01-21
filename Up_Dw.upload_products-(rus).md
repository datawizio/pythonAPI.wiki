####Up_DW.upload_products - отправляет на сервер данные товаров.

_Отправляет на сервер информацию про товары._

Принимает список объектов товаров в формате 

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
или путь к файлу *.csv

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
Упорядоченный список колонок таблицы в файле *.csv.

- `splitter: str, default: ";"`   
Разделитель данных в файле *.csv.

- `skip_chunks: int, default: 0`   
Количество блоков данных, которые необходимо пропустить.

####Examples:
```
dwup = datawiz_upload.Up_DW()
dwup.upload_products('/home/user/products.csv', skip_chunks=2)
```