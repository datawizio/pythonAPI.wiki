##Auth.register_user - реєструє нового тестового користувача

<b>Parameters</b>   
`name: str`   
 Ім’я користувача   
`email: str`   
Електронна адреса   
`password: str`   
Пароль користувача   

<b>Returns</b>   
Повертає словник в форматі JSON   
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

