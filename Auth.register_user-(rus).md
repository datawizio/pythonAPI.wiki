##Auth.register_user - регистрирует нового тестового пользователя

<b>Parameters</b>   
`name: str`   
 Имя пользователя  
`email: str`   
Электронный адрес   
`password: str`   
Пароль пользователя   

<b>Returns</b>   
Возвращает словарь в формате JSON   
```
{
   'API_KEY': <API_KEY>,
   'API_SECRET': <API_SECRET>
}
```
<b>Examples</b>   
```
dw = datawiz_auth.Auth()
dw.register_user('username', 'my-email@com', 'mystrongpasswd')
```
