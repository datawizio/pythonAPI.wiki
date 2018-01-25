</code></pre><h2 id="25-1-sale-">25.1. Ресурс <code>/sale-products/</code> (<em>Список акційних товарів</em>, Колекція)</h2>
<p><em>Список акційних товарів</em> - це список акційних товарів, які прив'язані до конкретної акції і магазину мережі клієнта. З допомогою ресурсу <code>/sale-products/</code> можна отримати доступ до списку акцій.</p>

<h3 id="25-1-1-products-">25.1.1. Структура об'єкта Sale-Products:</h3>
<table>
<thead>
<tr>
<th>Назва поля</th>
<th>Тип поля</th>
<th style="text-align:center">розмір</th>
<th style="text-align:center">Обов'язкове</th>
<th style="text-align:center">Тільки читання</th>
<th style="text-align:left">Примітка</th>
</tr>
</thead>
<tbody>

<tr><td><code>product_id</code></td>
<td>рядок</td>
<td style="text-align:center"></td>
<td style="text-align:center">так</td>
<td style="text-align:center">ні</td>
<td style="text-align:left">Ідентифікатор товару</td>
</tr>
<tr>
<td><code>product_url</code></td>
<td>URL</td>
<td style="text-align:center"></td>
<td style="text-align:center">ні</td>
<td style="text-align:center">так</td>
<td style="text-align:left">Посилання на акційний товар</td>
</tr>
<tr><td><code>shop_id</code></td>
<td>рядок</td>
<td style="text-align:center"></td>
<td style="text-align:center">так</td>
<td style="text-align:center">ні</td>
<td style="text-align:left">Ідентифікатор магазину</td>
<tr>
<td><code>shop_url</code></td>
<td>URL</td>
<td style="text-align:center"></td>
<td style="text-align:center">ні</td>
<td style="text-align:center">так</td>
<td style="text-align:left">Посилання на магазин, в якому проводиться(лась) акція</td>
</tr>
</tr>
<tr><td><code>sale_id</code></td>
<td>рядок</td>
<td style="text-align:center"></td>
<td style="text-align:center">так</td>
<td style="text-align:center">ні</td>
<td style="text-align:left">Ідентифікатор акції</td>
<tr>
<td><code>sale_url</code></td>
<td>URL</td>
<td style="text-align:center"></td>
<td style="text-align:center">ні</td>
<td style="text-align:center">так</td>
<td style="text-align:left">Посилання на акцію</td>
</tr>
</tbody>
</table>
<h3 id="25-2-">25.2. Доступні команди</h3>
<p>Для управління ресурсом <code>/sale-products/</code> підтримуються наступні команди: </p>
<ul>
<li><code>GET</code> - отримати одну сторінку колекції </li>
<li><code>POST</code> - додати новий акційний товар</li>
<li><code>OPTIONS</code> - мета-інформація по структурі об'єкта </li>
<li><code>HEAD</code> - аналог <code>GET</code>, але повертається тільки заголовок відповіді</li>
</ul>
<h4 id="25-2-1-get-sale-">25.2.1. <code>GET /sale-products/</code> - отримати одну сторінку колекції.</h4>
<p>Вид команди: <code>GET http://api.datawiz.io/api/v1/sale-products/</code></p>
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
<li><code>ordering = -name | -identifier</code> - сортувати по полю в зворотному порядку </li>
</ul>
<h5 id="-">Відповідь з серверу:</h5>
<p>Об'єкт &quot;колекція&quot; складається з чотирьох полів (<code>count</code>, <code>next</code>, <code>previous</code>, <code>results</code>). </p>
<p>Приклад пустої колекції, отриманої в результаті запиту: </p>
<p><code>GET http://api.datawiz.io/api/v1/sale/.json/?search=unknown-string</code> </p>
<pre><code>{
     &quot;count&quot;: 0,
     &quot;next&quot;: null,
     &quot;previous&quot;: null,
     &quot;results&quot;: [] 
}
</code></pre><p>Приклад колекції з 2-х елементів: 
<code>GET http://api.datawiz.io/api/v1/sale/?format=api&amp;page_size=2</code>:</p>
<pre><code>HTTP 200 OK
Content-Type: application/json
Vary: Accept
Allow: GET, HEAD, OPTIONS
{
    &quot;count&quot;: 3, 
    &quot;next&quot;: &quot;https://api.datawiz.io/api/v1/sale/?page=2&amp;page_size=2&amp;format=api&quot;, 
    &quot;previous&quot;: null, 
    &quot;results&quot;: [
    {
            "sale_id": "6800026818",
            "sale_url": "https://api.datawiz.io/api/v1/sale/6800026818/",
            "product_id": "69847",
            "product_url": "https://api.datawiz.io/api/v1/products/69847/",
            "shop_id": "1",
            "shop_url": "https://api.datawiz.io/api/v1/shops/1/"
        },
        {
            "sale_id": "6800056278",
            "sale_url": "https://api.datawiz.io/api/v1/sale/6800056278/",
            "product_id": "99525",
            "product_url": "https://api.datawiz.io/api/v1/products/99525/",
            "shop_id": "1",
            "shop_url": "https://api.datawiz.io/api/v1/shops/1/"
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
<h4 id="25-2-2">25.2.2 <code>POST /sale-products/</code> - додати один чи декылька товарів до акції</h4>
<p>Вид команди: POST https://api.datawiz.io/api/v1/sale-products/?format=json</p>
<h5 id="-">Суфікси:</h5>
<ul>
<li><code>.json</code> - Отримати відповідь з сервера в форматі JSON </li>
<li><code>.api</code> - Отримати відповідь з сервера в форматі HTML (тестова платформа) </li>
</ul>
<h5 id="-">Параметри:</h5>
<ul>
<li><code>format = json | api</code> - аналог вищевказаних суфіксів </li>


<h5 id="-">Дані запиту:</h5>
<p>У запиті передається JSON-об'єкт типу <em>словник (dictionary)</em>, який описує нову акцію. Важливі поля:  <code>shops</code>, <code>name</code>, <code>description</code>, <code>date_from</code>, <code>date_to</code> і <code>products</code>. Послідовність полів не принципова.</p>
<p>Приклад запиту на додавання одного товару до акції: 
<code>POST https://api.datawiz.io/api/v1/sale-products/.json</code> </p>
<pre><code>{
"shop_id": "test_shop",
"product_id": "test_product",
"sale_id": "sale1"
}
</code></pre><h5 id="id-1">Відповідь сервера:</h5>
<p>При коректній обробці запиту сервер повертає код статусу 201 і статус створення об'єкта. </p>
<p>Приклад відповіді сервера: </p>
<pre><code>HTTP 201 CREATED
Content-Type: application/json
Vary: Accept
Location: http://api.datawiz.io/api/v1/sale-products/124/
Allow: GET, POST, HEAD, OPTIONS

{
    &quot;updated&quot;: 0, 
    &quot;inserted&quot;: 1
}

</code></pre>
<h5 id="-">Повідомлення про помилку:</h5>
<p>У випадку виникнення помилки сервер повертає відповідь із відповідним статусом, а також повідомленням про помилку, записаним навпроти імені поля, з яким ця помилка пов'язана. Якщо помилка стосується не окремого поля, а всього об'єкта, то повідомлення про помилку буде записано навпроти ключа <code>non_field_errors</code>. </p>
<p>ПРИМІТКА. Кожне повідомлення про помилку являє собою <em>колекцію</em> (<em>масив</em>) рядкових символів.</p>
<p>Приклад відповіді сервера при виникненні помилки (поле <code>name</code> передано порожнім): </p>
<pre><code>HTTP 400 BAD REQUEST 
Content-Type: application/json 
Vary: Accept 
Allow: GET, POST, HEAD, OPTIONS 
{
     &quot;shop_id&quot;: [
         &quot;This field is required.&quot; 
     ] 
}
</code></pre>

</code></pre><h4 id="25-2-3-options-sale-">25.2.3. <code>OPTIONS /sale-products/</code> - мета-інформація по структурі об'єкта</h4>
<p>При виконанні даної команди повертається така JSON-структура: </p>
<p><pre><code>{
    "name": "Sale Products List",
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
            "sale_id": {
                "type": "integer",
                "required": true,
                "read_only": false,
                "label": "Sale id"
            },
            "sale_url": {
                "type": "integer",
                "required": false,
                "read_only": true,
                "label": "Sale url"
            },
            "product_id": {
                "type": "integer",
                "required": true,
                "read_only": false,
                "label": "Product id"
            },
            "product_url": {
                "type": "integer",
                "required": false,
                "read_only": true,
                "label": "Product url"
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
            }
        }
    }
}</code></pre>