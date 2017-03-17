<h3>Up_DW.upload_products - відправляє на сервер дані товарів.</h3>

_Відправляє на сервер інформацію про товари._

Приймає список об’єктів товару в форматі

```
        [
            {
                   'product_id': <product_id>,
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

<p><b>Parameters:</b></p>
<li><code>columns: list</code>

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
<p>Упорядкований список колонок таблиці в файлі *.csv.</p></li>

<li><code>splitter: str, default: ";"</code>
<p>Розділювач даних в файлі *.csv.</p></li>

<li><code>skip_chunks: int, default: 0</code>
<p>Кількість блоків даних, які необхідно пропустити.</p></li>

<p><b>Examples:</b></p>

```
dwup = datawiz_upload.Up_DW()
dwup.upload_products('/home/user/products.csv', skip_chunks=2)
```