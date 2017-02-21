## Функції для управління завантаженням даних на сервіс
<table>
 <tr><td>Параметр</td><td>Значення</td></tr>
 <tr><td>function</td><td>upload_to_service<br>clear_client<br>cache_data</td></tr>
 <tr><td>email</td><td>&lt;email&gt;<br>Емейл, на який прийде сповіщення про закінчення виконання функції</td></tr>

</table>

## POST /api/v1/utils/

### Upload to service
Функція завантажує дані користувача на сервіс і запускає процес кешування.
Приклад запиту:
```
POST /api/v1/utils/
   {
    "function": "upload_to_service"
    "email": "my_email@mail.com"
   }
```
Відповідь сервера:
```
HTTP 200 OK 
Content-Type: application/json 
Vary: Accept
Allow: POST
{"results": "Task was started."}
```
Приклад відповіді з помилкою:

```
HTTP 200 OK 
Content-Type: application/json 
Vary: Accept
Allow: POST
{"results": "Task start failed. Perhaps, another task still running"}
```


### Cache data
Функція запускає процес кешування даних. Приймає два необов'язкові параметри:   
`date_from` - початкова дата інтервалу, за який необхідно закешувати дані   
`date_to` - кінцева дата інтервалу, за який необхідно закешувати дані
Приклад запиту:
```
POST /api/v1/utils/
   {
    "function": "cache_data"
    "date_from": "2016-1-1",
    "date_to": "2016-2-1",
    "email": "my_email@mail.com"
   }
```
Відповідь сервера:
```
HTTP 200 OK 
Content-Type: application/json 
Vary: Accept
Allow: POST
{"results": "Task was started."}
```
Приклад відповіді з помилкою:

```
HTTP 200 OK 
Content-Type: application/json 
Vary: Accept
Allow: POST
{"results": "Task start failed. Perhaps, another task still running"}
```

### Clear client
Функція очищує всі дані користувача
```
POST /api/v1/utils/
   {
    "function": "clear_client",
    "email": "my_email@mail.com"
   }
```
Відповідь сервера:
```
HTTP 200 OK 
Content-Type: application/json 
Vary: Accept
Allow: POST
{"results": "Task was started."}
```
Приклад відповіді з помилкою:

```
HTTP 200 OK 
Content-Type: application/json 
Vary: Accept
Allow: POST
{"results": "Task start failed. Perhaps, another task still running"}
```

