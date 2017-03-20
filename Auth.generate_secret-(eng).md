<h3>Auth.generate_secret - generate user`s secret signature to access to API </h3>
<p><b>Parameters</b></p>
<li><code>email: str</code>
<p>email/name of user</p></li>
<li><code>password: str</code>
<p>password of user</p></li>


<p><b>Returns</b></p>  
Returns object, in format    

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
