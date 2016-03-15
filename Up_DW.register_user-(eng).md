##Up_DW.register_user - register new test user 

<b>Parameters</b>   
`name: str`   
 Users name 
`email: str`   
Email  
`password: str`   
Password 

<b>Returns</b>   
Returns dictionare in the format JSON   
```
{
   'API_KEY': <API_KEY>,
   'API_SECRET': <API_SECRET>
}
```
<b>Examples</b>   
```
dw = datawiz.Up_DW()
dw.register_user('username', 'my-email@com', 'mystrongpasswd')
```
