<h2 id="42-people-traffic">42. Ресурс <code>/people-traffic/</code> (Трафік клієнтів, Колекція)</h2>
<ul>
<li>Трафік клієнтів. За допомогою ресурсу <code>/people-traffic/</code> можна отримати доступ до трафіку клієнтів в магазині, а також додавати новий трафік.</li>
</ul>
<h3 id="421">42.1. Структура трафіку клієнтів</h3>
<h4 id="4211-people-traffic">42.1.1. Структура об'єкта <em>Loss Type</em> (<code>people-traffic</code>):</h4>
<table>
<thead>
<tr>
<th align="left">Назва поля</th>
<th align="left">Тип поля</th>
<th>розмір</th>
<th>Обов'язково</th>
<th>Тільки читання</th>
<th>Примітка</th>
</tr>
</thead>
<tbody>
<tr>
<td align="left"><code>url</code></td>
<td align="left">URL</td>
<td></td>
<td>ні</td>
<td>так</td>
<td>url цього об'єкта</td>
</tr>
<tr>
<td align="left"><code>traffic_id</code></td>
<td align="left">рядок</td>
<td>100</td>
<td>так</td>
<td>ні</td>
<td>ідентифікатор трафіку клієнтів</td>
</tr>
<tr>
<td align="left"><code>shop_id</code></td>
<td align="left">рядок</td>
<td>100</td>
<td>так</td>
<td>ні</td>
<td>ідентифікатор магазину</td>
</tr>
<tr>
<td align="left"><code>date</code></td>
<td align="left">рядок</td>
<td></td>
<td>так</td>
<td>ні</td>
<td>дата та час відвідування магазину</td>
</tr>
<tr>
<td align="left"><code>qty</code></td>
<td align="left">число</td>
<td></td>
<td>так</td>
<td>ні</td>
<td>кількість відвудувачів</td>
</tr>
</tbody>
</table>

<h3 id="422">42.2. Доступні команди</h3>
<p>З ресурсом <code>/people-traffic/</code> підтримуються наступні команди: 

- <code>GET</code> - отримати одну сторінку колекції 

- <code>POST</code> - додати новий трафік

- <code>DELETE</code> - видалити трафік

- <code>OPTIONS</code> - мета-інформація по структурі об'єкта 

- <code>HEAD</code> - аналог <code>GET</code>, але повертається тільки заголовок відповіді </p>


<h4 id="4221-get-people-traffic-">42.2.1. <code>GET /loss-types/</code> - отримати одну сторінку колекції.</h4>
<p>Вид команди: <code>GET http://api.datawiz.io/api/v1/people-traffic/</code> </p>
<h5 id="">Суфікси:</h5>
<ul>
<li><code>.json</code> - Отримати відповідь з сервера в форматі JSON </li>
<li><code>.api</code> - Отримати відповідь з сервера в форматі HTML (тестова платформа) 
&nbsp;&nbsp;</li>
</ul>
<h5 id="_1">Параметри:</h5>
<ul>
<li><code>Format = json | api</code> - аналог вищевказаних суфіксів </li>
<li><code>Page_size = nn</code> - встановити розмір сторінки рівний <code>nn</code> об'єктів </li>
<li><code>Page = n</code> - завантажити сторінку <code>n</code> </li>
<li><code>Ordering = url | date | order_id</code> - сортувати по полю в сторону зростання</li>
<li><code>Ordering = -url | -date | order_id</code> - сортувати по полю в зворотному порядку </li>
</ul>
<h5 id="_2">Відповідь з сервера:</h5>
<p>Об'єкт "колекція" із чотирьох полів (<code>count</code>, <code>next</code>, <code>previous</code>, <code>results</code>). </p>
<p>Приклад порожньої колекції, отриманої в результаті запиту: </p>
<p><code>GET http://api.datawiz.io/api/v1/people-traffic/</code> </p>
<pre><code>{
&nbsp;&nbsp;&nbsp;&nbsp; "count": 0,
&nbsp;&nbsp;&nbsp;&nbsp; "next": null,
&nbsp;&nbsp;&nbsp;&nbsp; "previous": null,
&nbsp;&nbsp;&nbsp;&nbsp; "results": []
}
</code></pre>

<p>Приклад колекції із 2-х елементів: 
<code>GET http://api.datawiz.io/api/v1/people-traffic/?format=json&amp;page_size=2</code>: </p>
<pre><code>HTTP 200 OK
Allow: GET, POST, DELETE, OPTIONS
Content-Type: application/json
Vary: Accept

{
    "count": 3,
    "next": null,
    "previous": null,
    "results": [
        {
            "url": "https://api.datawiz.io/api/v1/people-traffic/123/",
            "traffic_id": "123",
            "shop_id": "157",
            "shop_url": "https://api.datawiz.io/api/v1/shops/157/",
            "date": "2018-04-11T01:00:00",
            "qty": 10

        },
        {
            "url": "https://api.datawiz.io/api/v1/people-traffic/124/",
            "traffic_id": "124",
            "shop_id": "157",
            "shop_url": "https://api.datawiz.io/api/v1/shops/157/",
            "date": "2018-04-11T01:00:00",
            "qty": 10
        },
        {
            "url": "https://api.datawiz.io/api/v1/people-traffic/125/",
            "traffic_id": "125",
            "shop_id": "157",
            "shop_url": "https://api.datawiz.io/api/v1/shops/157/",
            "date": "2018-04-11T01:00:00",
            "qty": 10
        }
    ]
}
</code></pre>

