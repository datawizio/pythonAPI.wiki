<h3>Up_DW.upload_loyalty_client_info - відправляє на сервер дані клієнтів програми лояльності.</h3>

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

<p><b>Parameters:</b></p>
<ul>
<li><code>columns: list,</code>   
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
<p>Упорядкований список колонок таблиці в файлі *.csv.</p></li>

<li><code>splitter: str, default: ";"</code><p>Розділювач даних в файлі *.csv.</p></li>

<li><code>skip_chunks: int, default: 0</code><p>Кількість блоків даних, які необхідно пропустити.</p></li>
</ul>

<p><b>Examples:</b></p>
```
dwup = datawiz_upload.Up_DW()
dwup.upload_loyalty_client_info('/home/user/clients.csv', skip_chunks=2)
```