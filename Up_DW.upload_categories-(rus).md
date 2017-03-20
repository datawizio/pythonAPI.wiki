<h3>Up_DW.upload_categories - отправляет на сервер данные категорий.</h3>

_Отправляет на сервер информацию про категории товаров._

Принимает список объектов категории в формате

```
        [
            {
                   'category_id': <category_id>,
                   'name': <name>,
                   'parent_id': <parent_id>,
            }
            ...
        ]
```
или путь к файлу *.csv.

<p><b>Parameters:</b></p>
<li><code>columns: list, default: ['category_id', 'name', 'parent_id']</code>
<p>Упорядоченный список колонок таблицы в файле *.csv.</p></li>

<li><code>splitter: str, default: ";"</code>
<p>Разделитель данных в файле *.csv.</p></li>

<li><code>skip_chunks: int, default: 0</code>
<p>Количество блоков данных, которые необходимо пропустить.</p></li>

<p><b>Examples:</p></b>

```
dwup = datawiz_upload.Up_DW()
dwup.upload_categories('/home/user/categories.csv', skip_chunks=2)
```
