<h3>Auth.generate_secret - генерує підпис користувача для доступу до API</h3>
<p><b>Parameters</b></p>
<ul>
<li><code>email: str</code><p>Електоронна пошта/ім'я користувача для входу в обліковий запис</li></p>
<li><code>password: str</code><p>Пароль для входу в обліковий запис</li></p>
</ul>
<p><b>Returns</b></p>
Повертає об`єкт, в форматі    
```
{
  "API_KEY":"<Api Key>",
  "API_SECRET": "<Api Secret>",
  "ClIENT_ID": "<Client ID>"


}

```



</table>


<p><b>Examples</b></p>   
```
dw = datawiz_auth.Auth()
dw.generate_secret('example@mail.com', '12345')
```
