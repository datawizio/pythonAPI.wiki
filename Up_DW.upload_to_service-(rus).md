#### Up_DW.upload_to_service - запуск процесса загрузки и кэширования данных 

Функция запускает на сервере процесс загрузки и кэширования
данных. После его завершения пользователь получает уведомление
на указанный адрес электронной почты   

<b>Parameters</b>   
`email: str`   
Электронный адрес   
`cache: bool, default=True`   
Указывает, необходимо ли запускать процесс кэширования после исполнения основного процесса   

<b>Examples</b> 
  
```
dw_up = Up_DW(API_KEY='my_private_api_key', API_SECRET = 'my_secret')
dw_up.upload_to_service('my_email@mail.com', cache=False)
```