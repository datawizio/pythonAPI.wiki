#### Up_DW.upload_shops - отправляет на сервер данные магазинов.

_Отправляет на сервер информацию про магазины._

Принимает список объектов магазина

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
или путь к файлу *.csv.

#### Parameters:
- `columns: list, default: ['shop_id', 'name', 'address', 'open_date']`   
Упорядоченный список колонок таблицы в файле *.csv.

- `splitter: str, default: ";"`   
Разделитель данных в файле *.csv.

- `skip_chunks: int, default: 0`   
Количество блоков данных, которые необходимо пропустить.

#### Examples:

```
dwup = datawiz_upload.Up_DW()
dwup.upload_shops('/home/user/shops.csv', skip_chunks=2)
```