<h5 id="_3">Повідомлення про помилку:</h5>
<p>У випадку виникнення помилки сервер повертає відповідь із відповідним статусом, а також повідомленням про помилку, записану в ключі <code>detail</code>: </p>
<pre><code>HTTP 404 NOT FOUND 
Content-Type: application/json 
Vary: Accept 
Allow: GET, PUT, DELETE, HEAD, OPTIONS, PATCH 

{
&nbsp;&nbsp;&nbsp;&nbsp; "detail": "Not found" 
} 
</code></pre>

<h4 id="4222-post-loss-types-">42.2.2. <code>POST /people-traffic/</code> - додати новий трафік</h4>
<p>Вид команди: <code>POST http://api.datawiz.io/api/v1/people-traffic/?format=json</code> </p>
<h5 id="_4">Суфікси:</h5>
<ul>
<li><code>.json</code> - Взаємодіяти з сервером в форматі JSON </li>
<li><code>.api</code> - Взаємодіяти з сервером в форматі HTML (тестова платформа)
&nbsp;&nbsp;</li>
</ul>
<h5 id="_5">Параметри:</h5>
<ul>
<li><code>Format = json</code> - взаємодіяти з сервером в форматі JSON </li>
<li><code>Format = api</code> - взаємодіяти з сервером в форматі HTML (тестова платформа) </li>
</ul>
<h5 id="_6">Дані запиту:</h5>
<p>В запиті передається JSON-об'єкт, який описує трафік. Важливі три поля: <code>traffic_id</code>, <code>shop_id</code>,<code>date</code>. </p>
<p>Приклад коректних запитів на додавання нового трафіку: 
<code>POST http://api.datawiz.io/api/v1/people-traffic/?format=json</code>
<pre><code>{
    "traffic_id": "124",
    "shop_id": "157",
    "date": "2018-04-11T01:00:00",
    "qty": 10
}
</code></pre>


<h5 id="_7">Відповідь сервера:</h5>
<p>При коректній обробці запиту сервер повертає код статусу 201  статус створення об'єкта.</p>
<p>Приклад відповіді сервера:</p>
<pre><code>HTTP 201 CREATED 
Content-Type: application / json 
Vary: Accept 
Location: http://api.datawiz.io/api/v1/people-traffic/
Allow: GET, POST, HEAD, OPTIONS 
{
"created": 1,
"updated": 0
} 
</code></pre>

<h5 id="constraints">Обмеження (Constraints):</h5>
<p>Не можна додати на сервер такий трафік, якщо він вже існує з таким ідентифікатором <code>traffic_id</code>, 
 і магазином <code>shop_id</code></p>

<h5 id="_8">Повідомлення про помилку:</h5>
<p>У випадку виникнення помилки сервер повертає відповідь із відповідним статусом, а також повідомленням про помилку, записаним навпроти імені поля, з яким ця помилка пов'язана. Якщо помилка стосується не визначеного поля, а всього об'єкту, то повідомлення про помилку буде записано навпроти ключа <code>non_field_errors</code>. </p>
<p>ПРИМІТКА. Кожне повідомлення про помилку являє собою * колекцію * (<em> масив </em>) рядків символів. </p>
<p>Приклад відповіді сервера при виникненні помилки (поле <code>traffic_id</code> передано порожнім): </p>
<pre><code>HTTP 400 BAD REQUEST 
Content-Type: application/json 
Vary: Accept 
Allow: GET, POST, HEAD, OPTIONS 
{
&nbsp;&nbsp;&nbsp;&nbsp; "traffic_id": [
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "This field is required." 
&nbsp;&nbsp;&nbsp;&nbsp; ] 
} 
</code></pre>

<h4 id="4223-options-reseipts-">42.2.3. <code>OPTIONS /people-traffic/</code> - мета-інформація по структурі об'єкта</h4>
<p>При виконанні даної команди повертається така JSON-структура: </p>
<p><code>OPTIONS /api/v1/people-traffic/</code> </p>

````
HTTP 200 OK
Allow: GET, PUT, PATCH, DELETE, OPTIONS
Content-Type: application/json
Vary: Accept

{
    "name": "People Traffic Instance",
    "description": "",
    "renders": [
        "application/json",
        "text/html"
    ],
    "parses": [
        "application/json",
        "application/x-www-form-urlencoded",
        "multipart/form-data"
    ],
    "actions": {
        "PUT": {
            "url": {
                "type": "string",
                "required": false,
                "read_only": true,
                "label": "Url"
            },
            "traffic_id": {
                "type": "string",
                "required": true,
                "read_only": false,
                "label": "Traffic id"
            },
            "shop_id": {
                "type": "integer",
                "required": true,
                "read_only": false,
                "label": "Shop id"
            },
            "shop_url": {
                "type": "integer",
                "required": false,
                "read_only": true,
                "label": "Shop url"
            },
            "date": {
                "type": "datetime",
                "required": true,
                "read_only": false,
                "label": "Date"
            },
            "qty": {
                "type": "integer",
                "required": true,
                "read_only": false,
                "label": "Qty"
            }
        }
    }
}