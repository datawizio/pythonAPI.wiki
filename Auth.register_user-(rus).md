<h3>Auth.register_user - регистрирует нового тестового пользователя</h3>

<p><b>Parameters</b></p>   
<li><code>name: str</code>
<p> Имя пользователя  </p></li>
<li><code>email: str</code>
<p>Электронный адрес</p></li>
<li><code>password: str</code>
<p>Пароль пользователя</p></li>

<p><b>Returns</b>   </p>
Возвращает словарь в формате JSON   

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
