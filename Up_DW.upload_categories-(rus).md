####Up_DW.upload_categories - отправляет на сервер данные категорий.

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

####Parameters:
- `columns: list, default: ['category_id', 'name', 'parent_id']`   
Упорядоченный список колонок таблицы в файле *.csv.

- `splitter: str, default: ";"`   
Разделитель данных в файле *.csv.

- `skip_chunks: int, default: 0`   
Количество блоков данных, которые необходимо пропустить.

####Examples:
```
dwup = datawiz_upload.Up_DW()
dwup.upload_categories('/home/user/categories.csv', skip_chunks=2)
```
