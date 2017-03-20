<h3>Up_DW.upload_cashiers - отправляет на сервер данные кассиров.</h3>

_Отправляет на сервер информацию про кассиров._

Принимает список объектов кассира.

```
        [
            {
                'cashier_id': <cashier_id>,
                'name': <name>
            }
            ...
        ]
```
или путь к файлу *.csv.

<p><b>Parameters:</b></p>
<li><code>columns: list, default: ['cashier_id', 'name']</code>
<p>Упорядоченный список колонок таблицы в файле *.csv.</p></li>

<li><code>splitter: str, default: ";"</code>
<p>Разделитель данных в файле *.csv.</p></li>

<li><code>skip_chunks: int, default: 0</code>
<p>Количество блоков данных, которые необходимо пропустить.</p></li>

<p><b>Examples:</b></p>

```
dwup = datawiz_upload.Up_DW()
dwup.upload_cashiers('/home/user/cashiers.csv', skip_chunks=2)
```
