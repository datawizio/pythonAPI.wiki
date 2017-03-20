<h3>Up_DW.upload_price - отправляет на сервер данные по ценам товаров.</h3>

_Отправляет на сервер информацию про цены товаров._

Принимает список объектов цены

```
        [
            {
               'shop_id': <shop_id>,
               'product_id': <product_id>,
               'date': <date>,
               'original_price': <original_price>,
               'price': <price>
            }
        ]
```
или путь к файлу *.csv.

<p><b>Parameters:</b></p>
<li><code>columns: list, default: ['product_id', 'date', 'shop_id', 'original_price', 'price']</code>   
<p>Упорядоченный список колонок таблицы в файле *.csv.</p></li>

<li><code>splitter: str, default: ";"</code> 
<p>Разделитель данных в файле *.csv.</p></li>

<li><code>skip_chunks: int, default: 0</code> 
<p>Количество блоков данных, которые необходимо пропустить.</p></li>

<p><b>Examples:</b></p>

```
dwup = datawiz_upload.Up_DW()
dwup.upload_price('/home/user/price.csv', skip_chunks=2)
```