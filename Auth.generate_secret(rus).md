<h3>Auth.generate_secret - создает подпись пользвателя для доступа до API </h3>
<p><b>Parameters</b></p>
<li><code>email: str</code>
<p> Електоронный адрес/имя пользователя для входа в учетную запись </p></li>  
<li><code>password: str</code>
<p>Пароль для входа в учетную запись</p></li>




<p><b>Returns</b></p> 
Возвращает обьект    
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