### Auth.register_user - реєструє нового тестового користувача

**Parameters**

* `name: str` Ім’я користувача
* `email: str` Електронна адреса  
* `password: str` Пароль користувача   

**Returns**
 
Повертає словник в форматі JSON  
 
```
{
   'API_KEY': <API_KEY>,
   'API_SECRET': <API_SECRET>
}
```

**Examples**
 
```
dw = datawiz_auth.Auth()
dw.register_user('username', 'my-email@com', 'mystrongpasswd')
```

