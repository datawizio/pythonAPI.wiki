#### Up_DW.upload_terminals - отправляет на сервер данные терминалов.

_Отправляет на сервер информацию про терминалы._

Принимает список объектов терминала

```
        [
            {
                'terminal_id': <terminal_id>,
                'shop_id': <shop_id>,
                'name': <name>
            }
            ...
        ]
```
или путь к файлу *.csv.

#### Parameters:
- `columns: list, default: ['terminal_id', 'shop_id', 'name']`   
Упорядоченный список колонок таблицы в файле *.csv.

- `splitter: str, default: ";"`   
Разделитель данных в файле *.csv.

- `skip_chunks: int, default: 0`   
Количество блоков данных, которые необходимо пропустить.

#### Examples:

```
dwup = datawiz_upload.Up_DW()
dwup.upload_terminals('/home/user/terminals.csv', skip_chunks=2)
```