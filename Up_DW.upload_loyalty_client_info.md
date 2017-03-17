### Up_DW.upload_loyalty_client_info - відправляє на сервер дані клієнтів програми лояльності.

_Відправляє на сервер інформацію про клієнтів програми лояльності._

Приймає список об’єктів клієнта

```
        [
            {
                   'loyalty_id': <loyalty_id>,
                   'cardno': <cardno>,
                   'client_name': <client_name>,
                   'client_birthday': <client_birthday>
            }
            ...
        ]
```

або шлях до файлу *.csv

**Parameters:**

* `columns: list,`

```
 default: 
                          ['loyalty_id',
                           'cardno',
                           'shop_id',
                           'registration_date',
                           'first_name',
                           'last_name',
                           'sex',
                           'client_birthday',
                           'address',
                           'email'
                           ]
```  

Упорядкований список колонок таблиці в файлі *.csv.

* `splitter: str, default: ";"` Розділювач даних в файлі *.csv.

* `skip_chunks: int, default: 0</code><p>Кількість блоків даних, які необхідно пропустити.


**Examples:**

```
dwup = datawiz_upload.Up_DW()
dwup.upload_loyalty_client_info('/home/user/clients.csv', skip_chunks=2)
```