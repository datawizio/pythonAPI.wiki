<h3>Auth.register_user - реєструє нового тестового користувача<h3>

<p><b>Parameters</b></p>   
<ul>
<li><code>name: str</code><p>Ім’я користувача</p></li>   
<li><code>email: str</code><p>Електронна адреса</p></li>    
<li><code>password: str</code><p>Пароль користувача</p></li>   
</ul>
<p><b>Returns</b></p>   
Повертає словник в форматі JSON   
```
{
   'API_KEY': <API_KEY>,
   'API_SECRET': <API_SECRET>
}
```
<p><b>Examples</b></p>   
```
dw = datawiz_auth.Auth()
dw.register_user('username', 'my-email@com', 'mystrongpasswd')
```

