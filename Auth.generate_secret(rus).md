##Auth.generate_secret - создает подпись пользвателя для доступа до API 
####<b>Parameters</b>   
`email: str`   
 Електоронный адрес/имя пользователя для входа в учетную запись   
`password: str`   
Пароль для входа в учетную запись




####<b>Returns</b>   
Возвращает обьект    
```
{
  "API_KEY":"<Api Key>",
  "API_SECRET": "<Api Secret>",
  "ClIENT_ID": "<Client ID>"


}

```



</table>


####<b>Examples</b>   
```
dw = datawiz_auth.Auth()
dw.generate_secret('example@mail.com', '12345')
```