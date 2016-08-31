</code></pre><h2 id="19-suppliers">19. Ресурс <code>/suppliers/</code> (<em>Постачальники товару</em>, Колекція, Тільки для читання)</h2>
<p><em>Постачальники товару</em> - це список всіх постачальників, з якими були чи ведуться торгові відносини. З допомогою ресурсу <code>/suppliers/</code> можна отримати доступ до списку постачальників товарів. А також додавати в довідник нових постачальників</p>
<h3 id="19-1-suppliers">19.1. Структура об'єкта Suppliers:</h3>
<table>
<thead>
<tr>
<th>Назва поля</th>
<th>Тип поля</th>
<th style="text-align:center">розмір</th>
<th style="text-align:center">Обов'язково</th>
<th>Тільки читання</th>
<th style="text-align:left">Примітка</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>supplier_id</code></td>
<td>рядок</td>
<td style="text-align:center">100</td>
<td style="text-align:center">так</td>
<td style="text-align:center">ні</td>
<td style="text-align:left">ідентифікатор постачальника, повинен відповідати <code>id</code> постачальника товару</td>
</tr>
<tr>
<td><code>name</code></td>
<td>рядок</td>
<td style="text-align:center">200</td>
<td style="text-align:center">так</td>
<td style="text-align:center">ні</td>
<td style="text-align:left">ім'я постачальника</td>
</tr>
<tr>
<td><code>supplier_code</code></td>
<td>рядок</td>
<td style="text-align:center">50</td>
<td style="text-align:center">ні</td>
<td style="text-align:center">ні</td>
<td style="text-align:left">код постачальника</td>
</tr>
<tr>
<td><code>phone</code></td>
<td>рядок</td>
<td style="text-align:center">25</td>
<td style="text-align:center">ні</td>
<td style="text-align:center">ні</td>
<td style="text-align:left">контактний номер телефону постачальника</td>
</tr>
<tr>
<td><code>commodity_credit_days</code></td>
<td>число</td>
<td style="text-align:center"></td>
<td style="text-align:center">ні</td>
<td style="text-align:center">так</td>
<td style="text-align:left">кількість днів відкладеного платежу</td>
</tr>
<tr>
<td><code>address</code></td>
<td>рядок</td>
<td style="text-align:center">50</td>
<td style="text-align:center">ні</td>
<td style="text-align:center">ні</td>
<td style="text-align:left">Адреса постачальника</td>
</tr>
</tbody>
</table>
<h3 id="19-2-">19.2. Доступні команди</h3>
<p>Для управління ресурсом <code>/suppliers/</code> підтримуються наступні команди: </p>
<ul>
<li><code>GET</code> - отримати одну сторінку колекції </li>
<li><code>POST</code> - завантажити інформацію про постачальників</li>
<li><code>OPTIONS</code> - мета-інформація по структурі об'єкта </li>
<li><code>HEAD</code> - аналог <code>GET</code>, але повертається тільки заголовок відповіді</li>
</ul>
<h4 id="19-2-1-get-suppliers">19.2.1. <code>GET /suppliers/</code> - отримати одну сторінку колекції.</h4>
<p>Вид команди: <code>GET http://api.datawiz.io/api/v1/suppliers</code></p>
<h5 id="-">Суфікси:</h5>
<ul>
<li><code>.json</code> - Отримати відповідь з серверу в форматі JSON </li>
<li><code>.api</code> -  Отримати відповідь з серверу в форматі HTML (тестова платформа) </li>
</ul>
<h5 id="-">Параметри:</h5>
<ul>
<li><code>format = json | api</code> - аналог вищевказаних суфіксів </li>
<li><code>page_size = nn</code> - встановити розмір сторінки рівний <code>nn</code> об'єктів </li>
<li><code>page = n</code> - завантажити сторінку <code>n</code> </li>
<li><code>search = text</code> - відображати тільки об'єкти, в полі <code>name</code> яких знайдено &quot;text&quot; </li>
<li><code>ordering = name | identifier</code> - сортувати по полю в алфавітному порядку (від меншого - до більшого) </li>
<li><code>ordering = -name | -identifier</code> - сортувати по полю в зворотньому порядку </li>
</ul>
<h5 id="-">Відповідь сервера:</h5>
<p>Об'єкт &quot;колекція&quot; складається з чотирьох полів (<code>count</code>, <code>next</code>, <code>previous</code>, <code>results</code>). </p>
<p>Приклад пустої колекції, отриманої в результаті запиту: </p>
<p><code>GET http://api.datawiz.io/api/v1/suppliers/.json/?search=unknown-string</code> </p>
<pre><code>{
     &quot;count&quot;: 0,
     &quot;next&quot;: null,
     &quot;previous&quot;: null,
     &quot;results&quot;: [] 
}
</code></pre><p>Приклад колекції з 2-х елементів: 
<code>GET http://api.datawiz.io/api/v1/suppliers/?format=api&amp;page_size=2</code>:</p>
<pre><code>HTTP 200 OK
Content-Type: application/json
Vary: Accept
Allow: GET, HEAD, OPTIONS
{
    &quot;count&quot;: 11, 
    &quot;next&quot;: &quot;http://api.datawiz.io/api/v1/suppliers/?page=2&amp;page_size=2&amp;format=api&quot;, 
    &quot;previous&quot;: null, 
    &quot;results&quot;: [
        {
            &quot;supplier_id&quot;: &quot;supplier-1&quot;,
            &quot;name&quot;: &quot;Vasya&quot;,
            &quot;supplier_code&quot;: &quot;11111&quot;,
            &quot;phone&quot;: null,
            &quot;commodity_credit_days&quot;: 2,
            &quot;address&quot;: null
        }, 
        {
            &quot;supplier_id&quot;: &quot;supplier-2&quot;,
            &quot;name&quot;: &quot;Roma&quot;,
            &quot;supplier_code&quot;: &quot;12345&quot;,
            &quot;phone&quot;: null,
            &quot;commodity_credit_days&quot;: 0,
            &quot;address&quot;: null
        }
    ]
}
</code></pre><h5 id="-">Повідомлення про помилку:</h5>
<p>У випадку виникнення помилки сервер повертає відповідь з відповідним статусом, а також повідомлення про помилку, записаним у ключі <code>detail</code> і/або в полі <code>http.response.content</code>: </p>
<pre><code>HTTP 404 NOT FOUND 
Content-Type: application/json 
Vary: Accept 
Allow: GET, HEAD, OPTIONS, PATCH 

