</code></pre><h2 id="18-product-inventory-">18. Ресурс <code>/product-inventory/</code> (<em>Список залишків</em>, Колекція, Тільки для читання)</h2>
<p><em>Список залишків</em> - це перелік залишків товарів у магазинах мережі клієнта. З допомогою ресурсу <code>/product-inventory/</code> можна отримати доступ до списку залишків товарів. А також додавати інформацію про залишки</p>
<h3 id="18-1-product-inventory-">18.1. Структура об'єкта Inventory:</h3>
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
<td><code>date</code></td>
<td>рядок</td>
<td style="text-align:center"></td>
<td style="text-align:center">так</td>
<td style="text-align:center">так</td>
<td style="text-align:left">дата</td>
</tr>
<tr>
<td><code>shop_id</code></td>
<td>рядок</td>
<td style="text-align:center">50</td>
<td style="text-align:center">так</td>
<td style="text-align:center">так</td>
<td style="text-align:left">повинен відповідати <code>id</code> магазину з клієнтської бухгалтерської програми </td>
</tr>
<tr>
<td><code>product_id</code></td>
<td>рядок</td>
<td style="text-align:center">100</td>
<td style="text-align:center">так</td>
<td style="text-align:center">так</td>
<td style="text-align:left">повинен відповідати <code>id</code> товару з клієнтської бухгалтерської програми</td>
</tr>
<tr>
<td><code>qty</code></td>
<td>число</td>
<td style="text-align:center"></td>
<td style="text-align:center">так</td>
<td style="text-align:center">так</td>
<td style="text-align:left">кількість</td>
</tr>
<tr>
<td><code>original_price</code></td>
<td>число</td>
<td style="text-align:center"></td>
<td style="text-align:center">ні</td>
<td style="text-align:center">так</td>
<td style="text-align:left">ціна за одиницю товару</td>
</tr>
<tr>
<td><code>stock_total_price</code></td>
<td>число</td>
<td style="text-align:center"></td>
<td style="text-align:center">ні</td>
<td style="text-align:center">так</td>
<td style="text-align:left">вартість товарів на залишку, вираховується як <code>qty*original_price</code></td>
</tr>
</tbody>
</table>
<h3 id="18-2-">18.2. Доступні команди</h3>
<p>Для управління ресурсом <code>/product-inventory/</code> підтримуються наступні команди: </p>
<ul>
<li><code>GET</code> - отримати одну сторінку колекції </li>
<li><code>POST</code> - завантажити інформацію по залишках</li>
<li><code>OPTIONS</code> - мета-інформація по структурі об'єкта </li>
<li><code>HEAD</code> - аналог <code>GET</code>, але повертається тільки заголовок відповіді</li>
</ul>
<h4 id="18-2-1-get-product-inventory-">18.2.1. <code>GET /product-inventory/</code> - отримати одну сторінку колекції.</h4>
<p>Вид команди: <code>GET http://api.datawiz.io/api/v1/product-inventory</code></p>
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
<p><code>GET http://api.datawiz.io/api/v1/product-inventory/.json/?search=unknown-string</code> </p>
<pre><code>{
     &quot;count&quot;: 0,
     &quot;next&quot;: null,
     &quot;previous&quot;: null,
     &quot;results&quot;: [] 
}
</code></pre><p>Приклад колекції з 2-х елементів: 
<code>GET http://api.datawiz.io/api/v1/product-inventory/?format=api&amp;page_size=2</code>:</p>
<pre><code>HTTP 200 OK
Content-Type: application/json
Vary: Accept
Allow: GET, HEAD, OPTIONS
{
    &quot;count&quot;: 11, 
    &quot;next&quot;: &quot;http://api.datawiz.io/api/v1/product-inventory/?page=2&amp;page_size=2&amp;format=api&quot;, 
    &quot;previous&quot;: null, 
    &quot;results&quot;: [
        {
            &quot;date&quot;: &quot;2016-06-07&quot;
            &quot;shop_id&quot;: &quot;3&quot;, 
            &quot;product_id&quot;: &quot;6313&quot;
            &quot;qty&quot;: &quot;1.0000&quot;             
            &quot;original_price&quot;: &quot;45.6600&quot;         
            &quot;stock_total_price&quot;: &quot;0.00&quot;
        }, 
        {
            &quot;date&quot;: &quot;2016-06-07&quot;
            &quot;shop_id&quot;: &quot;3&quot;, 
            &quot;product_id&quot;: &quot;6343&quot;
            &quot;qty&quot;: &quot;2.0000&quot;             
            &quot;original_price&quot;: &quot;46.6700&quot;         
            &quot;stock_total_price&quot;: &quot;0.00&quot;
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
<h4 id="18-2-2">18.2.2 <code>POST /product-inventory/</code> - додати інформацію по залишках для одного, чи декількох товарів</h4>
<p>Вид команди: <code>POST http://api.datawiz.io/api/v1/product-inventory/?format=json</code></p>
<h5 id="-">Суфікси:</h5>
<ul>
<li><code>.json</code> - Отримати відповідь з сервера в форматі JSON </li>
<li><code>.api</code> - Отримати відповідь з сервера в форматі HTML (тестова платформа) </li>
</ul>
<h5 id="-">Параметри:</h5>
<ul>
<li><code>format = json | api</code> - аналог вищевказаних суфіксів </li>


<h5 id="-">Дані запиту:</h5>
<p>У запиті передається JSON-об'єкт типу <em>словник (dictionary)</em>, який описує залишок товару. Важливі поля: <code>date</code>, <code>product_id</code>, <code>shop_id</code>, <code>qty</code>. Послідовність полів не принципова.</p>
<p>Приклад запиту на завантаження інформації про залишки товару: 
<code>POST http://api.datawiz.io/api/v1/product-inventory/.json</code> </p>
<pre><code>{
    &quot;date&quot;: &quot;2016-06-07&quot;
    &quot;shop_id&quot;: &quot;3&quot;, 
    &quot;product_id&quot;: &quot;6343&quot;
    &quot;qty&quot;: &quot;2.0000&quot;             
    &quot;original_price&quot;: &quot;46.6700&quot;         
    &quot;stock_total_price&quot;: &quot;0.00&quot;
}
</code></pre><h5 id="-">Відповідь сервера:</h5>
<p>При коректній обробці запиту сервер повертає код статусу 201 і статус створення об'єкта. </p>
<p>Приклад відповіді сервера: </p>
<pre><code>HTTP 201 CREATED
Content-Type: application/json
Vary: Accept
Location: http://api.datawiz.io/api/v1/product-inventory/124/
Allow: GET, POST, HEAD, OPTIONS

{
    &quot;updated&quot;: 0, 
    &quot;inserted&quot;: 1
}
</code></pre><h5 id="-constraints-">Умови та обмеження (Constraints):</h5>
<ul>
<li>Якщо об'єкт з ідентифікатором <code>product_id, shop_id, date</code> вже існує на сервері, то вказаний запит замінить об'єкт на сервері (replace) без попередження.</li>
<li><code>stock_total_price</code> повинен бути рівним <code>original_price</code>*<code>qty</code>.
<li>Не можна додати на сервер об'єкт, якщо не існує магазину з вказаним ідентифікатором <code>shop_id</code> </li>
<li>Не можна додати на сервер об'єкт, якщо не існує товару з вказаним ідентифікатором <code>product_id</code> </li>
</ul>
<h5 id="-">Повідомлення про помилку:</h5>
<p>У випадку виникнення помилки сервер повертає відповідь із відповідним статусом, а також повідомленням про помилку, записаним навпроти імені поля, з яким ця помилка пов'язана. Якщо помилка стосується не окремого поля, а всього об'єкта, то повідомлення про помилку буде записано навпроти ключа <code>non_field_errors</code>. </p>
<p>ПРИМІТКА. Кожне повідомлення про помилку являє собою <em>колекцію</em> (<em>масив</em>) рядкових символів. </p>
<p>Приклад відповіді сервера при виникненні помилки (поле <code>qty</code> передано порожнім): </p>
<pre><code>HTTP 400 BAD REQUEST 
Content-Type: application/json 
Vary: Accept 
Allow: GET, POST, HEAD, OPTIONS 
{
     &quot;qty&quot;: [
         &quot;This field is required.&quot; 
     ] 
}
</code></pre>

</code></pre><h4 id="18-2-3-options-product-inventory-">18.2.3. <code>OPTIONS /product-inventory/</code> - мета-інформація по структурі об'єкта</h4>
<p>При виконанні даної команди повертається така JSON-структура: </p>
<p><code>OPTIONS /api/v1/product-inventory/</code> </p>
<pre><code>HTTP 200 OK
Allow: GET, POST, HEAD, OPTIONS
Content-Type: application/json
Vary: Accept

{
    "name": "Product Inventory List",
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
            "date": {
                "type": "datetime",
                "required": true,
                "read_only": false,
                "label": "Date"
            },
            "shop_id": {
                "type": "string",
                "required": true,
                "read_only": false,
                "label": "Shop id"
            },
            "product_id": {
                "type": "string",
                "required": true,
                "read_only": false,
                "label": "Product id"
            },
            "qty": {
                "type": "decimal",
                "required": true,
                "read_only": false,
                "label": "Qty"
            },
            "original_price": {
                "type": "decimal",
                "required": false,
                "read_only": false,
                "label": "Price"
            },
            "stock_total_price": {
                "type": "decimal",
                "required": false,
                "read_only": false,
                "label": "Total price"
            }
        }
    }
}