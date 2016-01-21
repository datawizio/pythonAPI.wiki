####Up_DW.upload_price - отправляет на сервер данные по ценам товаров.

_Отправляет на сервер информацию про цены товаров._

Принимает список объектов цены

```
        [
            {
               'shop_id': <shop_id>,
               'product_id': <product_id>,
               'date': <date>,
               'original_price': <original_price>,
               'price': <price>
            }
        ]
```
или путь к до файлу *.csv.

####Parameters:
- `columns: list, default: ['product_id', 'date', 'shop_id', 'original_price', 'price']`   
Упорядоченный список колонок таблицы в файле *.csv.

- `splitter: str, default: ";"`   
Разделитель данных в файле *.csv.

- `skip_chunks: int, default: 0`   
Количество блоков данных, которые необходимо пропустить.

####Examples:
```
dwup = datawiz_upload.Up_DW()
dwup.upload_price('/home/user/price.csv', skip_chunks=2)
```