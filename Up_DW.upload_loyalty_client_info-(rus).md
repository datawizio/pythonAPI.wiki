####Up_DW.upload_loyalty_client_info - отправляет на сервер данные клиентов программы лояльности.

_Отправляет на сервер информацию про клиентов программы лояльности._

Принимает список объектов клиента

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
или путь к *.csv

####Parameters:
- `columns: list,`   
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
Упорядоченный список колонок таблицы в файле *.csv.

- `splitter: str, default: ";"`   
Разделитель данных в файле *.csv.

- `skip_chunks: int, default: 0`   
Количество блоков данных, которые необходимо пропустить.

####Examples:
```
dwup = datawiz_upload.Up_DW()
dwup.upload_loyalty_client_info('/home/user/clients.csv', skip_chunks=2)
```