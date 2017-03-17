<h3>Up_DW.upload_cashiers - відправляє на сервер дані касирів.</h3>

_Відправляє на сервер інформацію про касирів._

Приймає список об’єктів касира.

```
        [
            {
                'cashier_id': <cashier_id>,
                'name': <name>
            }
            ...
        ]
```
Aбо шлях до файлу *.csv.

<p><b>Parameters:</b></p>
<ul>
<li><code>columns: list, default: ['cashier_id', 'name']</code><p>Упорядкований список колонок таблиці в файлі *.csv.</p></li>
<li><code>splitter: str, default: ";"</code><p>Розділювач даних в файлі *.csv.</p></li>
<li><code>skip_chunks: int, default: 0</code><p>Кількість блоків даних, які необхідно пропустити.</p></li>

<p><b>Examples:</b></p>

```
dwup = datawiz_upload.Up_DW()
dwup.upload_cashiers('/home/user/cashiers.csv', skip_chunks=2)
```
