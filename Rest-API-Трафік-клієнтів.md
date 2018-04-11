<h2 id="34-loss-types">34. Ресурс <code>/people-traffic/</code> (Трафік клієнтів, Колекція)</h2>
<ul>
<li>Трафік клієнтів. За допомогою ресурсу <code>/people-traffic/</code> можна отримати доступ до трафіку клієнтів в магазині, а також додавати новий трафік.</li>
</ul>
<h3 id="341">34.1. Структура трафіку клієнтів</h3>
<h4 id="3411-loss-types">34.1.1. Структура об'єкта <em>Loss Type</em> (<code>people-traffic</code>):</h4>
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
</tbody>
</table>

<h3 id="342">34.2. Доступні команди</h3>
<p>З ресурсом <code>/people-traffic/</code> підтримуються наступні команди: 

- <code>GET</code> - отримати одну сторінку колекції 

- <code>POST</code> - додати новий трафік

- <code>DELETE</code> - видалити трафік

- <code>OPTIONS</code> - мета-інформація по структурі об'єкта 

- <code>HEAD</code> - аналог <code>GET</code>, але повертається тільки заголовок відповіді </p>


<h4 id="3421-get-loss-types-">34.2.1. <code>GET /loss-types/</code> - отримати одну сторінку колекції.</h4>
<p>Вид команди: <code>GET http://api.datawiz.io/api/v1/loss-types/</code> </p>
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
<p><code>GET http://api.datawiz.io/api/v1/loss-types/?max_date=0000-00-00</code> </p>
<pre><code>{
&nbsp;&nbsp;&nbsp;&nbsp; "count": 0, 
&nbsp;&nbsp;&nbsp;&nbsp; "next": null, 
&nbsp;&nbsp;&nbsp;&nbsp; "previous": null, 
&nbsp;&nbsp;&nbsp;&nbsp; "results": [] 
} 
</code></pre>

<p>Приклад колекції із 2-х елементів: 
<code>GET http://api.datawiz.io/api/v1/loss-types/?format=json&amp;page_size=2</code>: </p>
<pre><code>HTTP 200 OK
Allow: GET, POST, DELETE, OPTIONS
Content-Type: application/json
Vary: Accept

{
    "count": 1650,
    "next": null,
    "previous": "http://api.datawiz.io/api/v1/loss-types/?page=164",
    "results": [
        {
            "url": "http://api.datawiz.io/api/v1/loss-types/0fa9d963-62b9-11e5-81c6-001b21a1ef75/",
            "loss_type_id": "0fa9d963-62b9-11e5-81c6-001b21a1ef75",
            "name": "Списання №1"
        },
        {
            "url": "http://api.datawiz.io/api/v1/loss-types/61ff1de8-b8e0-11e3-b1b7-001b21a1ef75/",
            "loss_type_id": "61ff1de8-b8e0-11e3-b1b7-001b21a1ef75",
            "name": "Списання №2"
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

<h4 id="3422-post-loss-types-">34.2.2. <code>POST /loss-types/</code> - додати новий тип списання</h4>
<p>Вид команди: <code>POST http://api.datawiz.io/api/v1/loss-types/?format=json</code> </p>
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
<p>В запиті передається JSON-об'єкт, який описує тип списання. Важливі два поля: <code>loss_type_id</code>, <code>name</code>. </p>
<p>Приклад коректних запитів на додавання нового типу списання: 
<code>POST http://api.datawiz.io/api/v1/loss-types/.json</code>
<pre><code>{
            "loss_type_id": "0fa9d963-62b9-11e5-81c6-001b21a1ef75",
            "name": "Списання №9"
} 
</code></pre>


<h5 id="_7">Відповідь сервера:</h5>
<p>При коректній обробці запиту сервер повертає код статусу 201  статус створення об'єкта.</p>
<p>Приклад відповіді сервера:</p>
<pre><code>HTTP 201 CREATED 
Content-Type: application / json 
Vary: Accept 
Location: http://api.datawiz.io/api/v1/loss-types/
Allow: GET, POST, HEAD, OPTIONS 
{
"created": 1,
"updated": 0
} 
</code></pre>

<h5 id="constraints">Обмеження (Constraints):</h5>
<p>Не можна додати на сервер тип списання, якщо він вже існує з таким ідентифікатором <code>loss_type_id</code></p>

<h5 id="_8">Повідомлення про помилку:</h5>
<p>У випадку виникнення помилки сервер повертає відповідь із відповідним статусом, а також повідомленням про помилку, записаним навпроти імені поля, з яким ця помилка пов'язана. Якщо помилка стосується не визначеного поля, а всього об'єкту, то повідомлення про помилку буде записано навпроти ключа <code>non_field_errors</code>. </p>
<p>ПРИМІТКА. Кожне повідомлення про помилку являє собою * колекцію * (<em> масив </em>) рядків символів. </p>
<p>Приклад відповіді сервера при виникненні помилки (поле <code>loss_type_id</code> передано порожнім): </p>
<pre><code>HTTP 400 BAD REQUEST 
Content-Type: application/json 
Vary: Accept 
Allow: GET, POST, HEAD, OPTIONS 
{
&nbsp;&nbsp;&nbsp;&nbsp; "loss_type_id": [
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "This field is required." 
&nbsp;&nbsp;&nbsp;&nbsp; ] 
} 
</code></pre>

<h4 id="3423-options-reseipts-">34.2.3. <code>OPTIONS /loss-types/</code> - мета-інформація по структурі об'єкта</h4>
<p>При виконанні даної команди повертається така JSON-структура: </p>
<p><code>OPTIONS /api/v1/loss-types/</code> </p>

````
HTTP 200 OK
Allow: GET, POST, DELETE, OPTIONS
Content-Type: application/json
Vary: Accept

{
    "name": "Loss Type List",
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
        "POST": {
            "url": {
                "type": "string",
                "required": false,
                "read_only": true,
                "label": "Url"
            },
            "loss_type_id": {
                "type": "string",
                "required": true,
                "read_only": false,
                "label": "Loss type id"
            },
            "name": {
                "type": "string",
                "required": true,
                "read_only": false,
                "label": "Name",
                "max_length": 200
            }
        }
    }
}