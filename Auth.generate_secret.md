### Auth.generate_secret - генерує підпис користувача для доступу до API

**Parameters**

* `email: str` Електоронна пошта/ім'я користувача для входу в обліковий запис
* `password: str` Пароль для входу в обліковий запис

**Returns**

Повертає об`єкт, в форматі   
 
```
{
  "API_KEY":"<Api Key>",
  "API_SECRET": "<Api Secret>",
  "ClIENT_ID": "<Client ID>"
}

```


**Examples**
  
```
dw = datawiz_auth.Auth()
dw.generate_secret('example@mail.com', '12345')
```
