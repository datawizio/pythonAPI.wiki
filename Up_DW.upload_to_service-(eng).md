####Up_DW.upload_to_service - starting the process of data uploading and caching 

The function starts the process of data uploading and caching on the server. After its termination, the user will receive a message to the given e-mail address    

<b>Parameters</b>   
`email: str`   
E-mail address    
`cache: bool, default=True`   
Specifies if it is necessary to start the process of caching after performing the main process    

<b>Examples</b>   
```
dw_up = Up_DW(API_KEY='my_private_api_key', API_SECRET = 'my_secret')
dw_up.upload_to_service('my_email@mail.com', cache=False)
```