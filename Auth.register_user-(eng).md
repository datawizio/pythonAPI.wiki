##Auth.register_user - registers a new test user

<b>Parameters</b>    
`name: str`   
 Name of a user   
`email: str`   
E-mail address    
`password: str`   
Password of a user  

<b>Returns</b>   
Returns wordindex in the format 'JSON'   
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
