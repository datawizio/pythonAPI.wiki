<h3>Up_DW.upload_to_service - starts the process of data uploading and caching</h3>

The function starts the process of data uploading and caching on the server. After its termination, the user will receive a message to the given e-mail address    

<p><b>Parameters</b></p>
<li><code>email: str</code>
<p>E-mail address</p></li>
<li><code>cache: bool, default=True</code>
<p>Specifies if it is necessary to start the process of caching after performing the main process </p></li>

<p><b>Examples</b></p>

```
dw_up = Up_DW(API_KEY='my_private_api_key', API_SECRET = 'my_secret')
dw_up.upload_to_service('my_email@mail.com', cache=False)
```