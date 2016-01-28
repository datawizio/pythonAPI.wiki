####Up_DW.upload_to_service - запуск процесу завантаження і кешування даних

Функція запускає на сервері процес завантаження і кешування
даних. Після його завершення користувач отримає повідомлення
на вказану адресу електронної пошти   

<b>Parameters</b>   
`email: str`   
Електронна адреса   
`cache: bool, default=True`   
Вказує, чи необхідно запускати процес кешування після виконання основного процесу   

<b>Examples</b>   
```
dw_up = Up_DW(API_KEY='my_private_api_key', API_SECRET = 'my_secret')
dw_up.upload_to_service('my_email@mail.com', cache=False)
```