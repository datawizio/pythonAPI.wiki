####Up_DW.upload_categories - відправляє на сервер дані категорій.

_Відправляє на сервер інформацію про категорії товарів._

Приймає список об’єктів категорії в форматі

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
або шлях до файлу *.csv.

####Parameters:
- `columns: list, default: ['category_id', 'name', 'parent_id']`   
Упорядкований список колонок таблиці в файлі *.csv.

- `splitter: str, default: ";"`   
Розділювач даних в файлі *.csv.

- `skip_chunks: int, default: 0`   
Кількість блоків даних, які необхідно пропустити.

####Examples:
```
dwup = datawiz_upload.Up_DW()
dwup.upload_categories('/home/user/categories.csv', skip_chunks=2)
```