{
     &quot;detail&quot;: &quot;Not found&quot; 
}
</code></pre>
<h4 id="19-2-2">19.2.2 <code>POST /suppliers/</code> - додати інформацію по постачальниках</h4>
<p>Вид команди: <code>POST http://api.datawiz.io/api/v1/suppliers/?format=json</code></p>
<h5 id="-">Суфікси:</h5>
<ul>
<li><code>.json</code> - Отримати відповідь з сервера в форматі JSON </li>
<li><code>.api</code> - Отримати відповідь з сервера в форматі HTML (тестова платформа) </li>
</ul>
<h5 id="-">Параметри:</h5>
<ul>
<li><code>format = json | api</code> - аналог вищевказаних суфіксів </li>

<h5 id="-">Дані запиту:</h5>
<p>У запиті передається JSON-об'єкт типу <em>словник (dictionary)</em>, який описує інформацію про постачальників. Важливі поля: <code>supplier_id</code>, <code>name</code>. Послідовність полів не принципова.</p>
<p>Приклад запиту на завантаження інформації про постачальників товару: 
<code>POST http://api.datawiz.io/api/v1/suppliers/.json</code> </p>
<pre><code>{
    &quot;supplier_id&quot;: &quot;supplier-1&quot;,
    &quot;name&quot;: &quot;Vasya&quot;,
    &quot;supplier_code&quot;: &quot;11111&quot;,
    &quot;phone&quot;: null,
    &quot;commodity_credit_days&quot;: 0,
    &quot;address&quot;: null

}
</code></pre><h5 id="-">Відповідь сервера:</h5>
<p>При коректній обробці запиту сервер повертає код статусу 201 і статус створення об'єкта. </p>
<p>Приклад відповіді сервера: </p>
<pre><code>HTTP 201 CREATED
Content-Type: application/json
Vary: Accept
Location: http://api.datawiz.io/api/v1/suppliers/124/
Allow: GET, POST, HEAD, OPTIONS

{
    &quot;updated&quot;: 0, 
    &quot;inserted&quot;: 1
}
</code></pre><h5 id="-constraints-">Умови та обмеження (Constraints):</h5>
<ul>
<li>Якщо об'єкт з ідентифікатором <code>supplier_id</code> вже існує на сервері, то вказаний запит замінить об'єкт на сервері (replace) без попередження.</li>
<li>Не можна додати на сервер об'єкт, якщо не існує товару з вказаним ідентифікатором <code>supplier_id</code> </li>
</ul>
<h5 id="-">Повідомлення про помилку:</h5>
<p>У випадку виникнення помилки сервер повертає відповідь із відповідним статусом, а також повідомленням про помилку, записаним навпроти імені поля, з яким ця помилка пов'язана. Якщо помилка стосується не окремого поля, а всього об'єкта, то повідомлення про помилку буде записано навпроти ключа <code>non_field_errors</code>. </p>
<p>ПРИМІТКА. Кожне повідомлення про помилку являє собою <em>колекцію</em> (<em>масив</em>) рядкових символів. </p>
<p>Приклад відповіді сервера при виникненні помилки (поле <code>name</code> передано порожнім): </p>
<pre><code>HTTP 400 BAD REQUEST 
Content-Type: application/json 
Vary: Accept 
Allow: GET, POST, HEAD, OPTIONS 
{
     &quot;name&quot;: [
         &quot;This field is required.&quot; 
     ] 
}
</code></pre>

</code></pre><h4 id="19-2-3-options-purchase-documents">19.2.3. <code>OPTIONS /suppliers/</code> - мета-інформація по структурі об'єкта</h4>
<p>При виконанні даної команди повертається така JSON-структура: </p>
<p><code>OPTIONS /api/v1/suppliers/</code> </p>
<pre><code>HTTP 200 OK
Allow: GET, POST, HEAD, OPTIONS
Content-Type: application/json
Vary: Accept

{
    "name": "Supplier List",
    "description": "this is my text. You can see this text on the REST-page",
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
            "supplier_id": {
                "type": "string",
                "required": true,
                "read_only": false,
                "label": "Supplier id",
                "max_length": 12
            },
            "name": {
                "type": "string",
                "required": true,
                "read_only": false,
                "label": "Name",
                "max_length": 200
            },
            "supplier_code": {
                "type": "string",
                "required": false,
                "read_only": false,
                "label": "Supplier code",
                "max_length": 50
            },
            "phone": {
                "type": "string",
                "required": false,
                "read_only": false,
                "label": "Phone",
                "max_length": 25
            },
            "commodity_credit_days": {
                "type": "integer",
                "required": false,
                "read_only": false,
                "label": "Commodity credit days"
            },
            "address": {
                "type": "string",
                "required": false,
                "read_only": false,
                "label": "Address",
                "max_length": 50
            }
        }
    }
}