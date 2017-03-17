<h3>Up_DW.upload_to_service - запуск процесу завантаження і кешування даних</h3>

Функція запускає на сервері процес завантаження і кешування
даних. Після його завершення користувач отримає повідомлення
на вказану адресу електронної пошти   

<p><b>Parameters</b></p>   
<li><code>email: str</code>
<p>Електронна адреса</p></li>   
<li><code>cache: bool, default=True</code>
<p>Вказує, чи необхідно запускати процес кешування після виконання основного процесу </p></li>   

<p><b>Examples</b></p>

```
dw_up = Up_DW(API_KEY='my_private_api_key', API_SECRET = 'my_secret')
dw_up.upload_to_service('my_email@mail.com', cache=False)
```