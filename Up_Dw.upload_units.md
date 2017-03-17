<h3>Up_DW.upload_units - відправляє на сервер дані одиниць виміру.</h3>

_Відправляє на сервер інформацію щодо одиниць виміру._

Приймає список об’єктів одиниці виміру

```
        [
            {
                   'unit_id': <unit_id>,
                   'name': <name>,
            }
            ...
        ]
```
або шлях до файлу *.csv.

<p><b>Parameters:</b></p>
<li><code>columns: list, default: ['unit_id', 'name']</code>
<p>Упорядкований список колонок таблиці в файлі *.csv.</p></li>

<li><code>splitter: str, default: ";"</code>
<p>Розділювач даних в файлі *.csv.</p></li>

<li><code>skip_chunks: int, default: 0</code>
<p>Кількість блоків даних, які необхідно пропустити.</p></li>

<p><b>Examples:</b></p>

```
dwup = datawiz_upload.Up_DW()
dwup.upload_units('/home/user/units.csv', skip_chunks=2)
```