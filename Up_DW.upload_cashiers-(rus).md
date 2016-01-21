####Up_DW.upload_cashiers - отправляет на сервер данные кассиров.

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

####Parameters:
- `columns: list, default: ['cashier_id', 'name']`   
Упорядоченный список колонок таблицы в файле *.csv.

- `splitter: str, default: ";"`   
Разделитель данных в файле *.csv.

- `skip_chunks: int, default: 0`   
Количество блоков данных, которые необходимо пропустить.

####Examples:
```
dwup = datawiz_upload.Up_DW()
dwup.upload_cashiers('/home/user/cashiers.csv', skip_chunks=2)
```
