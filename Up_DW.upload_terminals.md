####Up_DW.upload_terminals - відправляє на сервер дані терміналів.

_Відправляє на сервер інформацію про термінали._

Приймає список об’єктів терміналу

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
або шлях до файлу *.csv.

####Parameters:
- `columns: list, default: ['terminal_id', 'shop_id', 'name']`   
Упорядкований список колонок таблиці в файлі *.csv.

- `splitter: str, default: ";"`   
Розділювач даних в файлі *.csv.

- `skip_chunks: int, default: 0`   
Кількість блоків даних, які необхідно пропустити.

####Examples:
```
dwup = datawiz_upload.Up_DW()
dwup.upload_terminals('/home/user/terminals.csv', skip_chunks=2)
```