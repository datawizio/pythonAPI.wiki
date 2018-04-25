<h3>Up_DW.upload_people_traffic - загружает на сервер трафик клиентов в магазине.</h3>

_Загружает на сервер трафик клиентов в магазине._

Принимает список объектов в в формате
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
Или путь к файлу *.csv.

<p><b>Parameters:</b></p>

* `columns: list,
                default: ['traffic_id', 'shop_id', 'date']` 
Упорядоченный список колонок таблицы в файле <filename>.csv.

- `splitter: str, default: ";"`   
Разделитель данных в файле <filename>.csv.

<p><b>Examples:</b></p>

```
dwup = datawiz_upload.Up_DW()
dwup.upload_people_traffic('/home/user/people_traffic.csv')
```
