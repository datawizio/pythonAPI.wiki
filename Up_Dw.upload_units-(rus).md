#### Up_DW.upload_units - отправляет на сервер данные единиц измерения. 

_Отправляет на сервер информацию о единицах измерения._

Принимает список объектов единиц измерения

```
        [
            {
                   'unit_id': <unit_id>,
                   'name': <name>,
            }
            ...
        ]
```
или путь к файлу *.csv.

#### Parameters:
- `columns: list, default: ['unit_id', 'name']`   
Упорядоченный список колонок таблицы в файле *.csv.

- `splitter: str, default: ";"`   
Разделитель данных в файле *.csv.

- `skip_chunks: int, default: 0`   
Количество блоков данных, которые необходимо пропустить.

#### Examples:

```
dwup = datawiz_upload.Up_DW()
dwup.upload_units('/home/user/units.csv', skip_chunks=2)
```