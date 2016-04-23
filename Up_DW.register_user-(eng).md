##Up_DW.register_user - registers a new testing client  

<b>Parameters</b>   
`name: str`   
 Name of a client    
`email: str`   
E-mail address    
`password: str`   
Password of a client    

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
dw = datawiz.Up_DW()
dw.register_user('username', 'my-email@com', 'mystrongpasswd')
```
