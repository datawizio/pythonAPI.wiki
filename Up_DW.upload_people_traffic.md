<h3>Up_DW.upload_people_traffic - завантажує на сервер трафік клієнтів в магазині.</h3>

_Завантажує на сервер трафік клієнтів в магазині._

Приймає список об`єктів в форматі
```
        [
            {
                "traffic_id": <traffic_id>,
                "date": <date>,
                "shop_id": <shop_id>
            }
            ...
        ]
```
Aбо шлях до файлу *.csv.

<p><b>Parameters:</b></p>

* `columns: list,
                default: ['traffic_id', 'shop_id', 'date']` 
Упорядкований список колонок таблиці в файлі <filename>.csv.

- `splitter: str, default: ";"`   
Розділювач даних в файлі <filename>.csv.

<p><b>Examples:</b></p>

```
dwup = datawiz_upload.Up_DW()
dwup.upload_people_traffic('/home/user/people_traffic.csv')
```
