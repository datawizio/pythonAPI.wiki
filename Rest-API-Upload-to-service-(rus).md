## Функции для управления загрузкой данных на сервис
<table>
 <tr><td>Параметр</td><td>Значение</td></tr>
 <tr><td>function</td><td>upload_to_service<br>clear_client<br>cache_data</td></tr>
 <tr><td>email</td><td>&lt;email&gt;<br>Е-мэйл, на который придет оповещение об окончании функции</td></tr>

</table>

## POST /api/v1/utils/

### Upload to service
Функция загружает данные пользователя на сервис и запускает процесс кеширования.
Пример запроса:
```
POST /api/v1/utils/
   {
    "function": "upload_to_service"
    "email": "my_email@mail.com"
   }
```
Ответ сервера:
```
HTTP 200 OK 
Content-Type: application/json 
Vary: Accept
Allow: POST
{"results": "Task was started."}
```
Пример ответа с ошыбкою:

```
HTTP 200 OK 
Content-Type: application/json 
Vary: Accept
Allow: POST
{"results": "Task start failed. Perhaps, another task still running"}
```


### Cache data
Функция запускает процесс кеширования данных. Принимает два необязательные параметры:   
`date_from` - начальная дата интервала, за который нужно закешировать данные   
`date_to` - конечная дата интервала, за который нужно закешировать данные   
Пример запроса:
```
POST /api/v1/utils/
   {
    "function": "cache_data"
    "date_from": "2016-1-1",
    "date_to": "2016-2-1",
    "email": "my_email@mail.com"
   }
```
Ответ сервера:
```
HTTP 200 OK 
Content-Type: application/json 
Vary: Accept
Allow: POST
{"results": "Task was started."}
```
Пример ответа с ошыбкой:

```
HTTP 200 OK 
Content-Type: application/json 
Vary: Accept
Allow: POST
{"results": "Task start failed. Perhaps, another task still running"}
```

### Clear client
Функция очищает все данные пользователя
```
POST /api/v1/utils/
   {
    "function": "clear_client",
    "email": "my_email@mail.com"
   }
```
Ответ сервера:
```
HTTP 200 OK 
Content-Type: application/json 
Vary: Accept
Allow: POST
{"results": "Task was started."}
```
Пример ответа с ошыбкой:

```
HTTP 200 OK 
Content-Type: application/json 
Vary: Accept
Allow: POST
{"results": "Task start failed. Perhaps, another task still running"}
```

