<h3>Up_DW.upload_shops - відправляє на сервер дані магазинів.</h3>

_Відправляє на сервер інформацію про магазини._

Приймає список об’єктів магазина

```
        [
            {
                'shop_id': <shop_id>,
                'name': <name>,
                'address': <address>,
                'open_date': <open_date>
            }
            ...
        ]
```
або шлях до файлу *.csv.

<p><b>Parameters:</b></p>
<li><code>columns: list, default: ['shop_id', 'name', 'address', 'open_date']</code>
<p>Упорядкований список колонок таблиці в файлі *.csv.</p></li>

<li><code>splitter: str, default: ";"</code>
<p>Розділювач даних в файлі *.csv.</p></li>

<li><code>skip_chunks: int, default: 0</code>
<p>Кількість блоків даних, які необхідно пропустити.</p></li>

<p><b>Examples:</b></p>

```
dwup = datawiz_upload.Up_DW()
dwup.upload_shops('/home/user/shops.csv', skip_chunks=2)
```