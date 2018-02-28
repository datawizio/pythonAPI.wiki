<h3>Up_DW.upload_categories - відправляє на сервер дані категорій.</h3>

_Відправляє на сервер інформацію про категорії товарів._

Приймає список об’єктів категорії в форматі

```
        [
            {
                   'category_id': <category_id>,
                   'name': <name>,
                   'parent_id': <parent_id>,
                   'hidden': <hidden>,
            }
            ...
        ]
```
або шлях до файлу *.csv.

<p><b>Parameters:</b></p>
<ul>
<li><code>columns: list, default: ['category_id', 'name', 'parent_id', 'hidden']</code><p>Упорядкований список колонок таблиці в файлі *.csv.</p></li>
<li><code>splitter: str, default: ";"</code><p>даних в файлі *.csv.</p></li>
<li><code>skip_chunks: int, default: 0</code><p>Кількість блоків даних, які необхідно пропустити.</p></li>
</ul>

<p><b>Examples:</b></p>

```
dwup = datawiz_upload.Up_DW()
dwup.upload_categories('/home/user/categories.csv', skip_chunks=2)
```
