</code></pre><h2 id="25-sale-">25. Ресурс <code>/sale/</code> (<em>Список акцій</em>, Колекція)</h2>
<p><em>Список акцій</em> - це список акцій, які відбувались чи відбуваються у магазинах мережі клієнта. З допомогою ресурсу <code>/sale/</code> можна отримати доступ &quot;тільки для читання&quot; до списку акцій.</p>
<h3 id="25-1-1-sale-">25.1.1. Структура об'єкта Sale:</h3>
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
<tr>
<td><code>url</code></td>
<td>URL</td>
<td style="text-align:center"></td>
<td style="text-align:center">ні</td>
<td style="text-align:center">так</td>
<td style="text-align:left">url цього об'єкта </td>
</tr>
<tr>
<td><code>sale_id</code></td>
<td>рядок</td>
<td style="text-align:center">200</td>
<td style="text-align:center">так</td>
<td style="text-align:center">ні</td>
<td style="text-align:left">ідентифікатор акції</td>
</tr>
<tr>
<td><code>shops</code></td>
<td>список</td>
<td style="text-align:center"></td>
<td style="text-align:center">так</td>
<td style="text-align:center">ні</td>
<td style="text-align:left">магазин або магазини, де діє чи діяла акція</td>
</tr>
<tr>
<td><code>name</code></td>
<td>рядок</td>
<td style="text-align:center">100</td>
<td style="text-align:center">так</td>
<td style="text-align:center">ні</td>
<td style="text-align:left">назва акції</td>
</tr>
<tr>
<td><code>description</code></td>
<td>рядок</td>
<td style="text-align:center"></td>
<td style="text-align:center">так</td>
<td style="text-align:center">ні</td>
<td style="text-align:left">опис акції</td>
</tr>
<tr>
<td><code>date_from</code></td>
<td>дата</td>
<td style="text-align:center"></td>
<td style="text-align:center">так</td>
<td style="text-align:center">ні</td>
<td style="text-align:left">дата початку дії акції</td>
</tr>
<tr>
<td><code>date_to</code></td>
<td>дата</td>
<td style="text-align:center"></td>
<td style="text-align:center">так</td>
<td style="text-align:center">ні</td>
<td style="text-align:left">дата завершення дії акції</td>
</tr>
<tr>
<td><code>products</code></td>
<td>список</td>
<td style="text-align:center"></td>
<td style="text-align:center">так</td>
<td style="text-align:center">ні</td>
<td style="text-align:left">товари, які входять в акцію</td>
</tr>
</tbody>
</table>
<h3 id="25-1-2-products-">25.1.2. Структура об'єкта Products:</h3>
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
<tr>
<td><code>url</code></td>
<td>URL</td>
<td style="text-align:center"></td>
<td style="text-align:center">ні</td>
<td style="text-align:center">так</td>
<td style="text-align:left">url цього об'єкта</td>
</tr>
<td><code>product_id</code></td>
<td>рядок</td>
<td style="text-align:center"></td>
<td style="text-align:center">так</td>
<td style="text-align:center">ні</td>
<td style="text-align:left">товар</td>
</tr>
<tr>
<td><code>product_url</code></td>
<td>URL</td>
<td style="text-align:center"></td>
<td style="text-align:center">ні</td>
<td style="text-align:center">так</td>
<td style="text-align:left">url цього об'єкта</td>
</tr>
</tbody>
</table>
<h3 id="25-2-">25.2. Доступні команди</h3>
<p>Для управління ресурсом <code>/sale/</code> підтримуються наступні команди: </p>
<ul>
<li><code>GET</code> - отримати одну сторінку колекції </li>
<li><code>POST</code> - добавити нову акцію</li>
<li><code>OPTIONS</code> - мета-інформація по структурі об'єкта </li>
<li><code>HEAD</code> - аналог <code>GET</code>, але повертається тільки заголовок відповіді</li>
</ul>
<h4 id="25-2-1-get-sale-">25.2.1. <code>GET /sale/</code> - отримати одну сторінку колекції.</h4>
<p>Вид команди: <code>GET http://api.datawiz.io/api/v1/sale</code></p>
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
    &quot;next&quot;: &quot;http://api.datawiz.io/api/v1/sale/?page=2&amp;page_size=2&amp;format=api&quot;, 
    &quot;previous&quot;: null, 
    &quot;results&quot;: [
         {
            "url": "http://api.datawiz.io/api/v1/sale/SALE-ID-G10Y-P0T0-X5L9/",
            "shops": [
                "1ca1a667-c335-11e5-b11b-000c29883704",
                "16aa5faa-26e0-11e5-9d5b-000c29883704",
                "0f9e8ac0-3cd5-11e5-9d5b-000c29883704",
                "6d153e30-5076-11e5-ab16-000c29883704",
                "e6491ef8-5709-11e5-ab16-000c29883704",
                "dd582d89-8889-11e5-a127-000c29883704",
                "9856d0f5-0929-11e5-80d8-7054d2c57800"
            ],
            "sale_id": "SALE-1",
            "name": "Тестова",
            "description": "",
            "date_from": "2016-02-22",
            "date_to": "2016-03-10",
            "products": []
        },
        {
            "url": "http://api.datawiz.io/api/v1/sale/SALE-ID-ALFK-NLKS-EG9G/",
            "shops": [
                "6d153e30-5076-11e5-ab16-000c29883704",
                "0f9e8ac0-3cd5-11e5-9d5b-000c29883704",
                "e6491ef8-5709-11e5-ab16-000c29883704",
                "16aa5faa-26e0-11e5-9d5b-000c29883704",
                "dd582d89-8889-11e5-a127-000c29883704",
                "1ca1a667-c335-11e5-b11b-000c29883704",
                "9856d0f5-0929-11e5-80d8-7054d2c57800"
            ],
            "sale_id": "SALE-2",
            "name": "datawiz.io",
            "description": "gfdgdf",
            "date_from": "2016-02-01",
            "date_to": "2016-03-09",
            "products": [
                {
                    "url": "http://api.datawiz.io/api/v1/sale/SALE-ID-ALFK-NLKS-EG9G/products/c9e89a8e-1cd9-11e5-b5eb-000c29883704/",
                    "product_id": "c9e89a8e-1cd9-11e5-b5eb-000c29883704",
                    "product_url": "http://api.datawiz.io/api/v1/product/c9e89a8e-1cd9-11e5-b5eb-000c29883704/"
                },
                {
                    "url": "http://api.datawiz.io/api/v1/sale/SALE-ID-ALFK-NLKS-EG9G/products/d840c496-2195-11e5-8f96-000c29883704/",
                    "product_id": "d840c496-2195-11e5-8f96-000c29883704",
                    "product_url": "http://api.datawiz.io/api/v1/product/d840c496-2195-11e5-8f96-000c29883704/"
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
<h4 id="25-2-2">25.2.2 <code>POST /sale/</code> - додати одну чи декілька акцій</h4>
<p>Вид команди: POST http://api.datawiz.io/api/v1/sale/?format=json</p>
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
<p>Приклад запиту на додавання однієї нової акції: 
<code>POST http://api.datawiz.io/api/v1/sale/.json</code> </p>
<pre><code>{
    &quot;shops&quot;: [&quot;Shop1&quot;, &quot;Shop2&quot;],
    &quot;sale_id&quot;: &quot;SALE_1&quot;,
    &quot;name&quot;: &quot;Молоко&quot;, 
    &quot;description&quot;: &quot;Акція_по_молоку&quot;, 
    &quot;date_from&quot;: &quot;2-02-2015&quot;, 
    &quot;date_to&quot;: &quot;2-03-2015&quot;, 
    &quot;products&quot;: [&quot;Молоко_козацьке&quot;], 
    
}
</code></pre><h5 id="-">Відповідь сервера:</h5>
<p>При коректній обробці запиту сервер повертає код статусу 201 і статус створення об'єкта. </p>
<p>Приклад відповіді сервера: </p>
<pre><code>HTTP 201 CREATED
Content-Type: application/json
Vary: Accept
Location: http://api.datawiz.io/api/v1/sale/124/
Allow: GET, POST, HEAD, OPTIONS

{
    &quot;updated&quot;: 0, 
    &quot;inserted&quot;: 1
}
</code></pre><h5 id="-constraints-">Умови та обмеження (Constraints):</h5>
<ul>
<li>Поле <code>name</code> не може бути порожнім.</li>
</ul>
<h5 id="-">Повідомлення про помилку:</h5>
<p>У випадку виникнення помилки сервер повертає відповідь із відповідним статусом, а також повідомленням про помилку, записаним навпроти імені поля, з яким ця помилка пов'язана. Якщо помилка стосується не окремого поля, а всього об'єкта, то повідомлення про помилку буде записано навпроти ключа <code>non_field_errors</code>. </p>
<p>ПРИМІТКА. Кожне повідомлення про помилку являє собою <em>колекцію</em> (<em>масив</em>) рядкових символів.</p>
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

</code></pre><h4 id="25-2-3-options-sale-">25.2.3. <code>OPTIONS /sale/</code> - мета-інформація по структурі об'єкта</h4>
<p>При виконанні даної команди повертається така JSON-структура: </p>
<p><code>OPTIONS /api/v1/sale/</code> </p>
<pre><code>HTTP 200 OK 
Content-Type: application/json 
Vary: Accept 
Allow: GET, HEAD, OPTIONS 

{
    "name": "Sale List",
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
            "shops": {
                "type": "list",
                "required": true,
                "read_only": false,
                "label": "Shops",
                "child": {
                    "type": "string",
                    "required": true,
                    "read_only": false
                }
            },
            "name": {
                "type": "string",
                "required": true,
                "read_only": false,
                "label": "Name",
                "max_length": 100
            },
            "sale_id": {
                "type": "string",
                "required": true,
                "read_only": false,
                "label": "Sale id",
                "max_length": 200
            },
            "description": {
                "type": "string",
                "required": true,
                "read_only": false,
                "label": "Description"
            },
            "date_from": {
                "type": "date",
                "required": true,
                "read_only": false,
                "label": "Date from"
            },
            "date_to": {
                "type": "date",
                "required": true,
                "read_only": false,
                "label": "Date to"
            },
            "products": {
                "type": "field",
                "required": true,
                "read_only": false,
                "label": "Products",
                "child": {
                    "type": "nested object",
                    "required": true,
                    "read_only": false,
                    "children": {
                        "url": {
                            "type": "field",
                            "required": false,
                            "read_only": true,
                            "label": "Url"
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
                        }
                    }
                }
            }
        }
    }
}