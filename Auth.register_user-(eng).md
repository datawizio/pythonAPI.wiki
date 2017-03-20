<h3>Auth.register_user - registers a new test user</h3>

<p><b>Parameters</b></p>
<li><code>name: str</code>
<p>Name of a user</p></li>
<li><code>email: str</code>
<p>E-mail address</p></li>
<li><code>password: str</code>
<p>Password of a user </p></li>

<p><b>Returns</b></p>
Returns wordindex in the format 'JSON'   

```
{
   'API_KEY': <API_KEY>,
   'API_SECRET': <API_SECRET>
}
```
<p><b>Examples</b></p>   

```
dw = datawiz_auth.Auth()
dw.register_user('username', 'my-email@com', 'mystrongpasswd')
```
