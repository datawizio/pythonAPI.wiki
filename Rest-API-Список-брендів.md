<h2 id="26-brands">26. Ресурс <code>/brands/</code> (Список брендів, Колекція)</h2>
<ul>
<li>Список брендів (<code>brands</code>) - це список брендів, які є наявні мережі. З допомогою ресурсу <code>/brands/</code> можна отримати доступ до списку брендів, а також додавати нові бренди.</li>
</ul>
<h3 id="261">26.1. Структура бренду</h3>
<h4 id="2611-brands">26.1.1. Структура об'єкта <em>бренд</em> (<code>brands</code>):</h4>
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
<td align="left"><code>brand_id</code></td>
<td align="left">рядок</td>
<td></td>
<td>так</td>
<td>ні</td>
<td>ідентифікатор бренда</td>
</tr>
<tr>
<td align="left"><code>name</code></td>
<td align="left">рядок</td>
<td></td>
<td>ні</td>
<td>ні</td>
<td>назва бренда</td>
</tr>
</tbody>
</table>

<h3 id="262">26.2. Доступні команди</h3>
<p>З ресурсом <code>/brands/</code> підтримуються наступні команди: 
- <code>GET</code> - отримати одну сторінку колекції 
- <code>POST</code> - додати новий бренд або список брендів
- <code>OPTIONS</code> - мета-інформація по структурі об'єкта 
- <code>HEAD</code> - аналог <code>GET</code>, але повертається тільки заголовок відповіді </p>

<h4 id="2621-get-brands-">26.2.1. <code>GET /brands/</code> - отримати одну сторінку колекції.</h4>
<p>Вид команди: <code>GET http://api.datawiz.io/api/v1/brands/</code> </p>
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
<p><code>GET http://api.datawiz.io/api/v1/brands/?max_date=0000-00-00</code> </p>
<pre><code>{
&nbsp;&nbsp;&nbsp;&nbsp; "count": 0, 
&nbsp;&nbsp;&nbsp;&nbsp; "next": null, 
&nbsp;&nbsp;&nbsp;&nbsp; "previous": null, 
&nbsp;&nbsp;&nbsp;&nbsp; "results": [] 
} 
</code></pre>

<p>Приклад колекції із 2-х елементів: 
<code>GET http://api.datawiz.io/api/v1/brands/?format=json&amp;page_size=2</code>: </p>
<pre><code>HTTP 200 OK
Allow: GET, POST, DELETE, OPTIONS
Content-Type: application/json
Vary: Accept

{
    "count": 1650,
    "next": null,
    "previous": "http://api.datawiz.io/api/v1/brands/?page=164",
    "results": [
        {
            "url": "http://api.datawiz.io/api/v1/brands/0fa9d963-62b9-11e5-81c6-001b21a1ef75/",
            "brand_id": "0fa9d963-62b9-11e5-81c6-001b21a1ef75",
            "name": "КАЛИНІВКА"
        },
        {
            "url": "http://api.datawiz.io/api/v1/brands/61ff1de8-b8e0-11e3-b1b7-001b21a1ef75/",
            "brand_id": "61ff1de8-b8e0-11e3-b1b7-001b21a1ef75",
            "name": "SANO"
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

<h4 id="2622-post-brands-">26.2.2. <code>POST /brands/</code> - додати новий бренд</h4>
<p>Вид команди: <code>POST http://api.datawiz.io/api/v1/brands/?format=json</code> </p>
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
<p>В запиті передається JSON-об'єкт, який описує бренд. Важливі два поля: <code>brand_id</code>. </p>
<p>Приклад коректних запитів на додавання нового бренду: 
<code>POST http://api.datawiz.io/api/v1/brands/.json</code>
<pre><code>{
            "brand_id": "0fa9d963-62b9-11e5-81c6-001b21a1ef75",
            "name": "КАЛИНІВКА"
} 
</code></pre>


<h5 id="_7">Відповідь сервера:</h5>
<p>При коректній обробці запиту сервер повертає код статусу 201  статус створення об'єкта.</p>
<p>Приклад відповіді сервера:</p>
<pre><code>HTTP 201 CREATED 
Content-Type: application / json 
Vary: Accept 
Location: http://api.datawiz.io/api/v1/brands/
Allow: GET, POST, HEAD, OPTIONS 
{
"created": 1,
"updated": 0
} 
</code></pre>

<h5 id="constraints">Обмеження (Constraints):</h5>
<p>Не можна додати на сервер бренд, якщо вже існує бренд з таким ідентифікатором <code>brand_id</code> </p>

<h5 id="_8">Повідомлення про помилку:</h5>
<p>У випадку виникнення помилки сервер повертає відповідь із відповідним статусом, а також повідомленням про помилку, записаним навпроти імені поля, з яким ця помилка пов'язана. Якщо помилка стосується не визначеного поля, а всього об'єкту, то повідомлення про помилку буде записано навпроти ключа <code>non_field_errors</code>. </p>
<p>ПРИМІТКА. Кожне повідомлення про помилку являє собою * колекцію * (<em> масив </em>) рядків символів. </p>
<p>Приклад відповіді сервера при виникненні помилки (поле <code>brand_id</code> передано порожнім): </p>
<pre><code>HTTP 400 BAD REQUEST 
Content-Type: application/json 
Vary: Accept 
Allow: GET, POST, HEAD, OPTIONS 
{
&nbsp;&nbsp;&nbsp;&nbsp; "brand_id": [
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "This field is required." 
&nbsp;&nbsp;&nbsp;&nbsp; ] 
} 
</code></pre>

<h4 id="2623-options-reseipts-">26.2.3. <code>OPTIONS /brands/</code> - мета-інформація по структурі об'єкта</h4>
<p>При виконанні даної команди повертається така JSON-структура: </p>
<p><code>OPTIONS /api/v1/brands/</code> </p>

````
HTTP 200 OK
Allow: GET, POST, DELETE, OPTIONS
Content-Type: application/json
Vary: Accept

{
    "name": "Brand List",
    "description": "Each object supports full create/delete options",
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
            "brand_id": {
                "type": "string",
                "required": true,
                "read_only": false,
                "label": "Brand id"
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