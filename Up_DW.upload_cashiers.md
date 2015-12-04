####Up_DW.upload_cashiers - відправляє на сервер дані касирів.

_Відправляє на сервер інформацію про касирів._

Приймає список об’єктів касира.

```
        [
            {
                'cashier_id': <cashier_id>,
                'name': <name>
            }
            ...
        ]
```
Aбо шлях до файлу *.csv.

####Parameters:
- `columns: list, default: ['cashier_id', 'name']`   
Упорядкований список колонок таблиці в файлі *.csv.

- `splitter: str, default: ";"`   
Розділювач даних в файлі *.csv.

- `skip_chunks: int, default: 0`   
Кількість блоків даних, які необхідно пропустити.

####Examples:
```
dwup = datawiz_upload.Up_DW()
dwup.upload_cashiers('/home/user/cashiers.csv', skip_chunks=2)
```
