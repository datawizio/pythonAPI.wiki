####Up_DW.upload_shops - відправляє на сервер дані магазинів.

_Відправляє на сервер інформацію про магазини._

Приймає список об’єктів магазина

```
        [
            {
                'shop_id': <shop_id>,
                'name': <name>,
                'address': <address>,
                'open_date': <open_date>
            }
            ...
        ]
```
або шлях до файлу *.csv.

####Parameters:
- `columns: list, default: ['shop_id', 'name', 'address', 'open_date']`   
Упорядкований список колонок таблиці в файлі *.csv.

- `splitter: str, default: ";"`   
Розділювач даних в файлі *.csv.

- `skip_chunks: int, default: 0`   
Кількість блоків даних, які необхідно пропустити.

####Examples:
```
dwup = datawiz_upload.Up_DW()
dwup.upload_shops('/home/user/shops.csv', skip_chunks=2)
```