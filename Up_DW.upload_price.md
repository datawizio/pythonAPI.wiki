<h3>Up_DW.upload_price - відправляє на сервер дані по цінах товарів.</h3>

_Відправляє на сервер інформацію про ціни товарів._

Приймає список об’єктів ціни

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
або шлях до файлу *.csv.

<p><b>Parameters:</b></p>
<li><code>columns: list, default: ['product_id', 'date', 'shop_id', 'original_price', 'price']</code><p>Упорядкований список колонок таблиці в файлі *.csv.</p></li>

<li><code>splitter: str, default: ";"</code><p>Розділювач даних в файлі *.csv.</p></li>

<li><code>skip_chunks: int, default: 0</code><p>Кількість блоків даних, які необхідно пропустити.</p></li>

<p><b>Examples:</b></p>

```
dwup = datawiz_upload.Up_DW()
dwup.upload_price('/home/user/price.csv', skip_chunks=2)
```