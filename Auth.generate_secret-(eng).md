##Auth.generate_secret - generate user`s secret signature to access to API 
####<b>Parameters</b>   
`email: str`   
 email/ login user`s name   
`password: str`   
user`s password 



####<b>Returns</b>   
Returns object, in format    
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
