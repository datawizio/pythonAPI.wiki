<h3>Up_DW.upload_loyalty_client_info - отправляет на сервер данные клиентов программы лояльности.</h3>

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

<p><b>Parameters:</b></p>
<li><code>columns: list,</code></li>   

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
<p>Упорядоченный список колонок таблицы в файле *.csv.</p>

<li><code>splitter: str, default: ";"</code>
<p>Разделитель данных в файле *.csv.</p></li>

<li><code>skip_chunks: int, default: 0</code>
<p>Количество блоков данных, которые необходимо пропустить.</p></li>

<p><b>Examples:</b></p>

```
dwup = datawiz_upload.Up_DW()
dwup.upload_loyalty_client_info('/home/user/clients.csv', skip_chunks=2)
```