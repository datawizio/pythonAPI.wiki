####Up_DW.upload_units - відправляє на сервер дані одиниць виміру.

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

####Parameters:
- `columns: list, default: ['unit_id', 'name']`   
Упорядкований список колонок таблиці в файлі *.csv.

- `splitter: str, default: ";"`   
Розділювач даних в файлі *.csv.

- `skip_chunks: int, default: 0`   
Кількість блоків даних, які необхідно пропустити.

####Examples:
```
dwup = datawiz_upload.Up_DW()
dwup.upload_units('/home/user/units.csv', skip_chunks=2)
```