####Up_DW.upload_price - відправляє на сервер дані по цінах товарів.

_Відправляє на сервер інформацію про ціни товарів._

Приймає список об’єктів ціни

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
або шлях до файлу *.csv.

####Parameters:
- `columns: list, default: ['product_id', 'date', 'shop_id', 'original_price', 'price']`   
Упорядкований список колонок таблиці в файлі *.csv.

- `splitter: str, default: ";"`   
Розділювач даних в файлі *.csv.

- `skip_chunks: int, default: 0`   
Кількість блоків даних, які необхідно пропустити.

####Examples:
```
dwup = datawiz_upload.Up_DW()
dwup.upload_price('/home/user/price.csv', skip_chunks=2)
```