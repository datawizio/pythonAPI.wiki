<h3>Up_DW.upload_products - отправляет на сервер данные товаров.</h3>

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

<p><b>Parameters:</b></p>
<li><code>columns: list</code></li>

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
<p>Упорядоченный список колонок таблицы в файле *.csv.</p>

<li><code>splitter: str, default: ";"</code></li>
<p>Разделитель данных в файле *.csv.</p></li>

<li><code>skip_chunks: int, default: 0</code>
<p>Количество блоков данных, которые необходимо пропустить.</p></li>

<p><b>Examples:</b></p>

```
dwup = datawiz_upload.Up_DW()
dwup.upload_products('/home/user/products.csv', skip_chunks=2)
```